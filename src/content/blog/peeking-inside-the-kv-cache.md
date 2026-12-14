---
title: 'peeking inside the KV cache: what an LLM scratchpad actually looks like'
description: "I kept hearing that the KV cache is an LLM's scratchpad, so I ran a tiny Hugging Face model locally to inspect past_key_values, watch the tensors grow token by token, and check the memory math."
pubDate: 2026-12-06
tags: ['ai', 'learning', 'llm-infra']
draft: true
---

When you start learning AI infrastructure from scratch, you hear the phrase **KV cache** everywhere.

"The model fits in VRAM, until the KV cache blows it up."
"Long conversations eat your KV cache."
"Prefix caching reuses KV blocks."

I had the mental model down from reading notes and docs: the KV cache is the model's temporary scratchpad. Useful! Accurate! Also still felt a little bit like hand-waving, until I could actually open the hood and look at the tensors myself.

So I wrote a ~150-line Python script, pulled down a tiny open model (`HuggingFaceTB/SmolLM2-135M-Instruct`), turned on `use_cache=True`, and printed out `past_key_values` one token at a time.

Here's what the scratchpad actually looks like, why the math works out to the exact byte, and the one thing that surprised me once I saw the raw numbers.

## the scratchpad analogy (and where it stops)

Imagine an LLM reading a book one word at a time and writing a reply.

For every token it reads, the model jots down two quick notes inside each transformer layer:

- **Key:** a label that helps the model find this token again later when it becomes relevant.
- **Value:** the information from that token the model might want to pull into its next prediction.

When it's time to write the next word, the model is basically asking: "Which earlier tokens matter right now?" It compares its current query against the saved keys, then blends the matching values. That's attention.

The **KV cache** is the stack of those saved key and value notes. Without it, generating token #101 would mean rereading tokens #1 through #100 and rebuilding all their keys and values from scratch. With it, the model keeps the stack and only computes keys and values for the single new token.

It's a great analogy, with one important caveat: those "notes" are not English index cards. They're dense arrays of floating-point numbers, and we're about to look at them.

## prefill vs. decode (when the cache gets built)

LLM generation happens in two stages:

1. **Prefill (read the prompt).** The model processes all your input tokens at once and fills the cache with their keys and values. That's why a huge prompt can pause before the first answer token shows up.
2. **Decode (write the answer).** The model generates one token at a time. Each step reuses the cached keys and values from earlier tokens, then appends the new token's keys and values onto the end.

Because you're appending a new slice on every decode step, the cache grows linearly as the sequence gets longer. And if you're serving multiple users at once, each active request has its own scratchpad sitting in memory at the same time. That's the part that gets expensive fast.

## why the cache eats so much memory

Every token needs a Key vector and a Value vector in **every attention layer**. Multiply that across layers, KV heads, head size, sequence length, concurrent requests, and bytes per number, and you get the back-of-the-envelope formula everyone quotes:

```text
KV cache bytes = 2 × layers × KV heads × head_dim
                 × seq_len × batch_size × bytes_per_number
```

Quick legend for each term:

- `2`: one Key tensor and one Value tensor.
- `layers`: how many transformer layers keep their own cache.
- `KV heads`: the number of key/value heads. Modern models use **Grouped-Query Attention (GQA)**, where multiple query heads share a smaller number of KV heads specifically to shrink this cache.
- `head_dim`: how many numbers live in each head's vector.
- `seq_len`: total cached tokens so far (prompt + generated tokens).
- `batch_size`: how many sequences are active at once.
- `bytes_per_number`: `2` bytes for FP16/BF16, roughly `1` byte for an 8-bit cache (before scale metadata).

On a big production model like **Llama 3.1 70B** (80 layers, 8 KV heads, `head_dim = 128`, BF16), a single token costs:

```text
2 × 80 × 8 × 128 × 2 = 327,680 bytes (320 KiB per token)
```

At a 128K-token context (131,072 positions), that's **40 GiB of KV cache for one single request**. Eight concurrent requests at 32K tokens each need **80 GiB** of KV cache alone, before you count the model weights. No wonder "the model loaded fine, why did it OOM under traffic?" is such a classic AI infra rite of passage.

## peeking inside the cache locally

I didn't need a 70B model or a GPU cluster to watch this happen. I ran `HuggingFaceTB/SmolLM2-135M-Instruct` on my laptop CPU using `uv` (`uv run --with torch --with transformers kv_cache_peek.py`).

Why SmolLM2-135M? It's tiny (~270 MB), downloads in seconds, and uses **Grouped-Query Attention** just like the big models: 9 query heads sharing 3 KV heads (a 3:1 GQA ratio). That means we get to see `num_kv_heads < num_attention_heads` right in the tensor shapes.

The core of the script is just two PyTorch forward passes: one for prefill, and a loop that feeds one new token at a time alongside `past_key_values`:

```python
# Stage 1: Prefill the full prompt and ask for the cache back
with torch.no_grad():
    outputs = model(input_ids=input_ids, use_cache=True)

past = outputs.past_key_values
next_token = outputs.logits[:, -1, :].argmax(dim=-1, keepdim=True)

# Stage 2: Decode one token at a time, reusing past_key_values
for step in range(1, steps + 1):
    with torch.no_grad():
        outputs = model(
            input_ids=next_token,
            past_key_values=past,
            use_cache=True,
        )
    past = outputs.past_key_values
```

Here's the real terminal output from running it on the prompt `"A KV cache is a scratchpad that stores"`:

```text
=== Model Architecture ===
model:               HuggingFaceTB/SmolLM2-135M-Instruct
hidden_size:         576
num_hidden_layers:   30
num_attention_heads: 9  (query heads)
num_key_value_heads: 3  (KV heads -> GQA ratio 3:1)
head_dim:            64

=== Stage 1: Prefill ===
prompt:      'A KV cache is a scratchpad that stores'
token count: 10
tokens:      ['A', ' K', 'V', ' cache', ' is', ' a', ' scratch', 'pad', ' that', ' stores']
cache type:          DynamicCache
cached layers:       30
layer 0 K shape:     (1, 3, 10, 64)  (batch, num_kv_heads, seq_len, head_dim)
layer 0 V shape:     (1, 3, 10, 64)
dtype:               torch.float16 (2 bytes/elem)
formula bytes:       230,400 B (225.00 KiB)
actual tensor.nbytes:230,400 B (225.00 KiB)
exact match?:        True
bytes per token:     23,040 B (22.50 KiB)

=== Stage 2: Decode (6 tokens, 1 token per forward pass) ===
step 1: fed token ' the'       | K shape (1, 3, 11, 64) | total 253,440 B (247.50 KiB)     | delta +23,040 B (22.50 KiB) | match=True
step 2: fed token ' current'   | K shape (1, 3, 12, 64) | total 276,480 B (270.00 KiB)     | delta +23,040 B (22.50 KiB) | match=True
step 3: fed token ' state'     | K shape (1, 3, 13, 64) | total 299,520 B (292.50 KiB)     | delta +23,040 B (22.50 KiB) | match=True
step 4: fed token ' of'        | K shape (1, 3, 14, 64) | total 322,560 B (315.00 KiB)     | delta +23,040 B (22.50 KiB) | match=True
step 5: fed token ' the'       | K shape (1, 3, 15, 64) | total 345,600 B (337.50 KiB)     | delta +23,040 B (22.50 KiB) | match=True
step 6: fed token ' system'    | K shape (1, 3, 16, 64) | total 368,640 B (360.00 KiB)     | delta +23,040 B (22.50 KiB) | match=True

=== Result ===
text after 6 decode steps: 'A KV cache is a scratchpad that stores the current state of the system'
layer 0, head 0, token 0 key[:6]: [-1.1221, 0.2417, -0.469, -0.2286, 0.4055, -0.4138]
```

Look how clean that is! A few things jumped out at me right away:

1. **GQA is literally visible in the shape.** The model has 9 attention heads, yet the cached tensor shape is `(1, 3, 10, 64)`. That `3` is `num_key_value_heads`. Without GQA, this cache would be 3x bigger for the exact same prompt.
2. **The formula matches `tensor.nbytes` to the exact byte.** `2 × 30 × 3 × 64 × 10 × 1 × 2 = 230,400 bytes` (`225.00 KiB`). Not an approximation. An exact match.
3. **Every decoded token adds the exact same slice.** Watch the third dimension (`seq_len`) tick from `10 → 11 → 12 → 13 → 14 → 15 → 16`, and the memory climb by `+23,040 B` (`22.50 KiB`) every step. I only passed a single token into `model(...)`, yet the cache kept all the earlier tokens intact and stitched the new one onto the end.

## why an LLM can't introspect its own cache

Seeing that last line of output made something click for me:

```text
layer 0, head 0, token 0 key[:6]: [-1.1221, 0.2417, -0.469, -0.2286, 0.4055, -0.4138]
```

People sometimes talk about the KV cache like it's the model's "memory," or ask a chatbot "how big is your KV cache right now?" or "what did you cache from my last turn?"

The model has no idea. None.

First, the KV cache is **runtime state managed by the inference engine** (PyTorch, vLLM, TensorRT-LLM, etc.), not a tool or file the model can query. From inside the forward pass, attention layers simply read those float tensors to compute weighted sums. There is no "inspect my own RAM" operation wired into the weights.

Second, the cache isn't durable memory. The serving engine owns its lifetime. When a request finishes, those tensors are usually freed (or kept around in a prefix cache if the engine supports reusing identical prompt prefixes across requests). If the cache gets evicted, the model doesn't "remember" anything from it unless the full conversation text is sent back in the next prompt.

If you ask an LLM how much KV cache it's using, it will happily guess a plausible-sounding answer from training data, not by looking at `past_key_values`. Only the code running the model can actually measure `tensor.nbytes`.

## what this changed for me

I used to treat the KV cache as one of those "yeah yeah, GPU memory magic" terms you nod along to in architecture diagrams.

Running a 135M-parameter model on my laptop and watching `(1, 3, 10, 64)` turn into `(1, 3, 16, 64)` made the whole thing boring in the best way. It's not magic. It's a list of 30 layer pairs, each holding two float16 tensors whose third dimension grows by `+1` every time the model spits out a token.

Once you see that, the scary-sounding AI infra optimizations suddenly make sense too:

- **GQA:** shrink dimension 1 (`num_kv_heads`).
- **FP8 / INT8 KV cache:** shrink `bytes_per_number` from `2` to `1`.
- **Sliding-window attention:** cap dimension 2 (`seq_len`) so it stops growing forever.
- **Prefix caching:** reuse the first `N` slices of dimension 2 when two requests start with the same system prompt.
- **PagedAttention (vLLM):** store those slices in fixed-size blocks instead of one giant contiguous allocation so memory doesn't fragment.

Same tensors. Different tricks for keeping them from eating your GPU.

If you're learning AI infra from scratch too, I'd love to hear what small experiment made a concept finally click for you. 💙

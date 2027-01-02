# Hy4.1-flash native GGUF codecs

The native GGUF path preserves supported tensor codecs, including independent routed gate, up and down codecs.
Support and admission limits: [model guide](../models/hy41-flash.md).

## Arithmetic

Grouped decode reads each projection's actual codec. Mixed gate/up prompt products quantize inputs for each codec
separately before the clamped SwiGLU and down product. Prompt MMQ and decode can round differently; operation parity
uses independent double references, including quantized operands for MMQ. Packed Engram row bytes are independent of
their value count. Stored Q8_0 output weights are preserved; BF16 output weights retain load-time Q8_0 conversion.

## Full 100-chunk paired WikiText BF16 evaluation

The unchanged standard `Hy4.1-flash-NVFP4.basalt` pack was scored on main `4609361b2` and candidate `263e2c518` through
the decode path: 100 chunks of 512 tokens, 25,500 predictions, one token per step, FP16 KV, speculation off, exact routing.
Both builds held 96 GPU and 416 RAM experts per layer, frozen, with no file tier and 16 CPU workers. This checks the
previously supported path, not the quality of a newly supported mixed-codec checkpoint.

Reference: [`hy41flash-bf16-base.kld`](https://huggingface.co/datasets/jabbatheduck/basalt-kld/tree/a9683535040db0329dc217f9b307b1bec4125136),
SHA-256 `39cf1147c0f7f54b4ce370c27a9974af1681c9c24d01cabb1598cc8495c0c2bf`.
Reference PPL: 31.739637. Errors are one standard error from 2,000 whole-chunk bootstrap draws, seed 0;
differences use the same draws and aligned rows in both builds. Top-1 differences are percentage points.

| Build | Mean KLD | Top-1 (%) | PPL / BF16 |
| --- | ---: | ---: | ---: |
| Main `4609361b2` | 0.231016 ± 0.012224 | 85.905882 ± 0.363363 | 1.023398 ± 0.010401 |
| Candidate `263e2c518` | 0.231016 ± 0.012224 | 85.905882 ± 0.363363 | 1.023398 ± 0.010401 |
| Candidate − main | 0.000000 ± 0.000000 | 0.000000 ± 0.000000 | 0.000000 ± 0.000000 |

All row keys, targets, reference top picks and reference NLLs were checked before pairing. All 25,500 recorded score rows
matched at the output precision, so paired deltas and their bootstrap errors are zero; this is not a bitwise-logits claim.
The accompanying greedy check
used the three standard prompts and 256 tokens each: 768 tokens, all identical.

This is WikiText evaluation, not the BF16 conversation quality suite. It does not establish quality for the abliterated
Mix-128G checkpoint: the original BF16 reference does not isolate its checkpoint changes, and main cannot execute that
same mixed-codec pack. New codec combinations have operation-level parity and functional smoke coverage, not paired
checkpoint-level quality evidence. Raw rows, commands, binary hashes and confidence intervals accompany PR #5691.

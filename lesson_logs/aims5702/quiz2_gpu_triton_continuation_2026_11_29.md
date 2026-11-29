# AIMS5702 Coding Quiz 2 — GPU Programming continuation, 29 November 2026

**Evidence provenance:** student's detailed handover from a dedicated interactive L09 GPU Programming tutor; lecturer slides 67–70 and AIMS5702 Assignment 5 Problems C/D informed the tutoring. **All coding judged by static review**, not compiled or executed on CUDA/Triton hardware. The full transcript and attendance bank were not comprehensively audited during this window. No numbered attendance AQ questions were independently attempted. Earlier session: [28 November CUDA/GPU record](quiz2_gpu_concepts_pycuda_2026_11_28.md).

**Master syllabus mapping:** CUDA/PyCUDA -> **CP17 (1D), CP18 (2D)**; Triton elementwise -> **CP19**; tiled GEMM -> **CP20**; GPU memory/fusion -> **CP21**; FlashAttention -> **CP22**. Do not reinterpret exercise-local CP numbering as master tensor CP01–04. **CP16 ONNX coding was not attempted**.

## CUDA delayed recall — improved, but not full cold kernel integration

- **Ceiling division expressions reproduced cold on first attempt** (commutativity of the two added terms is fine):
  `(threads_per_block + n - 1) // threads_per_block`,
  `(block_width + width - 1) // block_width`,
  `(block_height + height - 1) // block_height`.
- 2D block tuple was initially confused with matrix dimensions and fixed after correction. Extra-thread accounting was **partial**: 2050 with 256 block -> nine blocks, but final-block valid-vs-invalid confused; 530 with 128 block -> five blocks, 18 valid final-block lanes, but previous block size incorrectly reused for unused-thread count.
- **Cold kernel logic:** for unfamiliar scaled addition `C[r,c] = A[r,c] + beta*B[r,c]`, global row/col indexes, row-major flattened offset, arithmetic and output assignment produced independently. Initially **omitted the guard**; after prompting, wrote reversed comparisons and swapped height/width. Later reconstructed `if (row < height && col < width)` after correction. **This is not an entirely cold correct integrated CUDA kernel**.
- **`SourceModule(source_code)` then `module.get_function("scaled_add")`** initially unrecalled; taught and subsequently reproduced. Record as **correct after teaching**, not first-attempt cold.
- **Integrated 2D Python wrapper cold correct** with `np.empty_like`, `cuda.In(a)`, `cuda.In(b)`, `cuda.Out(c)`, `np.int32(height/width)`, `np.float32(beta)`, correct argument order, `block=(32,8,1)` and ceil-sized `grid=(num_blocks_x,num_blocks_y,1)`. No actual run or output comparison.

| Master area | 29 Nov assessment | Remaining check |
|---|---|---|
| CP17 1D indexing / ceil | **Cold independent correct expressions** | Fresh integrated source→kernel→wrapper later |
| CP18 2D indexing/arithmetic/wrapper | **Cold correct individual kernel expressions and entire wrapper** | Boundary guard corrected *after* hints; clean combined first attempt still untested |
| CP18 unused-thread arithmetic | **Partial** | Do not use stale block width; compute final-block valid and unused lanes |
| `SourceModule` / `get_function` | **Correct after teaching** | Delayed retrieval of compilation and function name |

## Triton execution model and 1D kernel (CP19)

**Concept teaching:** program instances and axes (`tl.program_id(0)` reads current instance position along grid axis 0; it does *not* select program zero), `tl.arange` local vector offsets, program/tile index, and `triton.cdiv` for launches. Numerical vector offset examples were eventually correct **after teaching**. Distinguished tile width from physical CUDA thread count (physical mapping **not cold tested**).

**Memory:** `mask = offsets < N` (strict), boolean mask vs integer offsets, `tl.load(ptr + offsets, mask=mask, other=0.0)`, `tl.store(..., mask=mask)`, `other` replacement, pointer versus loaded value, and why masking a load does not automatically mask its store. Example numerical offsets `[16,17,18,19,20,21,22,23]` with N=19 produced `[True,True,True,False,False,False,False,False]` after corrections.

**1D code:** complete scaled subtraction **kernel** eventually independently reconstructed; wrapper mistakenly used `tl.cdiv` instead of `triton.cdiv`. Later fused operation `D[i]=(A[i]+B[i])*C[i]` was eventually correctly submitted with:
- `@triton.jit`, `tl.program_id(0)`, `pid*TILE + tl.arange(0,TILE)`, `offsets < N`;
- masked `tl.load` for A/B/C, correct arithmetic and masked `tl.store`;
- `torch.empty_like`, `grid=(triton.cdiv(N,TILE),)`, kernel launch.
**Important evidence caveat:** tutor revealed kernel corrections between an accidentally premature unfinished submission and final code. The final kernel is **successful guided reconstruction**, **not strictly unseen cold pass**; accompanying wrapper was written independently.

## Triton 2D elementwise (CP19)

Assignment 5 uses **R = total rows, S = total columns; BR = tile rows, BC = tile columns**. Preserve this notation when tutoring. The lesson used grid axis 0 as row programs, axis 1 as column programs:

```python
pid_row = tl.program_id(0)
pid_col = tl.program_id(1)
rows = pid_row * BR + tl.arange(0, BR)
cols = pid_col * BC + tl.arange(0, BC)
offsets = rows[:, None] * S + cols[None, :]
row_mask = rows[:, None] < R
col_mask = cols[None, :] < S
mask = row_mask & col_mask
```

The student initially confused total and tile dimensions, local versus global offsets, `tl.arange` exclusive upper bound, boolean masks and reversed comparisons. Numerical 2D offsets and mask then constructed correctly after correction. **Three-line mask expression is preferred** to avoid parentheses/operator mistakes.

Integrated scaled addition, fused scaled addition/multiplication, and final `C[r,c]=alpha*(A[r,c]-B[r,c])` exercises: independent recall of JIT, both program IDs, row/col vectors, offsets, masked loads/stores, arithmetic, allocation, 2D launch and argument order. **Final complete code not wholly correct cold**: one missing opening parenthesis in combined mask and some indentation/variable-name slips. Mark **substantial independent reconstruction / partial integrated pass**, **not flawless syntax**.

## Triton matrix multiplication (CP20) — guided only

Assignment 5 **Problem D** covered matrix shapes `A(M,N)`, `B(N,K)`, `C(M,K)`, B transposition via `b.T.contiguous()`, padded `BN = triton.next_power_of_2(N)` (N=19 -> BN=32, 13 padding positions), masked zeros, tile shapes BM/BK/BN, input/output indexing and output grid. A complete worked kernel/wrapper was shown, with **no cold independent full implementation**.

Key taught arithmetic:
```python
products = a_values[:, None, :] * bt_values[None, :, :]
result = tl.sum(products, axis=2)
```
with shapes `a_values(BM,BN)`, `bt_values(BK,BN)`, `products(BM,BK,BN)`, `result(BM,BK)`. Pairwise broadcasting and reduction-axis recall **not independently assessed**. Matrix multiplication is distinct from **FlashAttention coding**, which the lecturer reportedly excluded. Do **not** infer that every Triton GEMM code fragment is excluded; prioritize key blanks only under time limits.

## Remaining lecture and quiz risks

- **CP22 FlashAttention: entirely untaught**. Prioritize *conceptual* Q/K/V sizes, quadratic attention scores, global/HBM IO, tiled on-chip work, tilewise softmax non-composability, running max and normalizer, stable rescaling and sum of weighted values. User explicitly reports FlashAttention **implementation excluded** from exam.
- **CP16 ONNX: code unattempted**; must still teach export and numerical verification and collect a cold code-completion result.
- GPU remaining retrieval: memory coalescing, Tensor Core vs warp scheduler vs ALU, cache vs shared memory, why `tl.load` is not equivalent to explicitly allocating shared memory, matrix-mul logical byte counts vs physical resource occupancy.
- **Delayed code checks:** one brief fresh CUDA/PyCUDA full kernel/wrapper including `SourceModule` and both-coordinate bounds, one 2D Triton elementwise final syntax, and small CP20 expression blanks (`next_power_of_2`, broadcasting, `tl.sum(axis=2)`). No broad tutorial restart.
- Attendance themes AQ03 and AQ12–AQ18 remain eligible **but not attempted** in this session; ethics and earlier non-GPU MCQs have separate records.
- Fatigue was reported during matrix multiplication; guided teaching replaced independent assessment. Do not attribute all errors to fatigue or infer mastery from seeing a worked solution.

## Continuation

**Next GPU study:** FlashAttention concepts first; after that small cold GPU exercises, not a repeat of basic SM/warp tutorials. **Separately:** ONNX code, FC/CNN whole-network shape/parameter math, requested CNN and extra-emphasis Transformer slide reviews, 8 ethics + 8 technical MCQ variations where time, and the 2 Dec 60-minute mock. Timebox to protect ability to perform and sleep.

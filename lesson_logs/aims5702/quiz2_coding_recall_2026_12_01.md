# AIMS5702 Coding Quiz 2 — Tuesday 1 December coding recall

**Provenance:** student-provided full tutoring handover. All exercises **statically reviewed**, not executed/compiled. The student reported significant mental and physical exhaustion, and the session used scaffolds or refreshers for several topics. **Do not promote guided reconstruction to independent cold mastery.**

## Outcome by area

| Area | First assessment | After support | Remaining gap |
|---|---|---|---|
| **CP17 PyCUDA 1D** | Kernel body correct independently *within scaffold* (index/guard/arithmetic/C semicolons); wrapper partial | `SourceModule`, `get_function`, NumPy allocation, ceil division recovered | Full cold wrapper, scalar `np.int32`/`np.float32`, length argument, consistent names |
| **CP18 PyCUDA 2D** | Indexing, flattening, arithmetic, compilation, ceil divisions and grid/block largely correct; missing row multiplication, reversed bound and other omissions | Implementation logic repaired | Missing semicolons/comma/declaration, output allocation, arguments, guard `row < height && col < width` |
| **CP19 Triton 1D** | Student requested refresher; **no first cold implementation** | PID, offsets, mask, masked load/store, `triton.cdiv`, wrapper reconstructed | Carried earlier multiplication into changed operation, tried assigning `tl.store()`, indentation |
| **CP19 Triton 2D** | Student requested refresher; **no first cold implementation** | Row/column program IDs; `rows[:, None]*S+cols[None,:]`, combined row/col mask, load/store and launch reconstructed | Mask capitalization/names/brackets; arithmetic line omitted; user prefers exam-like single-line `(rows[:,None]<R)&(cols[None,:]<S)` |
| **CP16 ONNX** | Student requested refresher; **no first cold full workflow** | Lecturer export `model.cpu().eval()`, dummy tensor, `torch.onnx.export`, four flags, names/dynamic axes correct; runtime partly correct | `onnx.load` / `onnx.checker.check_model` (not `torch.onnx`), `InferenceSession(ONNX_PATH,...)`, `session.run(...)[0]`, correct `np.testing.assert_allclose`, NumPy conversion |
| **CP20 Triton GEMM** | Cold full implementation **not assessed** | Chunk-by-chunk taught and reconstructed, full final kernel attempted | Final **integrated recall partial**: wrong program ID API; A, BT and C width multipliers and A row bound confused; wrapper reviewed not independently attempted |

## PyCUDA key recall

```cpp
int col = blockIdx.x * blockDim.x + threadIdx.x;
int row = blockIdx.y * blockDim.y + threadIdx.y;
if (row < height && col < width) {
    int i = row * width + col;
}
```

```python
module = SourceModule(kernel_code)
kernel = module.get_function("kernel_name")
out = np.empty_like(a)
num_blocks = (n + threads_per_block - 1) // threads_per_block
# np.int32(height), np.int32(width), np.float32(alpha)
```

The 1D kernel was independently correct in a scaffold. 2D row formula initially accidentally reused `blockIdx.y` instead of `blockIdx.y * blockDim.y`. Bound check initially swapped height and width. C syntax and complete argument lists remained weak.

## Triton elementwise key recall

- 1D: `pid=tl.program_id(0)`; `offsets=pid*BLOCK_SIZE+tl.arange(0,BLOCK_SIZE)`; `mask=offsets<N`; masked `tl.load` and `tl.store`; `grid=(triton.cdiv(N,BLOCK_SIZE),)`.
- 2D A05 notation: total rows `R`, columns `S`; tile `BR`, `BC`:
```python
pid_row=tl.program_id(0)
pid_col=tl.program_id(1)
rows=pid_row*BR+tl.arange(0,BR)
cols=pid_col*BC+tl.arange(0,BC)
offsets=rows[:,None]*S+cols[None,:]
mask=(rows[:,None]<R)&(cols[None,:]<S)
```
Student explicitly preferred one-line combined mask for likely exam blanks; do not force different style.

## ONNX key recall

Export section was fully reconstructed **after refresher**. Runtime/verification still had namespace errors `torch.onnx.load` vs `onnx.load`, `torch.onnx.checker` vs `onnx.checker`, session given loaded model rather than `ONNX_PATH`, missing comma and `[0]`, wrong NumPy comparison API, and missing PyTorch output `.numpy()`.

Reference:
```python
onnx_model=onnx.load(ONNX_PATH)
onnx.checker.check_model(onnx_model)
ort_session=onnxruntime.InferenceSession(ONNX_PATH,providers=["CPUExecutionProvider"])
with torch.no_grad(): torch_output=model(x)
ort_output=ort_session.run(["output"],{"input":x.numpy()})[0]
np.testing.assert_allclose(ort_output,torch_output.numpy(),rtol=1e-4,atol=1e-5)
```

## Triton GEMM — A05 Problem D guided, integrated partial

Five kernel chunks (14 key lines): index vectors, load A, load transposed B, broadcast/reduce, store C. Matrices `A(M,N)`, `BT(K,N)`, `C(M,K)` have **row-major widths N, N, K respectively**. Transposed input `BT=b.T.contiguous()`, `BN=triton.next_power_of_2(N)`. Pairwise products and reduction were consistently correct after guided practice:
```python
products=a_values[:,None,:]*bt_values[None,:,:]
result=tl.sum(products,axis=2)
```
Final combined kernel had PID API error, A/BT widths and A bound errors, C width error. The complete wrapper was shown but not independently reconstructed. **Do not mark complete GEMM as mastered.** Do not restart extended GEMM tutoring before quiz.

## Cross-topic risks and next step

Repeated carryover of old model/kernel/graph identifiers, widths and operations; API namespace errors; punctuation/semicolons, missing computation/store/output extraction. A few reminders can repair isolated errors, but longer integrated first attempts remain unreliable.

**Wednesday 2 Dec:** keep review bounded. If well enough, 60-minute 50-mark **unseen exam-shaped mock** (Q1 8 ethics+8 technical; Q2/Q6 unknown conceptual; Q3–Q5 signalled ONNX/PyCUDA/Triton) plus selective review. In case of low energy, do **15–30min code-reference recall** with realistic partial blanks, not another multi-hour implementation session. Already used **all 27 primary L09 MCQs** on 30 Nov; do not reuse them as unseen. **CNN fresh blind network and Transformer conceptual review have not been completed** in this Tuesday coding session; check for separate evidence rather than assuming. The user has experienced worsening exhaustion and anxiety; protect sleep and assessment functioning. No code run.

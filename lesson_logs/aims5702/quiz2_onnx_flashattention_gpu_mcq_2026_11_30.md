# AIMS5702 Coding Quiz 2 — ONNX, FlashAttention, L09 technical MCQs and CNN start (30 November 2026)

**Source / evidence:** student's end-of-session report from the dedicated tutor, including code attempts and the exact GitHub bank IDs attempted. This preserves **first-submission evidence versus guided repair**; it is not a blind timed exam. ONNX code was **statically reviewed only**, not executed/exported. Tutor read L07 slides 43–51, revision, A04 p.8, L09 slides 72–84 and five GitHub attendance bank files; full transcripts were not exhaustively audited. No GitHub changes made by tutor.

**Quiz context:** Thu 3 Dec, 50 marks. Q1 is 16 MCQs/24 marks (8 ethics, 8 technical); lecturer has signalled the coding areas for Q3–Q5 (ONNX, PyCUDA, Triton); **Q2 and Q6 are undisclosed conceptual questions**. Do not treat their exact contents as known or assign per-question marks from a guessed distribution.

## ONNX — taught, independently attempted, not yet integrated pass

**Covered:** ONNX as portable model graph, model-weights vs graph, export vs ONNX Runtime inference, model `eval()`, `torch.no_grad()`, BatchNorm/Dropout eval behaviour, named I/O, dynamic batch axis, dtype/device, validation, CPUExecutionProvider, NumPy conversion, float tolerance.

**Lecturer/assignment export contract (A04 p.8):**
```python
model.cpu().eval()
dummy = torch.zeros(1, input_features)
torch.onnx.export(
    model, dummy, ONNX_PATH,
    dynamo=False, export_params=True, opset_version=17,
    do_constant_folding=True,
    input_names=["input"], output_names=["output"],
    dynamic_axes={"input": {0: "batch_size"}, "output": {0: "batch_size"}}
)
onnx_model = onnx.load(ONNX_PATH)
onnx.checker.check_model(onnx_model)
session = onnxruntime.InferenceSession(ONNX_PATH, providers=["CPUExecutionProvider"])
x = torch.randn(batch_size, input_features)
with torch.no_grad():
    expected = model(x)
actual = session.run(["output"], {"input": x.numpy()})[0]
np.testing.assert_allclose(actual, expected.numpy(), rtol=1e-4, atol=1e-5)
```
Numerical comparison was added to the lecturer's export/runtime pattern for verification. `dynamo=False`, `export_params=True`, `opset_version=17`, `do_constant_folding=True` are **course-specific configuration** used in this tutor's examples, not a claim about all PyTorch exporter versions.

**Guided repairs:** initially used `np.zeros` dummy and omitted eval; `ort_session.run` reversed output-list/input-map order, omitted `[0]`, and mistook `[0]` as first *sample* rather than first *output tensor*. These were explained. Correctly reconstructed `ort_session.run(["class_scores"], {"sensor_data": x.numpy()})[0]` in targeted practice.

**Integrated independently attempted** a new 12→64→4 model with graph input `readings`, output `scores`, dynamic batch, verification batch of six. Strong independent components: model preparation, example input (1,12), `torch.onnx.export` and its positional arguments, named lists and dynamic axes, `onnx.load`, `onnx.checker.check_model`, `onnxruntime.InferenceSession` API, `torch.no_grad()`, reference forward, `np.testing.assert_allclose`, float tolerances and NumPy conversion.

**Exact integrated cold errors:** `opset_version-17` rather than `=`; missing commas after named arguments; unable to recall CPU provider list; `torch.zeros(6,12)` rather than requested `x=torch.randn(6,12)`; inconsistent runtime-session variable; stale old graph names (`features`/`logits` instead of `readings`/`scores`); missing `[0]` on runtime output. This code **would not execute as submitted**. It is **partial independent success**, not an end-to-end pass.

**After repair:** correct CPU provider construction and `session.run(["estimates"], {"observations":x.numpy()})[0]` on changed example; one shape carryover (12 instead of specified 20) then corrected another changed shape question (dummy 1×36; verify 9×36; output 9×15). **Next:** ONE completely fresh cold export + inference + numeric equivalence scaffold on Tuesday; score original answer before corrections. Do not retutor the whole ONNX lesson.

## FlashAttention — conceptual teaching complete for MCQ purposes

L09 slides 72–84: Q/K/V, attention score `N×N`, expensive HBM traffic, on-chip tiling and fusion, global softmax normalisation across tiles, running max/denominator, incremental rescaling, equivalence to standard dense attention up to floating-point differences, quadratic arithmetic cost. Learner independently reasoned that 128×32 Q/K yield 128×128 scores, explained fusion/tiling and global softmax denominator, recalled max subtraction for stability. Running-max and rescale numerical details initially confused, subsequently repaired (`old max=6`, `new max=10`, factor `exp(-4)`). Both weighted numerator/denominator rescaling not fully independently secure, **not necessary to drill beyond quiz concept level**.

**Six relevant bank questions 6/6 correct:** AQ03-V01, AQ03-V02, AQ14-V01, AQ14-V02, X18, X19. FlashAttention **implementation excluded** per lecturer; stop numerical online-softmax derivation drilling. Mark **concepts covered for Q1**, not deep algorithm mastery.

## L09 technical attendance bank: all 27 attempted, 26/27 first submissions

**Source:** GitHub `lesson_logs/aims5702/coding_quiz_2_2026/ATTENDANCE_LECTURE_MAP.md` + `ATTENDANCE_SWITCH_BANK.md` + `ATTENDANCE_SWITCH_KEY.md` + original screenshots inventory + JSON. **27 L09-primary items:** **22 exact-option variants (21/22 correct)** plus **5 authored concept-switch variants (5/5 correct)**. This bank is practice, not an official examination distribution predictor. All 27 IDs below are now **USED**; exclude them from any later assessment claiming to be genuinely unseen.

| ID | Student response | Result at first submission |
|---|---|---|
| `AQ03-V01` | A | correct |
| `AQ03-V02` | A | correct |
| `AQ14-V02` | B | correct |
| `AQ14-V01` | B | correct |
| `X18` | A | correct |
| `X19` | A | correct |
| `AQ12-V01` | B | correct |
| `AQ12-V02` | D | correct |
| `AQ13-V01` | C | correct |
| `AQ13-V02` | A | correct |
| `AQ13-V03` | B | correct |
| `AQ13-V04` | D | correct |
| `AQ15-V01` | A | correct |
| `AQ15-V02` | C | correct |
| `AQ16-V01` | A | correct |
| `AQ16-V02` | C | correct |
| `X17` | B | correct |
| `AQ17-V01` | C | correct |
| `AQ17-V02` | A | correct |
| `AQ17-V03` | B | correct |
| `AQ17-V04` | D | correct |
| `X16` | B | correct |
| `AQ18-V01` | A | incorrect |
| `AQ18-V02` | B | correct after remediation |
| `AQ18-V03` | A | correct after remediation |
| `AQ18-V04` | D | correct after remediation |
| `X15` | B | correct after remediation |

**Error AQ18-V01:** chose ALU rather than **Tensor Core** as the specialised matrix-multiply-accumulate unit. Tutor clarified: ALU = general arithmetic/logic, Tensor Core = matrix multiply-accumulate, warp scheduler = choose ready warp/issue instructions, thread = logical execution entity. All subsequent AQ18 variants/X15 correct **after immediate repair**; use one **delayed cold hardware-component recall** on Tuesday, do not classify as durable mastery.

**Limits:** the 26/27 count is accurate **first submitted responses**, but these were sequential, related questions with between-question feedback, not a blind timed block. Later AQ18 answers came after teaching. Other GPU questions were largely correct; do not assume untested syntax or live compilation from MCQ recognition.

Family grouping reported by tutor (includes cross-family concept-switch IDs): AQ03 3/3, AQ14 3/3, AQ12 2/2, AQ13 4/4, AQ15 2/2, AQ16 3/3, AQ17 5/5, AQ18 4/5. None of these items should appear in the Wednesday mock as *unseen* questions.

## CNN — introduced, independent checks NOT completed

Opened L05 with flattening vs convolution parameter cost, local receptive fields, spatial parameter sharing, sliding kernels and feature-map creation. A 3×3 filter was shown on a 6×6 input. **No CNN conceptual question answered yet**. Resume exactly with:

> One 3×3 kernel operates on a single-channel grayscale image. If input resolution grows from 32×32 to 64×64, does the number of trainable kernel weights increase? Why? Ignore bias.

Then **teach and assess** multi-channel convolution, input/output channels, NCHW and stored conv weights, spatial output sizes/padding, biases and parameter counts, max/average pooling, flattening, FC layers, complete network shapes and total trainable parameters, ResNet identity gradients vs U-Net feature-concatenation shortcuts, U-Net segmentation vs classification, transfer-learning head classes vs input channels.

**No independent FC network calculation, no CNN→Pool→Flatten→Linear network calculation, and no CNN attendance items attempted on 30 Nov.** Original plan for two unseen each was not completed; at least **one unfamiliar complete FC and one unfamiliar complete CNN** are mandatory Tuesday, second each if sufficient time.

## Highest-risk remaining task order

1. **CNN/FC network maths** worked example → new independent *whole-network* shapes/weights/bias/parameters. Largest missed Monday block and relevant to undisclosed Q2/Q6.
2. **L06 Transformer conceptual review**, weighted toward rusty foundations; don't replace with another GPU review.
3. **Cold coding triad**: one ONNX new export/Runtime check; one PyCUDA 1D+2D guard/launch/SourceModule and one Triton 1D+2D vectorized mask/launch. Timebox instead of long reteaching.
4. **Triton GEMM** key Assignment 5 Problem D blanks only, guided example already done; cold `next_power_of_2`, `b.T.contiguous()`, pairwise broadcasting `a[:,None,:] * bt[None,:,:]` and `tl.sum(axis=2)`, no disproportionate full GEMM project.
5. **Delayed SM components**: Tensor Core, ALU, warp scheduler.
6. **Wednesday 2 Dec mock**: 60-min/50-mark 8 ethics+8 technical MCQs, plus secret-topic-style Q2/Q6 and signalled Q3–Q5 code blanks; keep any L09 questions already used out of *unseen* pool.

**Cross-session issue:** carrying previous problem's dimensions, graph names, variable names and block widths into a new task. Before submitting code: verify new problem dimensions, graph I/O names, consistent variables, API namespace, `=`/commas/parentheses, output extraction and return statements.

**Execution boundary:** zero ONNX/CUDA/Triton code was executed in these tutor sessions, all coding was statically reviewed. No skill statuses are promoted to mastery simply from corrections or recognition. User paused after extensive study; minimise context switching and do not overrun FTEC assignment deadline.

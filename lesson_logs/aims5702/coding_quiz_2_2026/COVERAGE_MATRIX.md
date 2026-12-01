# AIMS5702 Quiz 2 — front-loaded coverage ledger, 27 Nov update

This is a prioritisation and tracking grid, **not automatic mastery**. The audited study inventory remains **45 conceptual competency families + 23 coding/reasoning patterns** grouped from the 699-entry syllabus audit. For new preselected atomic IDs use the original master audit where available.

## Actual coding evidence — 1 Dec

[Detailed Tuesday first-attempt and assisted coding record](../quiz2_coding_recall_2026_12_01.md). **No code was executed.** Fatigue reported; preserve cold-vs-guided distinctions.

| Master pattern | Evidence | Still risky |
|---|---|---|
| **CP17** | 1D CUDA kernel body correct **within scaffold**; wrapper required repair | `SourceModule`, `get_function`, NumPy output, ceil division, scalar conversions, N parameter, variable names |
| **CP18** | 2D col/flat index and operation and grid mostly cold-correct | Wrong row multiplier, height/width guard, C semicolons, wrapper argument completeness |
| **CP19** | Triton 1D/2D offsets/masks/loads/stores/launch successful **after refresher** | No first-attempt cold full implementation; missing arithmetic, combined-mask syntax and indentation |
| **CP16** | ONNX export correct **after refresher** | Runtime `onnx` namespace, session filename, `run(...)[0]`, NumPy compare and output conversion |
| **CP20** | Triton GEMM all 5 chunks practised; pairwise broadcasting/reduction correct in drills | Final combined kernel partial (program ID and A/BT/C width choices); full wrapper only viewed |
| **L05/L06** | No new assessment in Tuesday *coding* window | Blind CNN whole-network, Transformer core concepts still need independent checks if capacity |

No durable mastery claims from guided repairs. User's capacity constraints warrant short exam-shaped revision rather than further long implementation tutorials.

## Evening evidence update — 30 Nov CNN review

[Full tutor record and solved network](../quiz2_cnn_evening_2026_11_30.md). L05 essential convolution/multichannel/channel conventions, pooling/flatten, linear/parameter counting, ResNet/U-Net, segmentation/classification and transfer-learning topics **taught**. Unfamiliar complete network **9,581 total params independently correct**, but first-attempt per-layer shape/weight syntax needed explanations during the sequence. **Not a blind end-to-end calculation pass**; no CNN attendance MCQ IDs used.

**Still needed:** one short fresh whole-network cold CNN worksheet; FC-only changed example only if capacity, especially `(C_out,C_in,K_h,K_w)`, batch-v-channel dimension and spatial `+1`. ResNet gradient concept only taught. **No repeat full L05 teaching**.

## Actual evidence ledger — 30 Nov ONNX, FlashAttention, L09 MCQs

[Full 30 Nov attempt-level report and all 27 used bank IDs](../quiz2_onnx_flashattention_gpu_mcq_2026_11_30.md). All coding reviewed statically, not executed; sequential MCQs had feedback after each attempt, so 26/27 first-submission correct is **not** a blind mock.

| Master CP / area | New evidence | Remaining test |
|---|---|---|
| **CP16 — ONNX** | Portable graph/export/runtime taught; many components recalled without scaffolding; **full integrated new model answer partial** (wrong `opset_version-`, commas, provider, test batch, I/O names, `[0]`) | One fresh cold complete export→validation→ORT inference→numeric check; compare exact current names and shapes |
| **CP22 — FlashAttention** | Concepts complete at lecturer MCQ level, **6/6 relevant bank items correct**; QKᵀ `128×128`, fusion and tiling reasoned independently | Do **not** drill full online-softmax formulas or FlashAttention kernel (reported excluded) |
| **L09 technical MCQs** | **27/27 L09-primary variants attempted**, **26/27 first submissions correct**; 21/22 exact-original-options and 5/5 newly authored choices | All IDs now used; **AQ18-V01** ALU vs Tensor Core misconception repaired immediately; delayed cold hardware recall |
| **L05 CNN and FC whole networks** | Intro convolution/parameter sharing taught; **no CNN question attempted** | Multi-channel convolution, conv/pool/flatten/FC shapes/weights/bias/counts, at least 1 unseen FC and 1 unseen CNN worksheet; architecture questions and transfer learning |
| **CP17/18/19/20 GPU coding** | No new code assessment in Monday ONNX/MCQ session; Sunday statuses remain | Timeboxed cold PyCUDA 1D/2D, Triton 1D/2D, CP20 key padded-B/transposition/broadcast/reduction blanks |

**Mock freshness:** bank L09 variants **AQ03-V01/V02, AQ14-V01/V02, X18/X19, AQ12-V01/V02, AQ13-V01..V04, AQ15-V01/V02, AQ16-V01/V02, X17, AQ17-V01..V04, X16, AQ18-V01..V04 and X15** have all been seen. Do not count them as fresh Wednesday cold questions. The bank's 27-L09 and 19-L07 frequency is *authored variant count*, not lecturer exam topic odds.

## Actual evidence ledger — 29 Nov GPU continuation

**Source:** [29 Nov GPU/Triton handover](../quiz2_gpu_triton_continuation_2026_11_29.md). Static code review, not actual GPU execution; don't infer exact tested AQ questions or delayed mastery.

| Master CP | What was demonstrated | Still unresolved |
|---|---|---|
| **CP17/CP18 — 1D/2D CUDA and PyCUDA** | Correct cold ceiling-division expression, 2D row/col flattened index and computation, and entirely correct **2D Python wrapper** | Complete kernel bounds guard was wrong/omitted until guided; first retrieval of `SourceModule`/`.get_function` failed (then repaired); unused-thread arithmetic partial |
| **CP19 — Triton elementwise (1D/2D)** | Mask/load/store/offsets/launch and computation reconstructed extensively; final fused 1D code corrected after teaching; 2D independent almost correct | `tl.cdiv` vs `triton.cdiv`, combined-mask parentheses, naming/indentation; clean end-to-end cold code still needed |
| **CP20 — Triton GEMM** | Guided Assignment 5 Problem D numerical example, `BN` power-of-two, shapes and `tl.sum(axis=2)` explained | No independent kernel/wrapper; even broadcasting/reduction fragments untested cold |
| **CP21 — GPU memory** | Previous fusion/warp work retained | Coalescing, cache vs shared and component distinctions need brief review |
| **CP22 — FlashAttention** | **Untaught** | Lecture concepts only; implementation reportedly excluded |
| **CP16 — ONNX** | **No coding evidence** | Export+runtime verification scaffold required |

**Next:** FlashAttention conceptual study, ONNX coding, short CUDA guard/compiler and clean 2D Triton retrieval; preserve FC/CNN shape/parameter and Transformer lecture-deck targets. Tutor-local exercise labels never replace master CP IDs.

## Actual evidence ledger — 28 Nov update

**Source:** [28 Nov reported GPU teaching and PyCUDA coding handover](../quiz2_gpu_concepts_pycuda_2026_11_28.md). This is *self-reported tutoring evidence*, graded statically rather than compiled/executed on a GPU. Original lecture/audit coverage counts are unchanged.

| Master CP | Evidence to record | Boundary / next cold check |
|---|---|---|
| **CP17 — CUDA 1D + PyCUDA host** | Correct cold 1D index/guard and later correct complete 1D host wrapper; correct `cuda.InOut` in an accumulation variant | One kernel had sign/syntax error; combined cold correctness, compilation via `SourceModule`/`.get_function` not tested |
| **CP18 — CUDA 2D** | Correct cold row/col index, row-major flattening and both-coordinate bounds guard after instruction; 2D grid/block formulas demonstrated in isolated task | **Final integrated cold task incorrect** due to both grid ceiling-division expressions: recheck before calling the pattern independent end-to-end |
| **CP19 — Triton elementwise/tile** | Introduced program IDs, `tl.arange`, vector offsets | No mask/load/store/launch coding; **not cold tested** |
| **CP20 — Triton GEMM/tile** | No independent coverage recorded | Only essential tiled components later, not full GEMM |
| **CP21 — GPU architecture/memory/fusion** | Warps, divergence, scheduling, 1D/2D indexing and fused/unfused memory traffic conceptually demonstrated; registers/shared/L1/L2/global taught | Tensor Core/scheduler contrast, coalescing and hierarchy not tested cold |
| **CP22 — FlashAttention** | **Not taught** | L09 IO/tiled attention and online softmax still due |
| **CP16 — ONNX** | No coding attempt reported on 28 Nov | Still needs export/verification scaffold |

**CAUTION:** GPU tutor called its *own* 1D kernel, wrapper, 2D kernel and wrapper tasks 'CP01–CP04'. Those labels are **session-local**, NOT master AIMS5702 CP01–04 tensor patterns. No topic status is auto-upgraded.

## Dates and evidence gates

- **27 Nov:** CP01–03 tensor consolidation *reported* in user handover (mixed transfer 4/5 cold; final `argmax` repair guided); CP04 interpolation deprioritised. Teach ethics EU/HK/China and begin altered-attendance daily drills.
- **28 Nov ACTUAL:** GPU conceptual teaching and substantial 1D/2D CP17/18 PyCUDA coding; late integrated **ceiling-division failure**, independent `SourceModule` not tested. ONNX not done; Triton intro only; FlashAttention untouched.
- **29 Nov ACTUAL:** CUDA ceiling division and 2D Python wrapper independently correct, kernel guard corrected after teaching. Triton 1D/2D code extensively practised with minor API/syntax errors; CP20 matrix multiplication taught via worked example. **FlashAttention (CP22) and ONNX coding (CP16) NOT attempted**.
- **30 Nov ACTUAL (including evening):** ONNX export/verification taught (integrated cold partial), FlashAttention concept 6/6, **27 L09 MCQs 26/27**. CNN essentials and **one feedback-assisted full CNN network** completed (total 9,581 cold correct); **blind CNN + separate FC-only calculation not yet done**; mandatory **2 independent unfamiliar FC network worksheets + 2 independent CNN→pool→flatten→FC network worksheets**, with per-layer shapes/weight/bias/parameter counts; stable softmax, cross-entropy, training loop (time permitting).
- **1 Dec ACTUAL (coding session):** PyCUDA 1D kernel correct in scaffold, 2D partial; Triton 1D/2D and ONNX assessed **after refreshers**; GEMM chunks guided, combined partial. CNN/Transformer work not assessed in that session. No code executed. FlashAttention remains done at MCQ level.
- **2 Dec:** full 60-min exam-shaped mock; 3 Dec light recall/assessment.

## Mandatory weight and output checkpoints (retained, moved to Monday)

| Layer | Input/output shapes | Stored weight shape | Bias shape | Parameter count |
|---|---|---|---|---|
| `nn.Linear(I,O)` | `(B,I)` → `(B,O)` | `(O,I)` (lecture input-first view sometimes `(I,O)`) | `(O,)` | `I*O+O` |
| `nn.Conv2d(Cin,Cout,Kh×Kw)` ungrouped, bias | `(B,Cin,H,W)` → `(B,Cout,Hout,Wout)` | `(Cout,Cin,Kh,Kw)` | `(Cout,)` | `Cout*(Cin*Kh*Kw+1)` |
| `ReLU` / pooling / flatten | Shapes change according to layer; no learned weights | None | None | 0 |

Practice simple stride-one conv output calculation with padding/kernel and mean versus max pooling. A pool and flatten change features supplied to a following linear layer (which **does** change its parameter count). Complete all four unseen networks cold and then an altered delayed check. No automatic promotion based on MCQ recognition.

## Technical attendance and ethics MCQ coverage

- **16 MCQs in 60-min final quiz overall** = **8 ethics + 8 technical** (24 marks). Lecturer reportedly said **≥6 of the eight technical** are modified attendance questions **with unchanged options A–D**. Drill **all eight** as attendance variants daily for practice but retain two out-of-bank technical questions in at least the mock so the drill doesn't assume a guarantee.
- Rotate **18 distinct themes from 20 images**, preserve question IDs, new scenario, original answer choices and unique-answer validation (AQ01 broadcast two valid answers; AQ09 BatchNorm caveat). [TECHNICAL_ATTENDANCE_BANK](TECHNICAL_ATTENDANCE_BANK.md).
- Ethics target is lecturer's L07 slides/transcript and original EU risk-level examples/consequences, HK Government framework and mainland China approach. Not a broader AI-law syllabus. [ETHICS_EXAM_SCOPE](ETHICS_EXAM_SCOPE.md).

## Conceptual-family ledger (all 45 retained)

| Family | Audited family | Scheduled contact | Mastery boundary |
|---|---|---|---|
| F01 | Learning problem/dataset scale | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F02 | Image/labels representation | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F03 | Numeric formats and precision | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F04 | Tensor/model memory accounting | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F05 | Tensor creation/shape/arithmetic | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F06 | Broadcasting/singletons | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F07 | Basic/advanced indexing | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F08 | Storage/strides/views/contiguity | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F09 | Reshape/transpose/concat | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F10 | Reductions/einsum | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F11 | Bilinear interpolation | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F12 | Code conventions/testing/reproducibility | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| F13 | Host/device operations | 27 Nov: tensor evidence / 30 Nov: DL basics as relevant | Cold versus guided evidence only; unassessed atoms remain untested |
| T01 | Dataset transforms/batching | 30 Nov: DL basics; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| T02 | Linear models/MLP | 30 Nov: DL basics; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| T03 | Activations/norm/dropout | 30 Nov: DL basics; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| T04 | Softmax/cross-entropy/stability | 30 Nov: DL basics; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| T05 | Optimization/training/evaluation | 30 Nov: DL basics; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| C01 | Convolution params | 30 Nov: FC/CNN; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| C02 | CNN padding/stride/output shape | 30 Nov: FC/CNN; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| C03 | Pooling | 30 Nov: FC/CNN; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| C04 | Receptive field/U-Net/segmentation | 30 Nov: FC/CNN; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| C05 | ResNet/architecture design | 30 Nov: FC/CNN; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| G01 | Autograd/elemental backward | 30 Nov: FC/CNN; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| G02 | Manual linear gradients | 30 Nov: FC/CNN; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| G03 | Manual convolution gradients | 30 Nov: FC/CNN; 1 Dec: delayed recall | Cold versus guided evidence only; unassessed atoms remain untested |
| R01 | QKV/attention | 1 Dec: Transformer / attention | Cold versus guided evidence only; unassessed atoms remain untested |
| R02 | Multi-head shapes/modules | 1 Dec: Transformer / attention | Cold versus guided evidence only; unassessed atoms remain untested |
| R03 | Positional encodings/RoPE | 1 Dec: Transformer / attention | Cold versus guided evidence only; unassessed atoms remain untested |
| R04 | Patch/CLS/text application | 1 Dec: Transformer / attention | Cold versus guided evidence only; unassessed atoms remain untested |
| R05 | Causal masks/decoding | 1 Dec: Transformer / attention | Cold versus guided evidence only; unassessed atoms remain untested |
| I01 | Inference/training differences | 28 Nov: ONNX; 1 Dec: inference | Cold versus guided evidence only; unassessed atoms remain untested |
| I02 | Quantization/fusion | 28 Nov: ONNX; 1 Dec: inference | Cold versus guided evidence only; unassessed atoms remain untested |
| I03 | ONNX/IR | 28 Nov: ONNX; 1 Dec: inference | Cold versus guided evidence only; unassessed atoms remain untested |
| I04 | Annotation/augmentation | 28 Nov: ONNX; 1 Dec: inference | Cold versus guided evidence only; unassessed atoms remain untested |
| E01 | AI governance frameworks | 27 Nov: ethics teaching; 28 Nov–3 Dec daily retrieval | Cold versus guided evidence only; unassessed atoms remain untested |
| E02 | Synthetic content/copyright/provenance | 27 Nov: ethics teaching; 28 Nov–3 Dec daily retrieval | Cold versus guided evidence only; unassessed atoms remain untested |
| E03 | Human-centred ethics/dependency | 27 Nov: ethics teaching; 28 Nov–3 Dec daily retrieval | Cold versus guided evidence only; unassessed atoms remain untested |
| U01 | GPU foundations/SIMD-SIMT | 28 Nov: PyCUDA; 29 Nov: cold triad; 1 Dec: recall | Cold versus guided evidence only; unassessed atoms remain untested |
| U02 | GPU warp/grid/block/SM launch | 28 Nov: PyCUDA; 29 Nov: cold triad; 1 Dec: recall | Cold versus guided evidence only; unassessed atoms remain untested |
| U03 | CUDA indexing/PyCUDA | 28 Nov: PyCUDA; 29 Nov: cold triad; 1 Dec: recall | Cold versus guided evidence only; unassessed atoms remain untested |
| U04 | GPU traffic/fusion | 28 Nov: PyCUDA; 29 Nov: cold triad; 1 Dec: recall | Cold versus guided evidence only; unassessed atoms remain untested |
| U05 | Triton elementwise/tile | 29 Nov: Triton / GPU concepts; 1 Dec: recall | Cold versus guided evidence only; unassessed atoms remain untested |
| U06 | Triton GEMM/reduction tiling | 29 Nov: Triton / GPU concepts; 1 Dec: recall | Cold versus guided evidence only; unassessed atoms remain untested |
| U07 | FlashAttention/online softmax | 29 Nov: Triton / GPU concepts; 1 Dec: recall | Cold versus guided evidence only; unassessed atoms remain untested |

## Coding/reasoning-pattern ledger (all 23 retained)

| Pattern | Audited pattern | Scheduled contact | Target depth |
|---|---|---|---|
| CP01 | Tensor shape/dtype/size/device | 27 Nov evidenced; 1 Dec quick recall | A: cold+transfer |
| CP02 | Broadcast/reshape/storage | 27 Nov evidenced; 1 Dec quick recall | A: cold+transfer |
| CP03 | Reductions/einsum | 27 Nov evidenced; 1 Dec quick recall | A: reductions; einsum omitted by lecturer |
| CP04 | Bilinear interpolation | Deprioritised; only if time | B (deprioritised) |
| CP05 | Naive/stable softmax | 30 Nov; 1 Dec recap | A: cold+transfer |
| CP06 | DataLoader/transforms | 30 Nov; 1 Dec recap | B: component cold |
| CP07 | MLP train/eval | 30 Nov; 1 Dec recap | A: cold+transfer |
| CP08 | Conv shapes/params/pool/RF | 30 Nov; 1 Dec recap | A: full CNN-to-FC shapes/weights/parameters |
| CP09 | Elemental/linear backprop | 30 Nov; 1 Dec recap | A: cold+transfer |
| CP10 | Conv backward | 30 Nov; 1 Dec recap | B: critical gradient expressions |
| CP11 | Residual projection | 30 Nov; 1 Dec recap | B: component cold |
| CP12 | Scaled attention/multihead | 1 Dec | A: cold+transfer |
| CP13 | Sinusoidal/RoPE | 1 Dec | A: key expressions cold |
| CP14 | ViT patches/CLS | 1 Dec | B: component cold |
| CP15 | Causal masks/LayerNorm/dropout | 1 Dec | B/C: blanks and interpretation |
| CP16 | Quantization/fusion/ONNX | 28 Nov ONNX; 29 Nov triad; 1 Dec recall | B/A: export and verification scaffold cold |
| CP17 | CUDA 1D/PyCUDA launch | 28 Nov PyCUDA; 29 Nov triad; 1 Dec recall | A: kernel + wrapper cold |
| CP18 | CUDA 2D flattened | 28 Nov PyCUDA; 29 Nov triad; 1 Dec recall | A: kernel + wrapper cold |
| CP19 | Triton offsets/masked tiles | 29 Nov Triton; 1 Dec recall | A: kernel cold+transfer |
| CP20 | Triton GEMM/tl.sum | 29 Nov Triton; 1 Dec recall | B: essential tile/reduction blanks, not full GEMM |
| CP21 | GPU fusion/memory hierarchy | 29 Nov concepts; 2 Dec mock | C: numerical/explanation |
| CP22 | Online softmax/FlashAttention | 29 Nov concepts; 2 Dec mock | C: tiled softmax/IO only |
| CP23 | Ethics case distinctions (non-code) | 27 Nov teaching; daily ethics MCQs | MCQ case reasoning |

## Source/effort boundaries

- Lecturer said: `einsum` and SIMD not on exam, no convolution-stride calculations; full FlashAttention kernel unlikely. Bilinear interpolation is user-deprioritised **not confirmed excluded**.
- Mark each family **taught**, **cold checked**, **guided**, or **untested** by actual evidence; the date column indicates targeted contact, not completion. Long-tail audited atoms not individually tested remain untested.
- Weekend milestone is **ONNX/PyCUDA/Triton cold reproduction**, *not* an excuse to drop FC/CNN layer mathematics.

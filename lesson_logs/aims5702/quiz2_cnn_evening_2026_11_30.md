# AIMS5702 Quiz 2 — CNN evening continuation, Monday 30 November 2026

**Source:** student-supplied dedicated tutor handover. Learner reported substantial mental and physical exhaustion; tutor deliberately limited the scope. CNN calculations were **mathematically reviewed only**: no PyTorch execution. Lecture L05 slides including 39–42, 95–97 and 108 were referenced; comprehensive CNN transcript/DL Basics cross-check not completed. No technical attendance-bank CNN question IDs attempted or consumed.

## What was covered

- Convolution's local receptive fields and spatial weight sharing; multi-channel feature maps; activation, weight and bias tensor conventions in PyTorch.
- Padding and spatial output; max vs average pooling; flattening preserving batch; linear layers; total trainable parameters.
- ResNet residual addition `F(x)+x` and identity-gradient route (taught, no dedicated independent gradient check).
- U-Net encoder/decoder feature reuse through high-resolution skip connections (**student independently explained purpose correctly**), classification vs dense semantic segmentation (taught, not separately cold assessed), transfer-learning output head changes (**student independently answered correct RGB-to-eight-classes head modification**).
- Independently explained **a reused fixed 3×3 grayscale filter retains nine kernel weights despite doubling input resolution**, excluding bias.

### Reference formula and conventions

With dilation 1, `H_out = floor((H_in + 2P - K)/S) + 1` (analogous width).
- Activation `(B, C, H, W)`; Conv2d stored weight `(C_out, C_in, K_h, K_w)`; bias `(C_out,)`; params `C_out * C_in * K_h * K_w + C_out`.
- Linear stored weight `(out_features, in_features)`, bias `(out_features,)`; params `in*out + out`.
- 2×2 stride-2 pooling with no padding halves even spatial dimensions; activation and flatten add no trainable parameters.

### Full worked network then an unfamiliar network

After a complete worked two-convolution network, student calculated this changed network **one layer at a time with feedback between layers**:

```python
model = nn.Sequential(
    nn.Conv2d(1, 6, kernel_size=5, padding=2),
    nn.ReLU(), nn.MaxPool2d(2, stride=2),
    nn.Conv2d(6, 12, kernel_size=3, padding=0),
    nn.ReLU(), nn.MaxPool2d(2, stride=2),
    nn.Flatten(), nn.Linear(432, 20), nn.ReLU(), nn.Linear(20, 5)
)
x = torch.randn(8, 1, 28, 28)
```

| Layer | Output shape | Weight | Bias | Parameters |
|---|---|---|---|---:|
| Conv1 | (8,6,28,28) | (6,1,5,5) | (6,) | 156 |
| ReLU | (8,6,28,28) | — | — | 0 |
| Pool1 | (8,6,14,14) | — | — | 0 |
| Conv2 | (8,12,12,12) | (12,6,3,3) | (12,) | 660 |
| ReLU | (8,12,12,12) | — | — | 0 |
| Pool2 | (8,12,6,6) | — | — | 0 |
| Flatten | (8,432) | — | — | 0 |
| Linear1 | (8,20) | (20,432) | (20,) | 8660 |
| ReLU | (8,20) | — | — | 0 |
| Linear2 | (8,5) | (5,20) | (5,) | 105 |
| **Total** | | | | **9581** |

**Evidence boundary:** student independently obtained **the correct 9,581 total parameters**; conv parameter arithmetic, flatten, linear shapes/counts and classifier-head adaptation were independently correct. Initial conv weight ordering reversed input/output channels; output activation dimensions at times conflated batch with channel; spatial output formula initially put `+1` in the numerator. These errors were **corrected during teaching**. Final network was successful **with between-layer feedback**, **not** a fully blind integrated success.

**Useful mnemonic:** *Activations batch first; stored weights output first; biases one per output channel/feature.*

## What remains

- One **short delayed, entirely cold** unfamiliar Conv→Pool→Flatten→Linear whole-network calculation. Check all intermediate activations, stored weights/biases and individual/total parameters without between-layer hints; do not repeat full CNN lecture.
- Dedicated unfamiliar **FC-only** network calculation was deferred, as were a second CNN worksheet, CNN attendance bank MCQs, additional receptive-field tasks, broader architecture history.
- ResNet gradient identity shortcut, CNN vs segmentation and network-shape pitfalls can receive brief changed checks if time.
- **Tuesday remains constrained:** prioritize Transformer conceptual review (learner feels rusty) and compact cold ONNX/PyCUDA/Triton checks, with A05 GEMM key expressions optional. Q2/Q6 are undisclosed conceptual topics. Protect Wednesday timed mock if energy permits.
- **Health/capacity:** learner reported exhaustion and stopped; no additional technical study tonight. Do not compensate with a longer Tuesday plan.

No status automatically promoted from corrected work, sequential assessment or statically reviewed calculations.

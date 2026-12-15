# H3 FaceRefine · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### MiniMax H3/Face Refine

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [H3 Face Mask (SAM)](ports-01.md#node-1) | `H3FaceMaskSAM` | 6 / 0 | `MASK` · `STRING` |
| [H3 Face Stitch Back](ports-01.md#node-2) | `H3FaceStitch` | 9 / 2 | `IMAGE` |
| [H3 Face Track + Crop](ports-01.md#node-3) | `H3FaceTrackCrop` | 11 / 16 | `IMAGE` · `H3FACEXFORM` · `STRING` … |
| [H3 Face Transform Info](ports-01.md#node-4) | `H3FaceTransformInfo` | 2 / 0 | `STRING` |
| [H3 Inject Video Latent (img2img)](ports-01.md#node-5) | `H3InjectVideoLatent` | 3 / 0 | `LATENT` · `STRING` |
| [H3 Load Video + Face Select](ports-01.md#node-6) | `H3FaceSelect` | 6 / 12 | `IMAGE` · `AUDIO` · `H3FACEPICK` … |
| [H3 Per-Frame Denoise](ports-01.md#node-7) | `H3PerFrameDenoise` | 10 / 0 | `LATENT` · `STRING` · `MODEL` |

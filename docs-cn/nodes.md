# H3 FaceRefine · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### MiniMax H3/Face Refine

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [H3 Face Mask (SAM)](ports-01.md#node-1) | `H3FaceMaskSAM` | 6 / 0 | `MASK` · `STRING` |
| [H3 Face Stitch Back](ports-01.md#node-2) | `H3FaceStitch` | 9 / 2 | `IMAGE` |
| [H3 Face Track + Crop](ports-01.md#node-3) | `H3FaceTrackCrop` | 11 / 16 | `IMAGE` · `H3FACEXFORM` · `STRING` … |
| [H3 Face Transform Info](ports-01.md#node-4) | `H3FaceTransformInfo` | 2 / 0 | `STRING` |
| [H3 Inject Video Latent (img2img)](ports-01.md#node-5) | `H3InjectVideoLatent` | 3 / 0 | `LATENT` · `STRING` |
| [H3 Load Video + Face Select](ports-01.md#node-6) | `H3FaceSelect` | 6 / 12 | `IMAGE` · `AUDIO` · `H3FACEPICK` … |
| [H3 Per-Frame Denoise](ports-01.md#node-7) | `H3PerFrameDenoise` | 10 / 0 | `LATENT` · `STRING` · `MODEL` |

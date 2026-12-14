<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="H3 FaceRefine · 跟踪视频人脸并将精修画面贴回原位"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

跟踪视频中的目标人脸，裁出局部画面并保存坐标变换信息。可用 SAM 生成面部蒙版，按帧调整降噪强度，再将精修结果贴回原视频。

## 使用示例

![选定目标人脸 → 跟踪并裁出局部区域 → 用面部蒙版精修 → 按原位置贴回视频](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.1.7**　·　**7** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-h3-facerefine-offline@1.1.7 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **H3 Face Mask (SAM)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [H3 Face Mask (SAM)](docs-cn/ports-01.md#node-1) | `H3FaceMaskSAM` | 6 / 0 | `MASK` · `STRING` |
| [H3 Face Stitch Back](docs-cn/ports-01.md#node-2) | `H3FaceStitch` | 9 / 2 | `IMAGE` |
| [H3 Face Track + Crop](docs-cn/ports-01.md#node-3) | `H3FaceTrackCrop` | 11 / 16 | `IMAGE` · `H3FACEXFORM` · `STRING` … |
| [H3 Face Transform Info](docs-cn/ports-01.md#node-4) | `H3FaceTransformInfo` | 2 / 0 | `STRING` |
| [H3 Inject Video Latent (img2img)](docs-cn/ports-01.md#node-5) | `H3InjectVideoLatent` | 3 / 0 | `LATENT` · `STRING` |
| [H3 Load Video + Face Select](docs-cn/ports-01.md#node-6) | `H3FaceSelect` | 6 / 12 | `IMAGE` · `AUDIO` · `H3FACEPICK` … |
| [H3 Per-Frame Denoise](docs-cn/ports-01.md#node-7) | `H3PerFrameDenoise` | 10 / 0 | `LATENT` · `STRING` · `MODEL` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-h3-facerefine-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-H3-FaceRefine](https://github.com/Carasibana/ComfyUI-H3-FaceRefine.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`10` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>

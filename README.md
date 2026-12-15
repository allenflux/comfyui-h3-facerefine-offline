# H3 FaceRefine

简体中文 · [English](README.en.md)

## 简介

跟踪视频中的目标人脸，裁出局部画面并保存坐标变换信息。

**主要功能**

- 按参考人脸或索引选择跟踪对象
- 分别平滑裁切位置和尺寸变化
- 用 SAM 蒙版精修局部并按坐标贴回

<details>
<summary>常用参数的可选值</summary>

- [H3 Face Track + Crop](docs-cn/ports-01.md#node-3) · `canvas_mode`  
  `manual` · `auto_no_downscale` · `auto_capped_768`
- [H3 Face Track + Crop](docs-cn/ports-01.md#node-3) · `smooth_method`  
  `gaussian` · `savgol` · `moving_average`
- [H3 Face Track + Crop](docs-cn/ports-01.md#node-3) · `size_mode`  
  `max_of_clip` · `per_frame`

</details>

<a name="catalog"></a>

[查看全部 7 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>跟踪并精修视频中的人脸</summary>

相关节点　[H3 Load Video + Face Select](docs-cn/ports-01.md#node-6) · [H3 Face Track + Crop](docs-cn/ports-01.md#node-3) · [H3 Face Mask (SAM)](docs-cn/ports-01.md#node-1) · [H3 Face Stitch Back](docs-cn/ports-01.md#node-2)

![跟踪并精修视频中的人脸](docs-cn/art/workflow.svg)

![H3 Load Video + Face Select 接线图](docs-cn/art/node-006.svg)

</details>

## ComfyUI 工作流

在画布上添加 [H3 Load Video + Face Select](docs-cn/ports-01.md#node-6)。

选择目标人脸后，跟踪并裁出连续帧中的面部区域，保留坐标变换信息。用 SAM 蒙版限制精修范围，再按原坐标把结果贴回视频。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-h3-facerefine-offline@1.1.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `H3 Face Track + Crop`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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

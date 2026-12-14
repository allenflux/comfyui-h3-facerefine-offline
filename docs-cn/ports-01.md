# ComfyUI-H3-FaceRefine · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [H3 Face Mask (SAM)](#node-1) | `H3FaceMaskSAM` | 6 / 0 | `MASK` · `STRING` |
| [H3 Face Stitch Back](#node-2) | `H3FaceStitch` | 9 / 2 | `IMAGE` |
| [H3 Face Track + Crop](#node-3) | `H3FaceTrackCrop` | 11 / 16 | `IMAGE` · `H3FACEXFORM` · `STRING` … |
| [H3 Face Transform Info](#node-4) | `H3FaceTransformInfo` | 2 / 0 | `STRING` |
| [H3 Inject Video Latent (img2img)](#node-5) | `H3InjectVideoLatent` | 3 / 0 | `LATENT` · `STRING` |
| [H3 Load Video + Face Select](#node-6) | `H3FaceSelect` | 6 / 12 | `IMAGE` · `AUDIO` · `H3FACEPICK` … |
| [H3 Per-Frame Denoise](#node-7) | `H3PerFrameDenoise` | 10 / 0 | `LATENT` · `STRING` · `MODEL` |

<a name="node-1"></a>

### H3 Face Mask (SAM)

工作流标识 `H3FaceMaskSAM`　·　菜单 `MiniMax H3/Face Refine`

```mermaid
flowchart LR
    N["H3 Face Mask (SAM)"]
    A["crops · IMAGE<br/>sam_model · SAM_MODEL<br/>transform · H3FACEXFORM<br/>threshold · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["masks · MASK<br/>report · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `crops` | `IMAGE` | 图像批次 |
| 必填 | `sam_model` | `SAM_MODEL` | — |
| 必填 | `transform` | `H3FACEXFORM` | — |
| 必填 | `threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `dilation` | `INT` | 0 ～ 128 |
| 必填 | `temporal_smooth` | `INT` | 1 ～ 31 |
| 输出 1 | `masks` | `MASK` | 遮罩 |
| 输出 2 | `report` | `STRING` | 文本 |

<a name="node-2"></a>

### H3 Face Stitch Back

工作流标识 `H3FaceStitch`　·　菜单 `MiniMax H3/Face Refine`

```mermaid
flowchart LR
    N["H3 Face Stitch Back"]
    A["base_images · IMAGE<br/>refined_crops · IMAGE<br/>transform · H3FACEXFORM<br/>paste_region · COMBO<br/>另有 5 项"] -->|必填| N
    B["feather_scales_with_crop · BOOLEAN<br/>masks · MASK"] -->|可选| N
    N -->|输出| Z["images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_images` | `IMAGE` | 图像批次 |
| 必填 | `refined_crops` | `IMAGE` | 图像批次 |
| 必填 | `transform` | `H3FACEXFORM` | — |
| 必填 | `paste_region` | `COMBO` | 下拉选项 |
| 必填 | `mask_dilation` | `INT` | 0 ～ 256 |
| 必填 | `feather` | `INT` | 0 ～ 256 |
| 必填 | `colour_match` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `blend` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `undetected_frames` | `COMBO` | 下拉选项 |
| 可选 | `feather_scales_with_crop` | `BOOLEAN` | 布尔值 |
| 可选 | `masks` | `MASK` | 遮罩 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### H3 Face Track + Crop

工作流标识 `H3FaceTrackCrop`　·　菜单 `MiniMax H3/Face Refine`

```mermaid
flowchart LR
    N["H3 Face Track + Crop"]
    A["images · IMAGE<br/>detector · COMBO<br/>confidence · FLOAT<br/>crop_factor · FLOAT<br/>另有 7 项"] -->|必填| N
    B["identity_reference · IMAGE<br/>identity_track · BOOLEAN<br/>identity_threshold · FLOAT<br/>select · COMBO<br/>另有 12 项"] -->|可选| N
    N -->|输出| Z["crops · IMAGE<br/>transform · H3FACEXFORM<br/>preview · IMAGE<br/>report · STRING<br/>另有 3 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `detector` | `COMBO` | 下拉选项 |
| 必填 | `confidence` | `FLOAT` | 0.05 ～ 0.95 |
| 必填 | `crop_factor` | `FLOAT` | 1.2 ～ 8.0 |
| 必填 | `canvas_width` | `INT` | 128 ～ 1344 |
| 必填 | `canvas_height` | `INT` | 128 ～ 1344 |
| 必填 | `canvas_mode` | `COMBO` | 下拉选项 |
| 必填 | `smooth_window` | `INT` | 1 ～ 201 |
| 必填 | `size_smooth_window` | `INT` | 1 ～ 201 |
| 必填 | `smooth_method` | `COMBO` | 下拉选项 |
| 必填 | `size_mode` | `COMBO` | 下拉选项 |
| 可选 | `identity_reference` | `IMAGE` | 图像批次 |
| 可选 | `identity_track` | `BOOLEAN` | 布尔值 |
| 可选 | `identity_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `select` | `COMBO` | 下拉选项 |
| 可选 | `fallback_detector` | `COMBO` | 下拉选项 |
| 可选 | `fallback_head_frac` | `FLOAT` | 0.0 ～ 1.5 |
| 可选 | `select_index` | `INT` | 0 ～ 63 |
| 可选 | `identity_model` | `COMBO` | 下拉选项 |
| 可选 | `cut_detection` | `COMBO` | 下拉选项 |
| 可选 | `cut_threshold` | `FLOAT` | 0.5 ～ 20.0 |
| 可选 | `identity_clip_vision` | `CLIP_VISION` | — |
| 可选 | `absent_shots` | `COMBO` | 下拉选项 |
| 可选 | `X` | `INT` | 0 ～ 16384 |
| 可选 | `Y` | `INT` | 0 ～ 16384 |
| 可选 | `frame_index` | `INT` | 0 ～ 999999 |
| 可选 | `face_pick` | `H3FACEPICK` | — |
| 输出 1 | `crops` | `IMAGE` | 图像批次 |
| 输出 2 | `transform` | `H3FACEXFORM` | — |
| 输出 3 | `preview` | `IMAGE` | 图像批次 |
| 输出 4 | `report` | `STRING` | 文本 |
| 输出 5 | `canvas_w` | `INT` | 整数 |
| 输出 6 | `canvas_h` | `INT` | 整数 |
| 输出 7 | `frame_count` | `INT` | 整数 |

<a name="node-4"></a>

### H3 Face Transform Info

工作流标识 `H3FaceTransformInfo`　·　菜单 `MiniMax H3/Face Refine`

```mermaid
flowchart LR
    N["H3 Face Transform Info"]
    A["transform · H3FACEXFORM<br/>max_rows · INT"] -->|必填| N
    N -->|输出| Z["info · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `transform` | `H3FACEXFORM` | — |
| 必填 | `max_rows` | `INT` | 1 ～ 400 |
| 输出 1 | `info` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-5"></a>

### H3 Inject Video Latent (img2img)

工作流标识 `H3InjectVideoLatent`　·　菜单 `MiniMax H3/Face Refine`

```mermaid
flowchart LR
    N["H3 Inject Video Latent (img2img)"]
    A["av_latent · LATENT<br/>images · IMAGE<br/>vae · VAE"] -->|必填| N
    N -->|输出| Z["av_latent · LATENT<br/>report · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `av_latent` | `LATENT` | 潜空间样本 |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 输出 1 | `av_latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `report` | `STRING` | 文本 |

<a name="node-6"></a>

### H3 Load Video + Face Select

工作流标识 `H3FaceSelect`　·　菜单 `MiniMax H3/Face Refine`

```mermaid
flowchart LR
    N["H3 Load Video + Face Select"]
    A["video · STRING<br/>detector · COMBO<br/>confidence · FLOAT<br/>select · COMBO<br/>另有 2 项"] -->|必填| N
    B["cut_detection · COMBO<br/>cut_threshold · FLOAT<br/>skip_first_frames · INT<br/>frame_load_cap · INT<br/>另有 8 项"] -->|可选| N
    N -->|输出| Z["images · IMAGE<br/>audio · AUDIO<br/>face_pick · H3FACEPICK<br/>preview · IMAGE<br/>另有 3 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `video` | `STRING` | 文本 |
| 必填 | `detector` | `COMBO` | 下拉选项 |
| 必填 | `confidence` | `FLOAT` | 0.05 ～ 0.95 |
| 必填 | `select` | `COMBO` | 下拉选项 |
| 必填 | `select_index` | `INT` | 0 ～ 63 |
| 必填 | `confirmed_pick` | `STRING` | 文本 |
| 可选 | `cut_detection` | `COMBO` | 下拉选项 |
| 可选 | `cut_threshold` | `FLOAT` | 0.5 ～ 20.0 |
| 可选 | `skip_first_frames` | `INT` | 0 ～ 100000 |
| 可选 | `frame_load_cap` | `INT` | 0 ～ 100000 |
| 可选 | `select_every_nth` | `INT` | 1 ～ 100 |
| 可选 | `identity_reference` | `IMAGE` | 图像批次 |
| 可选 | `identity_clip_vision` | `CLIP_VISION` | — |
| 可选 | `identity_model` | `COMBO` | 下拉选项 |
| 可选 | `identity_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `X` | `INT` | 0 ～ 16384 |
| 可选 | `Y` | `INT` | 0 ～ 16384 |
| 可选 | `frame_index` | `INT` | 0 ～ 999999 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |
| 输出 2 | `audio` | `AUDIO` | 音频 |
| 输出 3 | `face_pick` | `H3FACEPICK` | — |
| 输出 4 | `preview` | `IMAGE` | 图像批次 |
| 输出 5 | `report` | `STRING` | 文本 |
| 输出 6 | `frame_count` | `INT` | 整数 |
| 输出 7 | `fps` | `FLOAT` | 浮点数 |

<a name="node-7"></a>

### H3 Per-Frame Denoise

工作流标识 `H3PerFrameDenoise`　·　菜单 `MiniMax H3/Face Refine`

```mermaid
flowchart LR
    N["H3 Per-Frame Denoise"]
    A["model · MODEL<br/>av_latent · LATENT<br/>transform · H3FACEXFORM<br/>denoise_multiplier_small_face · FLOAT<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["av_latent · LATENT<br/>report · STRING<br/>model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `av_latent` | `LATENT` | 潜空间样本 |
| 必填 | `transform` | `H3FACEXFORM` | — |
| 必填 | `denoise_multiplier_small_face` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `denoise_multiplier_large_face` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `scale_mode` | `COMBO` | 下拉选项 |
| 必填 | `face_px_small` | `FLOAT` | 4.0 ～ 400.0 |
| 必填 | `face_px_large` | `FLOAT` | 8.0 ～ 800.0 |
| 必填 | `gamma` | `FLOAT` | 0.2 ～ 4.0 |
| 必填 | `smooth_frames` | `INT` | 1 ～ 61 |
| 输出 1 | `av_latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `report` | `STRING` | 文本 |
| 输出 3 | `model` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)

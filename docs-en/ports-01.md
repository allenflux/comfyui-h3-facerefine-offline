# H3 FaceRefine · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `H3FaceMaskSAM` · Menu `MiniMax H3/Face Refine`

![H3 Face Mask (SAM) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `crops` | `IMAGE` | Image batch |
| Required | `sam_model` | `SAM_MODEL` | — |
| Required | `transform` | `H3FACEXFORM` | — |
| Required | `threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `dilation` | `INT` | 0 to 128 |
| Required | `temporal_smooth` | `INT` | 1 to 31 |
| Output 1 | `masks` | `MASK` | Mask |
| Output 2 | `report` | `STRING` | Text |

<a name="node-2"></a>

### H3 Face Stitch Back

Workflow ID `H3FaceStitch` · Menu `MiniMax H3/Face Refine`

![H3 Face Stitch Back · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_images` | `IMAGE` | Image batch |
| Required | `refined_crops` | `IMAGE` | Image batch |
| Required | `transform` | `H3FACEXFORM` | — |
| Required | `paste_region` | `COMBO` | Dropdown |
| Required | `mask_dilation` | `INT` | 0 to 256 |
| Required | `feather` | `INT` | 0 to 256 |
| Required | `colour_match` | `FLOAT` | 0.0 to 1.0 |
| Required | `blend` | `FLOAT` | 0.0 to 1.0 |
| Required | `undetected_frames` | `COMBO` | Dropdown |
| Optional | `feather_scales_with_crop` | `BOOLEAN` | Boolean |
| Optional | `masks` | `MASK` | Mask |
| Output 1 | `images` | `IMAGE` | Image batch |

<a name="node-3"></a>

### H3 Face Track + Crop

Workflow ID `H3FaceTrackCrop` · Menu `MiniMax H3/Face Refine`

![H3 Face Track + Crop · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `detector` | `COMBO` | Dropdown |
| Required | `confidence` | `FLOAT` | 0.05 to 0.95 |
| Required | `crop_factor` | `FLOAT` | 1.2 to 8.0 |
| Required | `canvas_width` | `INT` | 128 to 1344 |
| Required | `canvas_height` | `INT` | 128 to 1344 |
| Required | `canvas_mode` | `COMBO` | Dropdown |
| Required | `smooth_window` | `INT` | 1 to 201 |
| Required | `size_smooth_window` | `INT` | 1 to 201 |
| Required | `smooth_method` | `COMBO` | Dropdown |
| Required | `size_mode` | `COMBO` | Dropdown |
| Optional | `identity_reference` | `IMAGE` | Image batch |
| Optional | `identity_track` | `BOOLEAN` | Boolean |
| Optional | `identity_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `select` | `COMBO` | Dropdown |
| Optional | `fallback_detector` | `COMBO` | Dropdown |
| Optional | `fallback_head_frac` | `FLOAT` | 0.0 to 1.5 |
| Optional | `select_index` | `INT` | 0 to 63 |
| Optional | `identity_model` | `COMBO` | Dropdown |
| Optional | `cut_detection` | `COMBO` | Dropdown |
| Optional | `cut_threshold` | `FLOAT` | 0.5 to 20.0 |
| Optional | `identity_clip_vision` | `CLIP_VISION` | — |
| Optional | `absent_shots` | `COMBO` | Dropdown |
| Optional | `X` | `INT` | 0 to 16384 |
| Optional | `Y` | `INT` | 0 to 16384 |
| Optional | `frame_index` | `INT` | 0 to 999999 |
| Optional | `face_pick` | `H3FACEPICK` | — |
| Output 1 | `crops` | `IMAGE` | Image batch |
| Output 2 | `transform` | `H3FACEXFORM` | — |
| Output 3 | `preview` | `IMAGE` | Image batch |
| Output 4 | `report` | `STRING` | Text |
| Output 5 | `canvas_w` | `INT` | Integer |
| Output 6 | `canvas_h` | `INT` | Integer |
| Output 7 | `frame_count` | `INT` | Integer |

<a name="node-4"></a>

### H3 Face Transform Info

Workflow ID `H3FaceTransformInfo` · Menu `MiniMax H3/Face Refine`

![H3 Face Transform Info · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `transform` | `H3FACEXFORM` | — |
| Required | `max_rows` | `INT` | 1 to 400 |
| Output 1 | `info` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-5"></a>

### H3 Inject Video Latent (img2img)

Workflow ID `H3InjectVideoLatent` · Menu `MiniMax H3/Face Refine`

![H3 Inject Video Latent (img2img) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `av_latent` | `LATENT` | Latent samples |
| Required | `images` | `IMAGE` | Image batch |
| Required | `vae` | `VAE` | VAE |
| Output 1 | `av_latent` | `LATENT` | Latent samples |
| Output 2 | `report` | `STRING` | Text |

<a name="node-6"></a>

### H3 Load Video + Face Select

Workflow ID `H3FaceSelect` · Menu `MiniMax H3/Face Refine`

![H3 Load Video + Face Select · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `video` | `STRING` | Text |
| Required | `detector` | `COMBO` | Dropdown |
| Required | `confidence` | `FLOAT` | 0.05 to 0.95 |
| Required | `select` | `COMBO` | Dropdown |
| Required | `select_index` | `INT` | 0 to 63 |
| Required | `confirmed_pick` | `STRING` | Text |
| Optional | `cut_detection` | `COMBO` | Dropdown |
| Optional | `cut_threshold` | `FLOAT` | 0.5 to 20.0 |
| Optional | `skip_first_frames` | `INT` | 0 to 100000 |
| Optional | `frame_load_cap` | `INT` | 0 to 100000 |
| Optional | `select_every_nth` | `INT` | 1 to 100 |
| Optional | `identity_reference` | `IMAGE` | Image batch |
| Optional | `identity_clip_vision` | `CLIP_VISION` | — |
| Optional | `identity_model` | `COMBO` | Dropdown |
| Optional | `identity_threshold` | `FLOAT` | 0.0 to 1.0 |
| Optional | `X` | `INT` | 0 to 16384 |
| Optional | `Y` | `INT` | 0 to 16384 |
| Optional | `frame_index` | `INT` | 0 to 999999 |
| Output 1 | `images` | `IMAGE` | Image batch |
| Output 2 | `audio` | `AUDIO` | Audio |
| Output 3 | `face_pick` | `H3FACEPICK` | — |
| Output 4 | `preview` | `IMAGE` | Image batch |
| Output 5 | `report` | `STRING` | Text |
| Output 6 | `frame_count` | `INT` | Integer |
| Output 7 | `fps` | `FLOAT` | Float |

<a name="node-7"></a>

### H3 Per-Frame Denoise

Workflow ID `H3PerFrameDenoise` · Menu `MiniMax H3/Face Refine`

![H3 Per-Frame Denoise · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `av_latent` | `LATENT` | Latent samples |
| Required | `transform` | `H3FACEXFORM` | — |
| Required | `denoise_multiplier_small_face` | `FLOAT` | 0.0 to 1.0 |
| Required | `denoise_multiplier_large_face` | `FLOAT` | 0.0 to 1.0 |
| Required | `scale_mode` | `COMBO` | Dropdown |
| Required | `face_px_small` | `FLOAT` | 4.0 to 400.0 |
| Required | `face_px_large` | `FLOAT` | 8.0 to 800.0 |
| Required | `gamma` | `FLOAT` | 0.2 to 4.0 |
| Required | `smooth_frames` | `INT` | 1 to 61 |
| Output 1 | `av_latent` | `LATENT` | Latent samples |
| Output 2 | `report` | `STRING` | Text |
| Output 3 | `model` | `MODEL` | Diffusion model |

[Node index](nodes.md)

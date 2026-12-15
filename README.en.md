# H3 FaceRefine

[简体中文](README.md) · English

## About

Track and crop faces across video frames, refine masked regions and restore each crop to its original position.

**Features**

- Track a face by reference or index
- Smooth crop position and size independently
- Refine SAM masks and restore crops to their original positions

<details>
<summary>Supported options for common parameters</summary>

- [H3 Face Track + Crop](docs-en/ports-01.md#node-3) · `canvas_mode`  
  `manual` · `auto_no_downscale` · `auto_capped_768`
- [H3 Face Track + Crop](docs-en/ports-01.md#node-3) · `smooth_method`  
  `gaussian` · `savgol` · `moving_average`
- [H3 Face Track + Crop](docs-en/ports-01.md#node-3) · `size_mode`  
  `max_of_clip` · `per_frame`

</details>

<a name="catalog"></a>

[Browse all 7 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Track and refine faces in video</summary>

Nodes · [H3 Load Video + Face Select](docs-en/ports-01.md#node-6) · [H3 Face Track + Crop](docs-en/ports-01.md#node-3) · [H3 Face Mask (SAM)](docs-en/ports-01.md#node-1) · [H3 Face Stitch Back](docs-en/ports-01.md#node-2)

![Track and refine faces in video (Chinese diagram)](docs-cn/art/workflow.svg)

![H3 Load Video + Face Select wiring diagram](docs-cn/art/node-006.svg)

</details>

## ComfyUI workflow

Start with [H3 Load Video + Face Select](docs-en/ports-01.md#node-6).

1. Select the target face.
2. Track and crop the face.
3. Refine the masked region.
4. Restore each crop to its original position.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-h3-facerefine-offline@1.1.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `H3 Face Track + Crop`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)

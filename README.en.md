# ProPainter

[简体中文](README.md) · English

## About

Inpaint masked regions across video frames or extend the frame beyond its original edges with ProPainter.

**Features**

- Inpaint masked areas or extend the video frame
- Adjust image and optical flow mask dilation independently
- Tune reference stride, neighboring frames, and segment length

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Remove an obstruction from a video</summary>

Nodes · [ProPainter Inpainting](#node-1)

![Remove an obstruction from a video (Chinese diagram)](docs-cn/art/workflow.svg)

![ProPainter Inpainting wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [ProPainter Inpainting](#node-1).

1. Load the video frames.
2. Mask the object to remove.
3. Run video inpainting.
4. Review playback for temporal consistency.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-propainter-nodes-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `ProPainter Inpainting`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>ProPainter Inpainting</summary>

Workflow ID `ProPainterInpaint` · Menu `ProPainter`

![ProPainter Inpainting · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `width` | `INT` | 0 to 2560 |
| Required | `height` | `INT` | 0 to 2560 |
| Required | `mask_dilates` | `INT` | 0 to 100 |
| Required | `flow_mask_dilates` | `INT` | 0 to 100 |
| Required | `ref_stride` | `INT` | 1 to 100 |
| Required | `neighbor_length` | `INT` | 2 to 300 |
| Required | `subvideo_length` | `INT` | 1 to 300 |
| Required | `raft_iter` | `INT` | 1 to 100 |
| Required | `fp16` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `FLOW_MASK` | `MASK` | Mask |
| Output 3 | `MASK_DILATE` | `MASK` | Mask |

</details>

<a name="node-2"></a>

<details>
<summary>ProPainter Outpainting</summary>

Workflow ID `ProPainterOutpaint` · Menu `ProPainter`

![ProPainter Outpainting · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `width` | `INT` | 0 to 2560 |
| Required | `height` | `INT` | 0 to 2560 |
| Required | `width_scale` | `FLOAT` | 0.0 to 10.0 |
| Required | `height_scale` | `FLOAT` | 0.0 to 10.0 |
| Required | `mask_dilates` | `INT` | 0 to 100 |
| Required | `flow_mask_dilates` | `INT` | 0 to 100 |
| Required | `ref_stride` | `INT` | 1 to 100 |
| Required | `neighbor_length` | `INT` | 2 to 300 |
| Required | `subvideo_length` | `INT` | 1 to 300 |
| Required | `raft_iter` | `INT` | 1 to 100 |
| Required | `fp16` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `OUTPAINT_MASK` | `MASK` | Mask |
| Output 3 | `output_width` | `INT` | Integer |
| Output 4 | `output_height` | `INT` | Integer |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE.txt) · [Original documentation](README.md#original)

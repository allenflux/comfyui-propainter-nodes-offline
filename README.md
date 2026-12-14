<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="ProPainter · 逐帧移除遮挡物并补全视频画面"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

使用 ProPainter 修复视频遮罩内的内容，或向原画面边界之外扩展。适合逐帧移除遮挡物，也适合改变视频构图时补全边缘。

## 使用示例

![输入待修复视频帧 → 遮住需要移除的物体 → 运行视频内容修复 → 回放检查帧间连续性](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.3**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-propainter-nodes-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **ProPainter Inpainting**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ProPainter Inpainting](#node-1) | `ProPainterInpaint` | 11 / 0 | `IMAGE` · `MASK` |
| [ProPainter Outpainting](#node-2) | `ProPainterOutpaint` | 12 / 0 | `IMAGE` · `MASK` · `INT` |

<a name="node-1"></a>

### ProPainter Inpainting

工作流标识 `ProPainterInpaint`　·　菜单 `ProPainter`

![ProPainter Inpainting · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `width` | `INT` | 0 ～ 2560 |
| 必填 | `height` | `INT` | 0 ～ 2560 |
| 必填 | `mask_dilates` | `INT` | 0 ～ 100 |
| 必填 | `flow_mask_dilates` | `INT` | 0 ～ 100 |
| 必填 | `ref_stride` | `INT` | 1 ～ 100 |
| 必填 | `neighbor_length` | `INT` | 2 ～ 300 |
| 必填 | `subvideo_length` | `INT` | 1 ～ 300 |
| 必填 | `raft_iter` | `INT` | 1 ～ 100 |
| 必填 | `fp16` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `FLOW_MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_DILATE` | `MASK` | 遮罩 |

<a name="node-2"></a>

### ProPainter Outpainting

工作流标识 `ProPainterOutpaint`　·　菜单 `ProPainter`

![ProPainter Outpainting · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `width` | `INT` | 0 ～ 2560 |
| 必填 | `height` | `INT` | 0 ～ 2560 |
| 必填 | `width_scale` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `height_scale` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `mask_dilates` | `INT` | 0 ～ 100 |
| 必填 | `flow_mask_dilates` | `INT` | 0 ～ 100 |
| 必填 | `ref_stride` | `INT` | 1 ～ 100 |
| 必填 | `neighbor_length` | `INT` | 2 ～ 300 |
| 必填 | `subvideo_length` | `INT` | 1 ～ 300 |
| 必填 | `raft_iter` | `INT` | 1 ～ 100 |
| 必填 | `fp16` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `OUTPAINT_MASK` | `MASK` | 遮罩 |
| 输出 3 | `output_width` | `INT` | 整数 |
| 输出 4 | `output_height` | `INT` | 整数 |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE.txt)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-propainter-nodes-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_ProPainter_Nodes](https://github.com/daniabib/ComfyUI_ProPainter_Nodes.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `7` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>

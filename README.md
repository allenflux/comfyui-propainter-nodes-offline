# ProPainter

简体中文 · [English](README.en.md)

## 简介

使用 ProPainter 修复视频遮罩内的内容，或向原画面边界之外扩展。

**主要功能**

- 支持遮罩内修复和画面边界外扩图
- 分别调节画面遮罩和光流遮罩的扩张范围
- 可设置参考帧间隔、相邻帧范围和分段长度

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>移除视频中的遮挡物</summary>

相关节点　[ProPainter Inpainting](#node-1)

![移除视频中的遮挡物](docs-cn/art/workflow.svg)

![ProPainter Inpainting 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [ProPainter Inpainting](#node-1)。

逐帧标出需要移除的物体，让模型补全遮挡区域。处理完成后连续回放，检查纹理是否闪烁，也可以用扩图节点补齐画面边缘。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-propainter-nodes-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `ProPainter Inpainting`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>ProPainter Inpainting</summary>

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

</details>

<a name="node-2"></a>

<details>
<summary>ProPainter Outpainting</summary>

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

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE.txt)

<a name="original"></a>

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

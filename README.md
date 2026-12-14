# ComfyUI ProPainter Nodes

使用 ProPainter 修复视频遮罩内的内容，或向原画面边界之外扩展。适合逐帧移除遮挡物，也适合改变视频构图时补全边缘。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE.txt)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["输入待修复视频帧"] --> B["遮住需要移除的物体"] --> C["运行视频内容修复"] --> D["回放检查帧间连续性"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.3**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-propainter-nodes-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **ProPainter Inpainting**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ProPainter Inpainting](#node-1) | `ProPainterInpaint` | 11 / 0 | `IMAGE` · `MASK` |
| [ProPainter Outpainting](#node-2) | `ProPainterOutpaint` | 12 / 0 | `IMAGE` · `MASK` · `INT` |

<a name="node-1"></a>

### ProPainter Inpainting

工作流标识 `ProPainterInpaint`　·　菜单 `ProPainter`

```mermaid
flowchart LR
    N["ProPainter Inpainting"]
    A["image · IMAGE<br/>mask · MASK<br/>width · INT<br/>height · INT<br/>另有 7 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>FLOW_MASK · MASK<br/>MASK_DILATE · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["ProPainter Outpainting"]
    A["image · IMAGE<br/>width · INT<br/>height · INT<br/>width_scale · FLOAT<br/>另有 8 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>OUTPAINT_MASK · MASK<br/>output_width · INT<br/>output_height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

# 采集 + 可视化数据流：完整复现指南

> 代码变更摘要见：[采集 + 可视化数据流实现说明](./2026-04-orbbec-rerun-dataflow-explain.md)  
> 原始方案见：[采集 + 可视化数据流构建方案](../plan/2026-04-orbbec-rerun-dataflow-plan.md)

本文记录从零开始搭建 Orbbec DaBai DC1 + dora-rs + rerun 可视化数据流的完整过程，包含所有踩过的坑，供复现和学习使用。

---

## 环境前提

| 项目 | 版本 |
|------|------|
| 设备 | Orbbec DaBai DC1（USB2.0，OpenNI 协议） |
| pyorbbecsdk | 1.3.1（本地 `.whl`） |
| dora-cli | 0.5.0（`cargo install dora-cli`） |
| rerun-sdk（Python） | 0.23.1 |
| Python | 3.11 |
| uv | 任意 |

---

## 一、依赖安装

### 1. 限制 Python 版本（避免 uv 解析失败）

`pyorbbecsdk` 只有 `cp311` wheel，`pyproject.toml` 中必须限制：

```toml
requires-python = ">=3.11,<3.12"
```

否则 uv 在解析 Python 3.12+ 组合时报 unsatisfiable。

### 2. 安装主项目依赖

```bash
uv add pyarrow dora-rs rerun-sdk
# 若遇到 sklearn 构建失败，加环境变量：
SKLEARN_ALLOW_DEPRECATED_SKLEARN_PACKAGE_INSTALL=True uv add ...
```

> `sklearn` 是某个间接依赖带入的废弃包，设置环境变量绕过即可，不影响功能。

### 3. 安装 rerun 可视化节点依赖

```bash
uv add dora-rerun          # 安装 rerun Python SDK 等依赖
uv pip install -e ./dora-pyorbbecksdk  # 注意：目录名是 dora-pyorbbecksdk（含 k）
```

> **为什么不直接用 `dora-rerun` 作为节点？**
>
> `dora-rerun==0.3.12` 是 Rust 编译的 maturin 扩展，编译时依赖的 `dora-node-api` 使用消息格式 v0.8.0，而本机 `dora-cli 0.5.0` 只支持格式 v0.5.0，两者不兼容，运行时报：
> ```
> version mismatch: message format v0.5.0 is not compatible with expected message format v0.8.0
> ```
> crates.io 上最新也只有 0.5.0，无法升级。因此改用 `rerun-sdk` Python 包自己写可视化节点，彻底绕开这个问题。

---

## 二、核心文件说明

### `orbbec-rerun-py/dataflow.yml`

```yaml
nodes:
  - id: orbbec
    build: pip install -e ./dora-pyorbbecksdk
    path: dora-pyorbbecksdk/dora_pyorbbecksdk/main.py
    inputs:
      tick: dora/timer/millis/33   # 约 30fps 驱动采集循环
    outputs:
      - image
      - depth
      - image_depth

  - id: rerun
    path: rerun_node.py
    inputs:
      image: orbbec/image
      depth: orbbec/depth
      image_depth: orbbec/image_depth
    env:
      OPERATING_MODE: SPAWN
      RERUN_MEMORY_LIMIT: 25%
```

**关键踩坑：`path` 的写法**

- `path: dora-pyorbbecksdk`（不加斜线）→ 被 dora 解析为当前目录下同名**目录**，执行目录报 Permission denied
- `path: dora-rerun`（pip 安装的命令名）→ dora 找不到或版本不兼容
- **正确做法**：`.py` 结尾的路径，dora 会用 venv Python 直接执行

### `orbbec-rerun-py/dora-pyorbbecksdk/dora_pyorbbecksdk/main.py`（修改部分）

**获取相机内参**（在 `pipeline.start()` 之后）：

```python
cam_param = pipeline.get_camera_param()
di = cam_param.depth_intrinsic
depth_fx, depth_fy = float(di.fx), float(di.fy)
depth_cx, depth_cy = float(di.cx), float(di.cy)
```

DaBai DC1 实测内参：`fx=fy=478.42`，`cx=324.14`，`cy=196.82`，深度分辨率 **640×400**（不是 640×480）。

> `get_camera_param()` 在 DC1（OpenNI 协议）上可用，但必须在 `pipeline.start()` 之后调用，否则失败。

**depth 输出补全 metadata**：

```python
node.send_output("depth", storage, {
    "primitive": "depth",
    "width": width,          # 从 depth_frame.get_width() 读取
    "height": height,        # 从 depth_frame.get_height() 读取
    "focal": [depth_fx, depth_fy],
    "principal_point": [depth_cx, depth_cy],
    "camera_position": [0.0, 0.0, 0.0],
    "camera_orientation": [0.0, 0.0, 0.0, 1.0],
})
```

### `orbbec-rerun-py/rerun_node.py`（自写可视化节点）

```python
import numpy as np
import rerun as rr
from dora import Node

DEPTH_FX, DEPTH_FY = 478.42, 478.42
DEPTH_CX, DEPTH_CY = 324.14, 196.82

rr.init("orbbec-viewer", spawn=True)

# Pinhole 相机内参，静态日志（只需写入一次）
rr.log("camera/depth", rr.Pinhole(
    focal_length=(DEPTH_FX, DEPTH_FY),
    principal_point=(DEPTH_CX, DEPTH_CY),
    width=640, height=400,
), static=True)

node = Node()
for event in node:
    if event["type"] != "INPUT":
        continue
    event_id = event["id"]
    data = event["value"]

    if event_id == "image":
        img_bytes = np.asarray(data, dtype=np.uint8).tobytes()
        rr.log("camera/color", rr.EncodedImage(contents=img_bytes, media_type="image/jpeg"))

    elif event_id == "depth":
        meta = event.get("metadata", {})
        w = int(meta.get("width", 640))
        h = int(meta.get("height", 400))
        depth = np.asarray(data, dtype=np.float32).reshape(h, w)
        rr.log("camera/depth/image", rr.DepthImage(depth, meter=1.0))

    elif event_id == "image_depth":
        img_bytes = np.asarray(data, dtype=np.uint8).tobytes()
        rr.log("camera/depth_colored", rr.EncodedImage(
            contents=img_bytes, media_type="image/jpeg"))
```

**关键踩坑：`rr.EncodedImage` 必须传 `media_type`**

rerun-sdk 0.23.1 中，`contents` 参数不能自动推断格式，不传 `media_type` 会：
- 抛出 `ValueError: Must provide 'media_type' when 'contents' is provided`
- rerun 内部捕获该异常并以 WARN 形式输出，`rr.log` 静默失败，图像不显示

---

## 三、启动步骤

```bash
# 1. 启动 dora coordinator（每次开机后执行一次）
dora up

# 2. 进入数据流目录
cd orbbec-rerun-py

# 3. 启动数据流（rerun viewer 会自动弹出）
dora start dataflow.yml
```

停止：

```bash
dora destroy
```

---

## 四、常见报错速查

| 报错 | 原因 | 解决 |
|------|------|------|
| `failed to connect to dora coordinator` | coordinator 未启动 | `dora up` |
| `Permission denied (os error 13)` | `path` 指向了同名目录而非脚本 | 改为 `path: xxx/main.py` |
| `message format v0.5.0 is not compatible with expected v0.8.0` | `dora-rerun` Rust 节点与 dora-cli 版本不兼容 | 改用 Python `rerun_node.py` |
| `ModuleNotFoundError: No module named 'dora_rerun'` | `build` 字段未执行，包未安装 | 手动 `uv add dora-rerun` |
| `uv pip install -e ./dora-pyorbbecsdk` 报找不到 | 目录名拼错（少了 k） | `dora-pyorbbecksdk` |
| `EncodedImage: ValueError(Must provide 'media_type')` | rerun 0.23.1 需要显式传格式 | 加 `media_type="image/jpeg"` |
| `requires-python` 解析失败 | pyorbbecsdk 只有 cp311 wheel | 限制 `requires-python = ">=3.11,<3.12"` |

---

## 五、rerun viewer 中的 entity 路径

| entity | 内容 |
|--------|------|
| `camera/color` | 彩色图（JPEG，≈30fps） |
| `camera/depth` | Pinhole 相机模型（静态） |
| `camera/depth/image` | 深度图（float32，米，≈30fps） |
| `camera/depth_colored` | 深度伪彩色图（JPEG，供直观对比） |

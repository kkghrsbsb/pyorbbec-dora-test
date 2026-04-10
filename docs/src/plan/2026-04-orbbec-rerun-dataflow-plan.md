# 采集 + 可视化数据流构建方案

## 功能目标

将 `dora-pyorbbecksdk`（Python 采集节点）与 `dora-rerun`（Rust 可视化节点）通过 dora-rs 数据流连接，实现 Orbbec 深度相机的彩色图像和深度数据的实时采集与可视化。

## 当前状态

- 设备：**Orbbec DaBai DC1**（PID: 0x0657，SN: CC1365303HL），USB2.0，走 OpenNI 协议，固件 RD1001，SDK v1.10.16
- 传感器：COLOR_SENSOR、DEPTH_SENSOR、IR_SENSOR
- `orbbec-rerun-py/dataflow.yml` 为空
- `dora-pyorbbecksdk/main.py` 已实现采集逻辑，输出三路数据，但 `depth` 输出的 metadata 缺少 rerun 需要的相机参数
- `dora-rerun/src/lib.rs` 已实现完整可视化逻辑，支持 `image`、`depth` 等 primitive

## 数据流设计

```
dora-pyorbbecksdk  ──image (jpeg)──────────────▶  dora-rerun
                   ──depth (float32 + metadata)──▶
```

> `image_depth`（深度伪彩色 JPEG）可选接入，用于对比验证。

### 节点输出（dora-pyorbbecksdk）

| 输出 ID      | 类型        | metadata                                     |
|-------------|-------------|----------------------------------------------|
| `image`     | `pa.array` (uint8, JPEG) | `encoding: "jpeg"`              |
| `depth`     | `pa.array` (float32, raveled) | `width`, `height`, `camera_position`, `camera_orientation`, `focal`, `principal_point` |
| `image_depth` | `pa.array` (uint8, JPEG) | `encoding: "jpeg"`（可选）     |

### 节点输入（dora-rerun）

| 输入 ID       | primitive | 说明                                      |
|--------------|-----------|-------------------------------------------|
| `image`      | `image`   | 支持 jpeg，直接 log                         |
| `depth`      | `depth`   | 有相机 metadata 时启用 Pinhole + DepthImage  |
| `image_depth`| `image`   | 可选，JPEG 伪彩色深度图                      |

## 需要修改的文件

### 1. `dataflow.yml`（新增）

```yaml
nodes:
  - id: orbbec
    operator:
      python: dora-pyorbbecksdk/dora_pyorbbecksdk/main.py
    outputs:
      - image
      - depth
      - image_depth

  - id: rerun
    custom:
      build: cargo build -p dora-rerun
      run: ./target/debug/dora-rerun
    env:
      OPERATING_MODE: SPAWN
    inputs:
      image: orbbec/image
      depth: orbbec/depth
```

### 2. `dora-pyorbbecksdk/main.py` — depth metadata 补全

`dora-rerun` 的 depth 3D 重建路径需要以下 metadata（否则只打 warning 并跳过三维显示）：

| metadata key          | 类型            | 来源                                      |
|----------------------|-----------------|-------------------------------------------|
| `width` / `height`   | int             | 已知（640×480），直接写入                   |
| `focal`              | `[fx, fy]`      | `pipeline.get_camera_param().depth_intrinsic` |
| `principal_point`    | `[cx, cy]`      | 同上                                      |
| `camera_position`    | `[x, y, z]`     | 初始可设为 `[0, 0, 0]`                    |
| `camera_orientation` | `[x, y, z, w]`  | 初始可设为单位四元数 `[0, 0, 0, 1]`         |

修改位置：`main()` 函数内 `pipeline.start(config)` 之后，获取相机内参；`node.send_output("depth", ...)` 时补充 metadata。

### 3. `dora-pyorbbecksdk/pyproject.toml`（可能需要）

确认 `dora-rs` 已作为依赖。

## 实施步骤

1. **补全 `dataflow.yml`**：按上方 YAML 填写，先验证图结构能否被 `dora check` 通过
2. **获取相机内参**：在 `main.py` 中调用 `pipeline.get_camera_param()`，提取 `depth_intrinsic`（`fx`, `fy`, `cx`, `cy`）
3. **修改 depth send_output**：在 metadata 中加入 `width`、`height`、`focal`、`principal_point`、`camera_position`、`camera_orientation`
4. **构建 dora-rerun**：在 `orbbec-rerun-py/` 下运行 `cargo build -p dora-rerun`
5. **启动数据流**：`dora start dataflow.yml`，观察 rerun 窗口是否正常显示彩色图和深度图

## 潜在风险与边界情况

| 风险 | 说明 |
|------|------|
| **DaBai DC1 是 OpenNI 协议设备** | 新款 Femto/Gemini 系列才完整支持 `get_camera_param()`，DC1 可能返回默认值或抛出异常，需先用 `python -c "..."` 手动验证可用性；若不可用，改为硬编码典型值（fx≈fy≈570，cx=320，cy=240）作为初始近似 |
| `pipeline.get_camera_param()` API 名称 | 需核对当前 pyorbbecsdk 版本的实际接口名，可能为 `get_camera_param` 或 `get_depth_camera_param` |
| `dora-rerun` 构建依赖 Cargo workspace | 需确认 `orbbec-rerun-py/` 下存在 `Cargo.toml` workspace 或用绝对路径指定 |
| 深度数据单位 | `main.py` 目前输出 float32（单位：米），与 rerun `.with_meter(1.0)` 匹配，无需换算 |
| rerun SPAWN 模式 | 会自动弹出 rerun viewer，若在无显示环境需改为 `CONNECT` 或 `SAVE` |
| `depth` 发送的是 raveled 一维数组 | rerun 侧通过 metadata 的 `width`/`height` 重建二维，必须确保两端一致 |

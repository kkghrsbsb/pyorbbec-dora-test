# 采集 + 可视化数据流实现说明

> 对应方案：[采集 + 可视化数据流构建方案](../plan/2026-04-orbbec-rerun-dataflow-plan.md)

## 改动了什么

### `orbbec-rerun-py/dataflow.yml`（新建）

连接两个节点的 dora-rs 数据流定义：

- `orbbec` 节点：由 `dora/timer/millis/33` 驱动（≈30fps），输出 `image`、`depth`、`image_depth`
- `rerun` 节点：订阅三路输入，`OPERATING_MODE: SPAWN` 自动弹出 viewer

### `orbbec-rerun-py/dora-pyorbbecksdk/dora_pyorbbecksdk/main.py`

**1. 启动后获取相机内参（171–174 行）**

```python
cam_param = pipeline.get_camera_param()
di = cam_param.depth_intrinsic
depth_fx, depth_fy = float(di.fx), float(di.fy)
depth_cx, depth_cy = float(di.cx), float(di.cy)
```

实测 DaBai DC1 返回值：`fx=fy=478.42`，`cx=324.14`，`cy=196.82`。

**2. `send_output("depth", ...)` 补入完整 metadata（213–221 行）**

新增字段：`primitive`、`width`、`height`、`focal`、`principal_point`、`camera_position`、`camera_orientation`。

`camera_position` 和 `camera_orientation` 当前设为原点 + 单位四元数（无外参），后续可按实际安装位姿更新。

**3. `image` 和 `image_depth` 补入 `primitive: "image"`（193、230 行）**

dora-rerun v0.24.0 引入了显式 primitive 机制，虽然旧的基于 topic 名推断仍向后兼容，但显式声明更稳健。

## 为什么这样改

- `dora-rerun` 的 depth 3D 重建路径（Pinhole + DepthImage）在无 `camera_position`/`camera_orientation`/`focal` metadata 时直接跳过，只打 warning，不显示三维深度
- `width`/`height` 从 `depth_frame.get_width()/get_height()` 实时读取，而非硬编码，因为 DC1 深度默认分辨率是 640×400，而非 640×480

## 影响范围

| 文件 | 变更类型 |
|------|---------|
| `orbbec-rerun-py/dataflow.yml` | 新建 |
| `orbbec-rerun-py/dora-pyorbbecksdk/dora_pyorbbecksdk/main.py` | 修改（5 处） |

根目录下的 `dora-pyorbbecksdk/dora_pyorbbecksdk/main.py` **未改动**，两份文件独立。

## 与原方案的差异

方案中预留了 `get_camera_param()` 可能不可用的回退路径（硬编码近似值）。实测 DC1 可正常返回内参，**未启用回退**。其余实施内容与方案一致。

## 潜在风险与注意事项

- **`get_camera_param()` 在 `pipeline.start()` 之前调用会失败**——当前代码在 `start()` 之后调用，顺序正确
- **depth metadata 中 `width`/`height` 必须与实际帧尺寸一致**——当前从帧对象读取，不会出现不一致
- **`dora-rerun` 从 PyPI 安装**——若需使用本地修改版本，将 `dataflow.yml` 中的 `build` 改为 `maturin develop` 并修改 `path`
- **`camera_position`/`camera_orientation` 为默认值**——rerun 会将深度帧投影到相机坐标系原点，若需多传感器对齐需补充真实外参

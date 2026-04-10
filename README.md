# pyorbbec-dora-test

Orbbec DaBai DC1 深度相机接入 dora-rs 数据流，并通过 rerun 实时可视化的个人测试仓库。

## 环境

| 项目 | 版本 |
|------|------|
| sys | Ubuntu 22.04 |
| device | Orbbec DaBai DC1（USB2.0） |
| Python | 3.11 |
| pyorbbecsdk | 1.3.1（`dist/` 本地 wheel） |
| dora-cli | 0.5.0 |
| rerun-sdk | 0.23.1 |

## 安装

```bash
uv sync
uv pip install -e ./orbbec-rerun-py/dora-pyorbbecksdk
```

## 运行

```bash
# 启动 dora coordinator（每次开机执行一次）
dora up

# 进入数据流目录并启动
cd orbbec-rerun-py
dora start dataflow.yml
```

rerun viewer 会自动弹出，显示彩色图、深度图、深度伪彩色图三路数据流。


## 注意事项

- `pyorbbecsdk` 个人构建的 wheel 见 Releases (python版本使用3.11可自行打包 参考文档：https://github.com/orbbec/pyorbbecsdk/blob/main/docs/README_CN.md)
- 下载这个 `.whl` 放置进 `dist/pyorbbecsdk-1.3.1-cp311-cp311-linux_x86_64.whl`

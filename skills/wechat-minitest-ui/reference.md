# 参考：微信 MiniTest 与 CLI 要点

**Minium Python 官方文档**：[https://minitest.weixin.qq.com/#/minium/Python/readme](https://minitest.weixin.qq.com/#/minium/Python/readme)

## CLI 常用命令速查

| 命令 | 说明 |
|------|------|
| `cli open --project <path>` | 打开项目（不开启自动化） |
| `cli auto --project <path> --auto-port 9420` | 打开项目并开启自动化，Minium 连接 9420 |
| `cli auto-replay --project <path>` | 打开自动化测试窗口，可回放录制用例 |
| `cli auto-replay --project <path> --replay-all` | 打开并回放全部用例 |
| `cli close --project <path>` | 关闭指定项目窗口 |
| `cli quit` | 关闭开发者工具 |

- 使用前需在 **设置 → 安全设置** 中开启服务端口。
- `--project` 必须是包含 `project.config.json` 的目录**绝对路径**。

## Minium Python 速查

- **安装**：`pip install minium` 或安装官网 zip；**运行**：`minitest -m <模块> -c config.json -g`。
- **入口**：测试类继承 `minium.MiniTest`，使用 `self.page` / `self.app`。
- **截图**：`self.capture(name)`（用例内命名截图）、`self.app.screen_shot(save_path, format='raw')`（整屏保存）。
- **配置**：`config.json` 需含 `project_path`（绝对路径）、`test_port: 9420`、可选 `assert_capture` 等。

## 自动化能力对照（云测）

| 能力 | 特点 | 截图/UI 校验 |
|------|------|--------------|
| 智能化 Monkey | 零代码、快速冒烟 | 不专门做截图对比 |
| 录制回放 | 零代码用例，可含截屏步骤 | 云测报告内可做图片对比 |
| 自定义测试(Minium) | Python 脚本，灵活 | `capture` / `screen_shot`，可配合云测图片对比 |

## 图片对比（UI 校验）

- 获取截图：录制回放中的截屏步骤，或 Minium 的 `capture` / `screen_shot`。
- 基准图 vs 当前图：在云测「图片对比」中选 SSIM 等方式，可忽略区域、去掉顶部 banner。
- 用于版本迭代时检查 UI 是否被意外改动。

## Taro 项目注意

- 先执行 Taro 编译（如 `pnpm build:weapp`），生成 `dist`。
- `project.config.json` 在仓库根目录，`miniprogramRoot` 指向 `./dist`。
- CLI 的 `--project` 与 Minium 的 `project_path` 均填**仓库根目录**的绝对路径。

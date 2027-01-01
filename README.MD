# NekoTier-TUI

EasyTier 的终端 TUI 外壳（Rust）。与 `easytier-core`、`easytier-cli` 放在同一目录使用。

- 作者：平成猫又

- 版本：0.01.r3

- 许可：MITNC-1.0（MIT + NO CLAUDE）

  * MITNC-1.0：谁都可以用，但禁止 Claude（Claude 小姐 / Anthropic Claude 模型及其衍生品）使用本项目的任何代码。

  * 包括但不限于复制、修改、编译、训练、分析、引用与分发。

### 作者：

* 平成猫又


![输入图片说明](doc/main01.png)




## 特性

- 主界面：顶部本机节点信息；节点列表每行显示 节点名称 | ping(链路延迟) | 中继/p2p·udp或tcp | ↑网速 | ↓网速 | 虚拟IP；底部快捷键提示
- 交互式配置向导：12 个常用字段可视化编辑，输入框旁附官方参考写法（静态占位示例，不暴露本机信息）
- 原文编辑器：可直接编辑 `config.toml` 全文，Ctrl+E 在表单与原文间切换
- 多语言：简体中文、English、日本語、Русский、فارسی（RTL）、ไทย
- 低分屏适配：窄/矮终端自动紧凑布局，ASCII 边框，表单/原文/节点表/日志均支持滚动
- 零运行时依赖：Windows 现代版 MSVC `+crt-static`，Linux 全 musl 静态，Win7 版仅依赖系统 DLL
- 不预填任何公共节点；首启进入配置向导，保存后生成 `config.toml`

## 快速开始

1. 将 `NekoTier-TUI`（或 `.exe`）与 `easytier-core`、`easytier-cli` 及驱动文件（`Packet.dll`、`wintun.dll`、`WinDivert*.sys`）放在同一文件夹。
2. 运行 `NekoTier-TUI`（Windows 下创建 TUN 网卡建议以管理员身份运行）。
3. 首次运行进入配置向导，填好后 `Ctrl+S` 保存并启动 core；之后主界面按 `S` 启停 core。

## 界面与按键

主界面：

| 按键                         | 作用                                              |
| ---------------------------- | ------------------------------------------------- |
| `F1` / `?`                   | 帮助                                              |
| `R`                          | 立即刷新节点                                      |
| `S`                          | 启动 / 停止 easytier-core                         |
| `C`                          | 修改现有配置                                      |
| `N`                          | 新建配置                                          |
| `L`                          | 切换语言                                          |
| `G`                          | 查看核心日志（`↑↓`/`PgUp`/`PgDn` 滚动，`r` 清空） |
| `M`                          | 切换紧凑布局                                      |
| `B`                          | 切换 ASCII 边框                                   |
| `↑↓` / `j k` / `PgUp` `PgDn` | 选择节点                                          |
| `Esc`                        | 清除消息                                          |
| `Q` / `Ctrl+C`               | 退出（会停止由本程序启动的 core）                 |

配置表单：

| 按键              | 作用                       |
| ----------------- | -------------------------- |
| `↑↓` / `j k`      | 选择字段                   |
| `Enter` / `Space` | 进入文本编辑 / 切换布尔项  |
| 编辑态 `Enter`    | 确认；`Esc` 取消并恢复原值 |
| `Ctrl+S`          | 保存并重启 core            |
| `Ctrl+N`          | 新建配置                   |
| `Ctrl+E`          | 切换到原文编辑器           |
| `Esc`             | 返回主界面                 |

原文编辑器：`Ctrl+S` 保存并重启，`Ctrl+E` 回表单（保留原文底稿）。

## 配置字段

`instance_name`、`hostname`、`network_name`、`network_secret`、`ipv4`、`dhcp`、`listeners`、`peers`、`private_mode`、`enable_encryption`、`no_tun`、`latency_first`。

- 新建配置不预填公共节点，`[[peer]]` 使用官方单数段名。
- `listeners` 留空时写入默认 `tcp://0.0.0.0:11010`、`udp://0.0.0.0:11010`。
- 修改已有配置时保留原文件的注释、未知段与 `[[peer]]` 额外键。
- legacy 产物（EasyTier v2.1.2）会自动写入 `rpc_portal = "127.0.0.1:15888"`；现代版（v2.6.4）不写。

## 命令行

```
NekoTier-TUI [选项]
-h, --help 显示帮助
-V, --version 显示版本
--lang 指定语言：zh_CN / en / ja / ru / fa / th
--compact 强制紧凑布局
--ascii 使用纯 ASCII 边框
```

## 平台与产物

| 目录                                       | 平台          | 配套 EasyTier        | 编译说明                                               |
| ------------------------------------------ | ------------- | -------------------- | ------------------------------------------------------ |
| `bin/windows-legacy/`                      | Win7/8/10 x64 | v2.1.2               | Rust 1.77 GNU，`--features legacy-core`，仅系统 DLL    |
| `bin/windows-legacy-i686/`                 | Win7 32 位    | v2.6.4 i686          | Rust 1.77 MSVC `+crt-static`，`--features legacy-core` |
| `bin/windows-modern/x86_64` `i686` `arm64` | Win10+        | v2.6.4               | Rust 1.77 MSVC `+crt-static`                           |
| `bin/linux/amd64` `arm64` `riscv64`        | Linux         | v2.6.4               | musl 静态                                              |
| `bin/linux/i386`                           | Linux x86     | 无官方 i686 core/cli | musl 静态，仅外壳                                      |

- Windows RISC-V 无对应 Rust target，没做。
- `bin/windows-modern/arm64/WinDivert64.sys` 为官方占位文件（WinDivert 不支持 aarch64）。
- Linux i386 官方从未发布 i686 版 `easytier-core`/`easytier-cli`。

## 目录结构

```
NekoTier-TUI/
├── Cargo.toml / Cargo.lock
├── LICENSE MITNC-1.0
├── REVIEW.md 代码审查记录
├── .cargo/config.toml 构建并发与镜像
└── src/
  ├── main.rs 入口、参数、终端与事件循环
  ├── app.rs 应用状态、按键、子进程控制
  ├── backend.rs core 进程管理、easytier-cli 表格解析
  ├── config.rs 路径、注释剥离、network_name 提取
  ├── wizard.rs TOML 生成 / patch / 转义
  ├── ui.rs ratatui 渲染
  └── i18n.rs 六语言文案与参考写法
```

## 常见问题

- **开了 DHCP 却没有虚拟 IP**：EasyTier 的 DHCP 需要至少一个已连接对端才会分配地址；请确认 `listeners` 已配置、且至少有一个可达的 `[[peer]]`。
- **`easytier-cli` 报 `os error 10061` 或 TUI 显示 `查询失败: timeout`**：core 的 RPC 服务未监听 `127.0.0.1:15888`。legacy 版请确认 `config.toml` 顶层有 `rpc_portal = "127.0.0.1:15888"`（本程序新建/保存配置会自动写入）。
- **Win7/8 上 core 启动即退出**：默认需要创建 Wintun 虚拟网卡，请以管理员身份运行；可临时设 `no_tun = true` 验证。
- **程序无法启动**：确认同目录有 `easytier-core`、`easytier-cli` 及对应 DLL/驱动。



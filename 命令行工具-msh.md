# 命令行工具 msh

`@turtlelnc/msh` 与 `@turtlelnc/mes-homework` 是同一份代码发布的两个 npm 包，安装任一即可获得 `msh` 命令。

## 启动与停止

| 命令 | 作用 |
| --- | --- |
| `msh --local` | 127.0.0.1 启动并打开浏览器（`--no-browser` 关闭） |
| `msh --all` | 监听 0.0.0.0，局域网可访问 |
| `msh --stop` | 停止正在运行的实例 |
| `msh --status` | 查看是否在运行 |

## 运维

| 命令 | 作用 |
| --- | --- |
| `msh --power [on\|off]` | 开机自启动（Windows HKCU Run / macOS LaunchAgent / Linux systemd --user） |
| `msh --check` | 自检：Node 版本、密钥、数据目录、数据库、端口、cloudflared |
| `msh --version` / `msh --help` | 版本与帮助 |
| `msh github` | 打开仓库 |

## 学校与模型

| 命令 | 作用 |
| --- | --- |
| `msh --code` | 签发学校开通码（可填备注与有效期） |
| `msh --api` | 选择学校并配置模型 API Key（留空清除） |
| `msh --list` | 按学校列出本机账号 |

## 公网访问

| 命令 | 作用 |
| --- | --- |
| `msh --cfinstall` | 检查并安装 cloudflared |
| `msh --cfset` | 打开浏览器登录 Cloudflare，输入域名后创建隧道并绑定 DNS |
| `msh --cf` | 启动服务并同时运行隧道 |
| `msh --website` | 设置对外网址/CDN（写入 `APP_ORIGIN`） |

## 管理与 AI 集成

| 命令 | 作用 |
| --- | --- |
| `msh --manger` | 打开服务器管理后台（仅本机 + 令牌） |
| `msh --mcp` | 以 stdio 提供 MCP 服务，供 AI Agent 配置本应用 |
| `msh --language zh\|en [--msh]` | 切换全服语言；加 `--msh` 只改命令行语言 |

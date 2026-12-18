# unraid-frpc

Unraid 原生插件：在 Unraid 设置页里管理 [frp](https://github.com/fatedier/frp) 客户端（frpc）——服务器地址、token、隧道增删改、启停与开机自启，不用再手改配置文件和 `/boot/config/go`。

## 安装

1. 打开 Unraid 的「插件（Plugins）」页 →「安装插件（Install Plugin）」。
2. 粘贴下面这个链接，点安装：

   ```
   https://raw.githubusercontent.com/Tao314/unraid-frpc/main/frpc.plg
   ```

3. 装好后到「设置（Settings）→ 网络服务（Network Services）→ frpc」填服务器地址、端口、token 和隧道，保存后点「重启」生效。

安装时插件会：

- 创建 `/boot/config/plugins/frpc`（插件设置）和 `/boot/config/frpc`（frpc 配置与二进制）；
- 从 fatedier/frp 的 v0.72.0 GitHub release 下载 linux_amd64 压缩包到 `/boot/config/plugins/frpc`，由 Unraid 校验固定的 SHA256，校验不通过则中断安装；若 `/boot/config/frpc/frpc` 不存在，再从中提取 frpc 并验证能运行后放到该处，不会动已有的二进制；
- 把设置页、控制脚本写入 `/usr/local/emhttp/plugins/frpc/`；
- 迁移旧的开机自启：备份 `/boot/config/go`（同目录 `go.bak-frpc-<时间戳>`），并删除其中含 `/boot/config/frpc/frpc.toml` 的启动行（其他行不动）；
- 若宿主机上已有 frpc 进程在跑，先停掉再由插件启动，避免重复占用远程端口（Docker 等容器里的 frpc 不受影响）；
- 开机自启默认启用（`ENABLED=yes`）且已配置服务器地址时，自动启动 frpc。

已有 `/boot/config/frpc/frpc.toml` 和二进制的机器可以直接装，配置原样沿用。

## 功能

- 状态显示：运行/停止、PID、frpc 版本；
- 启动 / 停止 / 重启按钮；
- 开机自启开关；
- 服务器设置：地址、端口、token（密码框）；
- 隧道表格：增删改名称、类型（tcp/udp）、本地 IP、本地端口、远程端口；按本地 IP（同 IP 按本地端口）排序显示与保存，点「本地 IP」表头可切换升/降序；
- 保存校验：必填、端口 1–65535、隧道名与远程端口不重复；保存后提示重启生效；
- 日志尾部 100 行。

插件不认识的配置不会丢：`frpc.toml` 里未知的顶层键、未知段（如 `[log]`、`[transport]`）和隧道里的未知键，在设置页保存后都会原样保留。注释不会保留。

## 配置位置

| 内容 | 路径 |
| --- | --- |
| frpc 配置 | `/boot/config/frpc/frpc.toml` |
| frpc 二进制 | `/boot/config/frpc/frpc` |
| 插件设置（开机自启） | `/boot/config/plugins/frpc/frpc.cfg` |
| 插件文件（内存盘，重启后由插件重装恢复） | `/usr/local/emhttp/plugins/frpc/` |
| 运行时二进制副本 | `/usr/local/bin/frpc` |
| PID 文件 | `/var/run/frpc.pid` |
| 日志 | `/var/log/frpc.log` |

`frpc.toml` 格式（frpc 原生格式子集）：

```toml
serverAddr = "frps.example.com"
serverPort = 5443

[auth]
token = "your-token"

[[proxies]]
name = "ssh"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 6022
```

手动改 `frpc.toml` 后，在设置页点「重启」即可生效。手动升级 frpc：把新版二进制覆盖到 `/boot/config/frpc/frpc` 后重启 frpc（插件只在二进制缺失时才从压缩包提取，不会覆盖你放的版本）。

## 更新

在 Unraid「插件」页检查更新即可，插件通过 `.plg` 里的 `pluginURL` 拉取新版。更新不会覆盖 `frpc.toml`、二进制和开机自启设置。

## 卸载

在 Unraid「插件」页卸载 frpc。卸载会停止 frpc 并删除插件文件（`/usr/local/emhttp/plugins/frpc` 和运行时副本），但**保留** `/boot/config/frpc`（配置 + 二进制）和 `/boot/config/plugins/frpc`（插件设置），重装后可直接恢复原配置。如需彻底清理，卸载后手动删除这两个目录即可。注意卸载不会恢复 `/boot/config/go` 里被迁移删除的启动行（备份文件还在，可手动恢复）。

## 说明与限制

- 仅支持 x86_64（linux_amd64 二进制）。
- 下载的 frp 压缩包由 Unraid 按 `.plg` 中固定的 SHA256 校验；也可以自己放二进制到 `/boot/config/frpc/frpc`，插件不会覆盖。
- 设置页只管理上面列出的配置子集；更复杂的 frpc 配置（visitor、负载均衡、插件等）请手改 `frpc.toml`，未知内容保存时会被保留。
- 全新安装且未填服务器地址时不会自动启动，填好保存并重启即可。

## License

MIT，见 [LICENSE](LICENSE)。

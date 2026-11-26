# ugN2T 客户端 · 使用说明
官方网站 → https://uglife.cn    
          https://uglife.cn/en
> **这是一个用爱发电的闭源联机工具。** 作者 tudouni，联系 QQ：601083006。  
> **非营利用途可以免费下载、运行和分发**；想商用或盈利，请先联系我协商。  
> 不提供源码，不是开源项目，也不是 source-available。本目录就是客户端仓库的全部内容。
<img width="2127" height="1178" alt="QQ_2026-11-27_01-25-08" src="https://github.com/user-attachments/assets/cb31ac6f-ff91-4822-89a4-f8864fd97d66" />
<img width="2073" height="1172" alt="2" src="https://github.com/user-attachments/assets/9e725ead-8a43-412e-97e8-b11674521b35" />
<img width="2077" height="1187" alt="3" src="https://github.com/user-attachments/assets/af423207-4908-4a32-8b70-b3b03ebc9bae" />
<img width="2067" height="1179" alt="4" src="https://github.com/user-attachments/assets/e58bac97-86d2-4268-9183-a47cc19fe4a6" />

---

## 1. 这是什么

ugN2T 客户端把自研的 **N2T1 + MESH1** 双引擎嵌在同一个进程里，创建虚拟二层局域网，用来玩依赖局域网广播 / ARP 的老游戏（也支持普通 IPv4 / IPv6 联机）。

- 不需要另外启动 `edge.exe` / `supernode.exe` / `n2t.exe`，引擎就在客户端进程内。
- 创建或加入房间后立刻进入房间视图，隧道在后台启动。
- 只有实际收到直连帧或探测应答才显示 P2P；只注册到同一房间不算。
- **不解析、不翻译、不互通其它虚拟局域网项目的线协议**；所有节点都要运行 ugN2T。
- macOS / iOS / darwin **不支持**；Android 目前只有引擎绑定，不提供 APK（主要是菜）。

## 2. 文件清单

| 路径 | 说明 |
|---|---|
| `windows-x64/client.exe` | Windows 10/11 x64（或 Server 2016+）GUI 客户端 |
| `windows-x64/client.json` | 配置模板，不含密钥/令牌 |
| `linux-x64/client` | Linux x86_64 命令行客户端（SteamOS / Ubuntu / Deepin 通用） |
| `linux-x64/client.json` | 配置模板 |
| `README.md` | 本说明 |
| `LICENSE.txt` | 授权约定 |
| `SHA256SUMS` | 本目录全部文件的 SHA-256 |

## 3. 安装与启动

### Windows

1. 自行安装 OpenVPN 官方 `tap-windows6` 驱动（或启动自动检测环境安装）。
2. 把 `windows-x64/` 整个解压到任意目录，例如 `D:\ugN2T\client\`。
3. 右键 **`client.exe` → 以管理员身份运行**（需要创建/管理 TAP 网卡）。
4. 浏览器打开 <http://127.0.0.1:17890/>，页面只监听本机，可随时关闭页面，程序缩小在右下角点击重新呼出。

### Linux

```bash
cd linux-x64
chmod +x client
sudo setcap cap_net_admin+ep ./client   # 需要 CAP_NET_ADMIN 和 /dev/net/tun
./client
```

然后打开 <http://127.0.0.1:17890/>。不建议长期以 root 运行。

## 4. 怎么联机

- **中央大厅**：用邀请码注册登录，创建房间后把 **6 位房间号**发给朋友；朋友输入房间号（和可选密码）加入。
- **免登录 · 自建房间**：房主填昵称/房间名，公网联机时填真实对外 IP （支持ipv4/ipv6）或域名，然后复制“邀请好友”里的**完整地址**：

```text
192.168.1.10:17891/#token=...
```

朋友粘贴完整地址并填昵称加入。旧格式 `IP:端口` 已不能加入；token 在 URL fragment 里，不会发给服务器或写进网页请求日志。
**免登录自建房间 可能需要用户自行映射路由器端口或开放DMA主机（不建议，可能会将主机暴露在公网）**

房主离开时：中央大厅的普通房间会把房主随机转给一名剩余成员；自托管房间因房主本机中继消失而直接解散。

## 5. 配置项（`client.json`）

| 字段 | 说明 |
|---|---|
| `ui_port` | 本地管理页面端口，默认 `17890`；改后重启客户端 |
| `open_browser` | 启动时是否自动打开浏览器 |
| `control_port` | 本地房间控制端口，默认 `17891`；**不要映射到公网** |
| `supernode_port` | 本地中继/注册端口，默认 UDP `27777` |
| `advertise_host` | 自建房间对外宣告的 IP/域名，可带端口；公网联机必须填真实公网地址 |
| `n2t.family` | underlay 地址族 `auto` / `ipv4` / `ipv6`，与虚拟 IP 地址族独立 |
| `n2t.tap_device` | 指定 TAP 网卡名称/友好名；留空自动选择 |
| `n2t.extra_edge_args` / `extra_supernode_args` | 兼容参数透传，不确定含义时不要填 |

MESH1 中继固定使用 UDP `28777`（`27777 + 1000`），只有被其它节点直接访问时才需要放行。

旧配置里的 `edge_path` / `supernode_path` / `binary` 以及旧的社区配置段仍可读入迁移，但运行时忽略，保存后不再写出。

## 6. 校验文件

`SHA256SUMS` 覆盖本目录下全部文件。Windows PowerShell：

```powershell
Get-Content .\SHA256SUMS | ForEach-Object {
  $hash, $path = $_ -split '  ', 2
  $actual = (Get-FileHash -LiteralPath $path -Algorithm SHA256).Hash.ToLowerInvariant()
  if ($actual -ne $hash) { throw "SHA256 不匹配: $path" }
}
'SHA256 OK'
```

Linux / macOS 终端（仅用于校验，不代表支持运行客户端）：

```bash
sha256sum -c SHA256SUMS
```

当前没有 Authenticode 签名，SmartScreen / 杀软提示“未知发布者”属已知情况，请以发布页 SHA-256 为准。

## 7. 已知限制

1. 非 IP EtherType 只做基本透传；IPv4 multicast 不是完整原生实现。
2. 老 IPX 游戏需要游戏侧补丁（CnCNet / IPXWrapper）。请从官方渠道自行下载安装，本仓库不附带，也不与引擎混用。
3. 公网双机 IPv6、真实 TAP/TUN 双栈互 ping 和逐款游戏实测仍需在目标环境验收。
4. 管理页和本地控制口只监听 `127.0.0.1`，不要把 `17890` / `17891` 暴露到公网。

## 8. 许可与联系

非营利用途：免费下载、运行、原样分发（转发时带上 `SHA256SUMS` 和 `LICENSE.txt`）。  
商用或任何盈利行为：请先联系我另行协商分成，QQ：601083006。

软件按“现状”提供，无保修、无更新承诺。详细约定见 [`LICENSE.txt`](LICENSE.txt)。

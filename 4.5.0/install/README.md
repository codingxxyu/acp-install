# ACP 4.5.0 全新安装 global 集群

本目录是 ACP 4.5.0 全新安装 `global` 集群的现场 runbook。安装会在 `global` 集群上部署 ACP Core 和必需的 Aligned Extensions；不支持装进已有的 Kubernetes 环境。

所有命令和取值以 ACP 4.5 官方文档为准（离线副本取于 2026-12-04）。

## 选择安装路径

按 `global` 集群节点运行的操作系统选路径：

| 节点操作系统 | 安装路径 | 本仓库文档 |
|---|---|---|
| Alauda OS，通过 infrastructure provider 在 Huawei DCS、VMware vSphere、Huawei Cloud Stack 或 Bare Metal 上创建 | Install on Alauda OS | 待补（本目录暂无） |
| 非 Alauda OS，例如 Ubuntu、RHEL，节点由你自己准备 | Install on Non-Alauda OS | 本目录 [03-non-alauda-os.md](03-non-alauda-os.md) |

## 文档顺序

| 顺序 | 文档 | 什么时候做 |
|---|---|---|
| 1 | [01-mirror-registry.md](01-mirror-registry.md) | 仅在**没有现成镜像仓库**时做。强烈建议使用组织自己的镜像仓库（如 Harbor），有则跳过本步 |
| 2 | [02-upload-payload.md](02-upload-payload.md) | 两条路径都要做：下载安装包，把目标版本 payload 完整上传到镜像仓库 |
| 3 | [03-non-alauda-os.md](03-non-alauda-os.md) | 非 Alauda OS 路径：节点预处理、启动安装器、Web UI 参数 |
| 4 | 03 内的「验证」「下一步」 | 安装完成后验收，然后发布 Common Extensions、装 Product Docs 插件 |

## 现场值总表

> ⚠️ 本仓库是公开的。现场真实值（地址、账号、密码等）记在本地上下文文档，不写进本仓库。下表只放占位符。

| 项 | 值 | 状态 | 说明 |
|---|---|---|---|
| 镜像仓库地址 | `<registry-address>` | ⏳ 待填 | 格式 `<host-or-IPv4>[:port]`，不带 `http://` 或 `https://`；仓库用 IPv6 时必须用域名 |
| 上传账号（push） | `<registry-username>` | ⏳ 待填 | `res/upload.sh` 用，需能创建/更新仓库路径并推送镜像 |
| 拉取账号（pull） | `<registry-pull-username>` | ⏳ 待填 | `setup.sh` 用，需有拉取权限；可以与上传账号不同 |
| Core Package 版本 + 架构 | `<core-package-file>` | ⏳ 待填 | 例如 `v4.5.0`；架构 `amd64` / `arm64` / `hybrid` |
| ACP Common Aligned Extensions 版本 + 架构 | `<aligned-packages-dir>` | ⏳ 待填 | 必须与 Core Package 同版本、同架构 |
| ACP Common Agnostic Extensions 版本 + 架构 | `<agnostic-packages-dir>` | ⏳ 待填 | 必须与 Core Package 同版本、同架构 |
| global VIP（Cluster Endpoint） | `<global-vip>` | ⏳ 待填 | 只能是 IP，不能填域名 |
| 平台访问地址 | `<platform-address>` | ⏳ 待填 | 域名或 VIP；做容灾或需要 IPv6 访问时必须用域名 |
| 证书 | 自签名 / 自有证书 | ⏳ 待填 | 容灾不支持自签名证书 |
| 控制平面节点数 | 1 或 3 | ⏳ 待填 | 3 个为高可用；单控制平面集群无法升级 |
| 网络协议 | IPv4 / IPv6 / 双栈 | ⏳ 待填 | 装完不能改 |

## 安装前必须定下的事

以下摘自官方 Plan 页「Confirm Install-Time Decisions」，只列非 Alauda OS 路径：

| 决定 | 要定什么、准备什么 | 详见 |
|---|---|---|
| 安装包 | 下载同版本、同 CPU 架构的 Core Package、ACP Common Aligned Extensions、ACP Common Agnostic Extensions | 02 |
| 外部平台镜像仓库 | 准备一个所有节点都能访问的仓库，并上传目标版本 payload | 01、02 |
| Cluster Endpoint | 外部负载均衡，或 Self-built VIP（必须是 IP，不能是域名） | 03 开工前 |
| 平台访问地址 | 解析到 Cluster Endpoint VIP 的域名，或直接用该 VIP（无需第二个 VIP）；容灾和 IPv6 访问必须用域名 | 03 第 4 步 |
| External VIP | 只有部分业务集群访问不到平台访问地址时才准备；像平台访问地址一样在负载均衡上配置 | 03 第 4 步 |
| 证书 | 为平台访问地址提供受信任的证书和私钥，或用平台生成的自签名证书；容灾要求提供覆盖域名、两侧一致的证书 | 03 第 4 步 |
| 集群网络 | IPv4、IPv6 或双栈 | 03 第 3、4 步 |
| 节点 | 节点名、节点角色、是否需要平台节点隔离 | 03 第 1、4 步 |
| Global 集群容灾 | 是否需要主备两个 `global` 集群；需要的话先读 `non_alauda_os/global_dr` | 官方文档 |

- ⚠️ ACP 4.5 及以后的**全新安装必须使用外部平台镜像仓库**，不支持平台内置 Registry。只有从早期版本升级上来的 `global` 集群可以继续用内置 Registry。
- 计划做容灾的，先读容灾页面再装 ACP Core：容灾会影响域名、VIP、证书、负载均衡规则、镜像仓库、安装包架构和安装参数的一致性。

## 与原笔记相比的修正

原笔记分两部分：mirror-registry 安装，以及在 Core Package `installer/` 下执行 `res/upload.sh` 和 `setup.sh --registry "<ip>"`。按官方 4.5 文档核对后，修正如下：

1. **补上漏掉的关键步骤**：运行 `res/upload.sh` **之前**，必须把 ACP Common Aligned Extensions 的全部安装包复制到 `installer/plugins/`。否则上传的 payload 不完整，必需的 Aligned Extensions 会缺失。ACP Common Agnostic Extensions **不要**复制进去，装完后用 Violet 发布。见 02 第 3 步、03 第 2 步。
2. **`setup.sh` 要带凭据**：对需要认证的镜像仓库，`setup.sh` 必须同时带 `--username` 和 `--password`（不能只给一个）。mirror-registry 一定有凭据，所以用 mirror-registry 时这条一定适用。拉取账号可以与上传账号不同。见 03 第 3 步。
3. **不在文档里写明文凭据**：IP、账号、密码一律用占位符；密码一律用 `read -rsp` 交互输入，用完 `unset`。

原笔记中正确的部分：

- mirror-registry 的解压、凭据文件、`./mirror-registry install --auth-file /root/registry.auth`、`./mirror-registry status`、`curl -k -u ... /v2/_catalog` 返回 `{"repositories":[]}`，与官方命令一致。
- `bash res/upload.sh all ...` 和 `bash res/upload.sh necessary ...` 两条命令都要执行，且都必须成功。

## 官方文档

- Overview：https://docs.alauda.io/container_platform/4.5/install/overview.html
- Plan：https://docs.alauda.io/container_platform/4.5/install/prepare/planning.html
- Install on Non-Alauda OS：https://docs.alauda.io/container_platform/4.5/install/non_alauda_os/index.html

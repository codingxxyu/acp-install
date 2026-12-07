# 03 在非 Alauda OS 上安装 global 集群

用途：在自己准备的非 Alauda OS 节点（如 Ubuntu、RHEL）上完成节点预处理、启动安装器、填 Web UI 参数，并验收和做装后必做项。

适用路径：非 Alauda OS。

返回：[README](README.md)

前置：[02-upload-payload.md](02-upload-payload.md) 已完成，镜像仓库里已有完整的 4.5.0 payload。

## 开工前

- [ ] 节点上**没有**已有的 Kubernetes 集群（有的话先备份数据并清理环境；不支持装进已有 Kubernetes）
- [ ] 计划做 Global 集群容灾的，先读官方 Global Cluster Disaster Recovery 页面
- [ ] 节点规格满足下表（只算 `global` 集群本身，Extensions 等另需资源）
- [ ] ARM 节点（如 Kunpeng 920）用 x86 配置的 2 倍，至少 1.5 倍。例：x86 需 8 核 16 GB 时，ARM 用 16 核 32 GB，至少 12 核 24 GB
- [ ] 第一个控制平面节点（启动安装器的那台）除常规磁盘外，另有至少 120 GB、建议 250 GB 用于解压 Core Package 和复制进去的 Extension 包
- [ ] 网络：有硬件负载均衡建议用；没有则启用 `Self-built VIP`（基于 keepalived）
- [ ] global VIP 作为 Cluster Endpoint，**只能是 IP**，不能是域名
- [ ] `global` 集群节点避开 `172.17`–`18` 网段（已占用需调整 nerdctl 配置，加 bip 参数）
- [ ] 负载均衡已按 Communication Matrix 中「Platform Access Address and `global` VIP」一节，把标记为 **Forward on load balancer** 的端口转发到所有控制平面节点：https://docs.alauda.io/container_platform/4.5/install/prepare/communication_matrix.html#global_vip
- [ ] 网络带宽与延迟：集群内 ≥ 1 Gbps（建议 10 Gbps）、≤ 10 ms

| 架构 | 节点 | 每个节点 CPU 和内存 |
|---|---|---|
| Multi-Cluster | 3 个控制平面节点，规模增长时增加 | 取决于纳管集群数量 |
| Single Cluster | 3 个控制平面节点 | 至少 8 核 16 GB，worker 节点增多时相应增加 |
| Single Node | 1 个节点 | 至少 12 核 24 GB（仅测试/PoC，不能升级） |

## 步骤

### 1. 节点预处理

**在哪执行**：`global` 集群的**每个节点**，`root`

从解压后的 Core Package `res/` 目录取出 `init.sh`，拷到各节点执行：

```bash
bash init.sh
```

> ⚠️ `init.sh` 不处理全部检查项，尤其**不会**设置 `transparent_hugepage=never`、`UsePAM`、`DefaultTasksMax`。执行后逐项完成下面的检查。
>
> `init.sh` 会关闭主机防火墙。安全策略要求保留防火墙的，给 `init.sh` 传对应的 `--skip-` 参数，并先按官方 Hardened Node Security Configuration 配置，不要事后再打开。

**✅ 通过标准**（✅ 必须满足；⚠️ 特定场景必须满足）：

OS 与内核
- ✅ 内核命令行包含 `transparent_hugepage=never`
- ✅ 内核模块 `ip_vs`、`ip_vs_rr`、`ip_vs_wrr`、`ip_vs_sh` 可用：`modinfo ip_vs ip_vs_rr ip_vs_wrr ip_vs_sh` 不报 `Module <name> not found`（无需手工加载）
- ⚠️ 用 Kube-OVN 时，`geneve`、`openvswitch` 也要可用：`modinfo geneve openvswitch`
- ✅ SELinux 和 AppArmor 关闭
- ✅ 主机防火墙关闭（除非按加固配置保留）
- ✅ 关闭 `swap`

用户与权限
- ✅ SSH 用户有 `root` 权限，`sudo` 免密
- ✅ `/etc/ssh/sshd_config` 中 `UseDNS no`
- ⚠️ PAM 会话策略可能阻断非交互 SSH 登录时，加节点前给 `sshd` 设 `UsePAM no`，节点 `Ready` 后可改回
- ✅ `systemctl show --property=DefaultTasksMax` 返回 `infinity`；否则在 `/etc/systemd/system.conf` 设 `DefaultTasksMax=infinity` 并执行 `systemctl daemon-reexec`

节点网络
- ✅ `hostname` 不超过 36 个字符；以字母或数字开头和结尾；只含小写字母、数字、`-`、`.`，且不含 `.-`、`..`、`-.`
- ✅ `/etc/hosts` 中 `localhost` 解析到 `127.0.0.1`
- ✅ `/etc/resolv.conf` 存在且有 `nameserver`，但不能有 172 开头的地址（关闭 systemd-resolved）
- ⚠️ `/etc/resolv.conf` 不配置 search 域（必须配置时见官方 Configure Search Domain）
- ✅ 机器 IP 不能是 loopback、组播、link-local、全 0 或广播地址
- ✅ `ip route` 有默认路由或指向 `0.0.0.0` 的路由
- ✅ 端口未被占用：控制平面节点 `2379`、`2380`、`6443`、`10249`~`10256`；安装器所在节点另加 `8080`、`12080`、`12443`、`16443`；worker 节点 `10249`~`10256`
- ✅ Kube-OVN 时 `6641`、`6642` 未占用；Calico 时 `179` 未占用
- ⚠️ nerdctl 需要的 `172.17.x.x`~`172.18.x.x` 网段未被占用（占用且不能改时联系技术支持）

软件与目录
- ✅ 已安装 `ip`、`ss`、`tar`、`swapoff`、`modprobe`、`sysctl`、`md5sum`，以及 `scp` 或 `sftp`
- ⚠️ 计划用 TopoLVM 或 Rook 本地存储时，安装 `lvm2`
- ✅ `/etc/systemd/system/kubelet.service` 不存在
- ✅ `/tmp` 挂载参数不含 `noexec`
- ✅ 已删除与 `global` 集群组件冲突的软件包（见官方 Remove Conflicting Packages）
- ✅ 以下路径存在则删除：`/var/lib/docker`、`/var/lib/nerdctl`、`/opt/nerdctl/`、`/var/lib/containerd`、`/var/log/pods`、`/var/lib/kubelet/pki`

跨节点
- ✅ 节点间网络不受限：默认无主机防火墙时，节点间不能有网络防火墙限制
- ✅ 各节点 `hostname` 唯一
- ✅ 所有节点时区一致，时间同步误差 ≤ 10 秒

**❌ 不通过**：按官方 Node Preprocessing 页的 Appendix 逐项处理（transparent_hugepage、UsePAM、冲突软件包、search 域等都有具体步骤）。

### 2. 解压 Core Package 并准备 `plugins/`

**在哪执行**：第一个控制平面节点，`root`。**02 里已经做过就跳过本步。**

```shell
mkdir -p /root/cpaas-install
tar -xvf <path-to-core-package>/<core-package-file> -C /root/cpaas-install
cd /root/cpaas-install/installer || exit 1
```

每个 ACP Common Aligned Extensions 包执行一次，然后确认：

```shell
cp <path-to-extension-package> /root/cpaas-install/installer/plugins/
ls -1 /root/cpaas-install/installer/plugins/
```

**✅ 通过标准**：
- `plugins/` 里有 ACP Common Aligned Extensions 的全部包，没有 Agnostic 包
- 解压目录所在磁盘至少 120 GB

**❌ 不通过**：缺包补拷，误拷的 Agnostic 包删掉。安装器只处理手工放进 `plugins/` 的包。

### 3. 启动安装器

**在哪执行**：第一个控制平面节点，`/root/cpaas-install/installer/`

认证仓库（mirror-registry 一定是这种）：用**拉取账号**，用户名和密码一起给。

```bash
export REGISTRY_ADDRESS="<registry-address>"
export REGISTRY_USERNAME="<registry-pull-username>"
read -rsp "Registry password: " REGISTRY_PASSWORD
export REGISTRY_PASSWORD
printf '\n'

bash setup.sh \
  --registry "$REGISTRY_ADDRESS" \
  --username "$REGISTRY_USERNAME" \
  --password "$REGISTRY_PASSWORD"

unset REGISTRY_PASSWORD
```

仓库允许匿名拉取时：

```bash
bash setup.sh --registry "<registry-address>"
```

规则：
- 仓库地址用 `<host-or-IPv4>[:port]`，不带 `http://` 或 `https://`；**仓库用 IPv6 时必须用域名**
- `--username` 和 `--password` 不能只给一个
- 拉取账号可以与 02 中的上传账号不同
- 要建 **IPv6 单栈** `global` 集群时，启动安装器时必须显式加 `--ip-family ipv6`（官方示例：`bash setup.sh --ip-family ipv6`）；不加则默认支持 IPv4 单栈和双栈

**✅ 通过标准**：
- 终端输出安装器 Web 控制台访问地址
- ⏳ 约 5 分钟后，在自己 PC 的浏览器里能打开该地址
- 该节点的 IP 和 `8080` 端口可以正常访问

**❌ 不通过**：Web UI 打不开时，看 `setup.sh` 的终端输出和该节点上 `nerdctl ps`，确认 `minialauda-control-plane` 容器为 Running、浏览器能访问 `8080`。

### 4. 在 Web UI 填参数并提交

**在哪执行**：浏览器，安装器 Web UI

逐项核对后再确认安装：

| 参数 | 要点 |
|---|---|
| Kubernetes Version | 可选版本都经过测试，建议选最新 |
| Cluster Network Protocol | IPv4 单栈 / IPv6 单栈 / 双栈。双栈需所有节点都配好 IPv6 地址。⚠️ **设置后不能修改** |
| Cluster Endpoint | 填预先准备的 global VIP（IP，不支持域名）。`Self-built VIP` 默认关闭，没有负载均衡时才开；开启需有可用 VRID、主机网络支持 VRRP、所有控制平面节点与 VIP 同一子网。单节点体验场景可直接填节点 IP |
| Platform Access Address | 不区分时填与 Cluster Endpoint 相同的地址；需区分（如对外访问）时填预先准备的域名或 External IP。默认只开 HTTPS。做容灾或需要 IPv6 访问时必须填域名。更多访问地址可在 **Other Settings > Other Platform Access Addresses** 添加 |
| Certificate | 默认平台自签名证书；需要自有证书时上传 |
| Image Repository | 地址和拉取凭据必须与传给 `setup.sh` 的值一致；仓库里必须已有完整的目标版本 Core 和 Extension payload；IPv6 仓库用域名 |
| Container Network | 默认子网与 Service 网段不能重叠；Kube-OVN Overlay 时容器网络不能与主机网络同网段 |
| Node Name | 选 `Host Name as Node Name` 时所有节点主机名必须唯一 |
| `global` Cluster Platform Node Isolation | 只在计划让 `global` 集群跑应用负载时开启；开启后节点可设为 `Platform Exclusive`（DaemonSet 除外） |
| Add Node | 控制平面节点支持 1 或 3 个（3 个为高可用）。Kube-OVN 时可通过网关名指定节点网卡 |

**✅ 通过标准**：
- 所有字段与 README「现场值总表」一致
- 添加节点时节点可用性检查通过

**❌ 不通过**：节点可用性检查失败时，按页面提示调整后重新添加。安装卡住时看 `tail -f /var/cpaas/data/installer.log`，找最后完成的阶段和第一个重复或失败的操作。

### 5. 验证

**在哪执行**：安装节点（第一个控制平面节点），对新 `global` 集群执行 `kubectl`

5.1 Web UI：安装器显示平台访问 URL，点 **Access** 打开，能看到平台登录页。

5.2 平台组件、Extensions、Pod：

```shell
# All nodes are Ready
kubectl get nodes

# ClusterModule/global reports the base module as deployed and healthy
kubectl get clustermodule global -o jsonpath='{.status.base.deployStatus}{" "}{.status.base.runningStatus}{"\n"}'

# No AppRelease is in a failed state
kubectl get apprelease -A

# Core and Aligned modules report their current phase and version
kubectl get moduleinfo -l cpaas.io/cluster-name=global

# No Pod is stuck outside Running or Completed
kubectl get pod --all-namespaces | awk '{if ($4 != "Running" && $4 != "Completed")print}' | awk -F'[/ ]+' '{if ($3 != $4)print}'
```

**✅ 通过标准**：
- 所有节点 `Ready`
- `ClusterModule/global` 输出 `Completed Healthy`
- 没有失败状态的 AppRelease
- 以下 8 个组件已安装，对应 `ModuleInfo` 为 `Running` 且是目标版本：
  - Alauda Container Platform Web Console
  - Alauda Container Platform Web Console Central
  - Alauda Container Platform Marketplace Web Console
  - Alauda Container Platform Application Catalog
  - Alauda Container Platform Observability Essentials
  - Alauda Container Platform Essentials
  - Alauda Container Platform Cluster Essentials
  - Alauda Container Platform GatewayAPI Plugin
- `cpaas-system` 中关键 Pod 为 `Running` 或 `Completed`
- Web Console 中 **Administrator > Marketplace > Cluster Plugins** 里必需应用可用，没有安装失败

5.3 平台镜像源：

```bash
kubectl get productbase base \
  -o jsonpath='{.spec.registry.address}{"\t"}{.spec.registry.external}{"\n"}'

kubectl -n cpaas-system get registry cpaas-registry \
  -o jsonpath='{.spec.mode}{"\t"}{.spec.endpoints}{"\t"}{.status.phase}{"\n"}'

# 认证仓库：只确认 Secret 存在，不打印内容
kubectl -n cpaas-system get secret global-registry-auth

kubectl -n cpaas-system get cluster global \
  -o jsonpath='{.metadata.annotations.cpaas\.io/registry-address}{"\n"}'

kubectl get moduleplugins

kubectl get pods --all-namespaces \
  | awk '$4 ~ /ImagePullBackOff|ErrImagePull/'
```

**✅ 通过标准**：
- `ProductBase` 输出 `cpaas-registry.cpaas-system` 和 `true`
- `cpaas-registry` 输出 `mirror`、准备好的仓库地址、`Ready`
- 认证仓库时 `global-registry-auth` Secret 存在
- `cluster global` 记录的仓库地址与 `ProductBase` 一致
- 必需的 Extension catalog 条目存在
- 最后一条 Pod 命令**无输出**
- 注意：`ProductBase.status.artifacts` 里可选或未安装 Extensions 的条目显示 `Absent` 属正常，不代表安装失败

**❌ 不通过**：Pod `ImagePullBackOff`/`ErrImagePull` 时 `kubectl describe pod <pod> -n <namespace>`，并从失败节点测试仓库，区分是缺 manifest 还是 DNS、路由、防火墙、CA 信任、拉取凭据或仓库可用性问题。

### 6. 下一步：发布 Common Extensions

**在哪执行**：装有 Violet v4.2.13 或更高版本、能访问 ACP 和镜像仓库、并有解压后 Core Package `plugins/` 目录的机器（例如第一个控制平面节点）

安装过程推送了 `plugins/` 里所有包的镜像，并发布了 Aligned Extensions 的 cluster plugins，但**没有发布它们的 Operators**；Agnostic Extensions 的包也没有上传。建议装完立即发布。

6.1 发布 ACP Common Aligned Extensions 的 Operators（镜像已在仓库，`--skip-push` 不推镜像，不需要 `--dest-repo`）：

```bash
read -rsp "Platform token: " PLATFORM_TOKEN; printf '\n'
violet push <plugins-dir> --platform-address "https://<platform-address>" --platform-token "${PLATFORM_TOKEN}" --skip-push
```

`<plugins-dir>` 填 `/root/cpaas-install/installer/plugins/`。

6.2 发布 ACP Common Agnostic Extensions（把下载的 Agnostic 包放到同一目录；用能 push 的仓库账号；仓库无需凭据时用 `--no-auth` 代替仓库凭据）：

```bash
REGISTRY_ADDRESS="<registry-address>"
REGISTRY_USERNAME="<registry-username>"
read -rsp "Registry password: " REGISTRY_PASSWORD; printf '\n'
violet push <agnostic-packages-dir> --platform-address "https://<platform-address>" --platform-token "${PLATFORM_TOKEN}" \
  --dest-repo "${REGISTRY_ADDRESS}" --username "${REGISTRY_USERNAME}" --password "${REGISTRY_PASSWORD}"
unset PLATFORM_TOKEN REGISTRY_PASSWORD
```

**✅ 通过标准**：
- **Administrator > Marketplace > OperatorHub** 选 `global` 集群，两组 Common Extensions 的 Operators 都列出且可安装

**❌ 不通过**：`violet push` 失败时看官方 Violet 文档的 Troubleshooting。

其他装后事项（按场景）：
- 建议立即：在 **Administrator > Marketplace > Cluster Plugins**（`global` 集群）安装 **Alauda Container Platform Product Docs** 插件，否则平台内帮助链接 404
- 按需：创建或接入业务集群；上传安装其他 Extensions
- 用户入驻前：配置身份源、用户、角色、项目
- 上业务前：存储、网络、仓库访问；上生产前：备份、升级、监控
- 容灾环境：对备 `global` 集群重复 6.1、6.2（见官方 Next Steps）

## 排障

| 现象 | 先看哪里 | 看什么 |
|---|---|---|
| Web UI 打不开 | `setup.sh` 终端输出；安装节点上 `nerdctl ps` | `minialauda-control-plane` 容器 Running，浏览器能访问 `8080` |
| 安装日志不动 | `tail -f /var/cpaas/data/installer.log` | 最后完成的阶段，第一个重复或失败的操作 |
| 卡在网络和 Core 组件 | 新集群上 `kubectl -n kube-system get pods` | Kube-OVN、CoreDNS、kube-proxy Pod 为 `Running`；拉镜像失败通常指向仓库路径问题 |
| `ClusterModule/global` 不健康 | `kubectl describe clustermodule global` | 指出阻塞的 Core 或 Aligned 模块的 status condition |

- 安装完成 30 分钟后安装器容器仍在时，在安装节点执行 `nerdctl rm -f minialauda-control-plane`。
- 提工单前收集：`/var/cpaas/data/installer.log`、相关 `kubectl describe` 输出、失败资源的 conditions、Core Package 确切版本和架构。**不要附仓库密码或 Secret 内容。**
- 上传阶段（安装器启动前）的失败见 [02 排障](02-upload-payload.md#排障)。

## 官方文档

- Prerequisites：https://docs.alauda.io/container_platform/4.5/install/non_alauda_os/prerequisites.html
- Node Preprocessing：https://docs.alauda.io/container_platform/4.5/install/non_alauda_os/node_preprocessing.html
- Installing：https://docs.alauda.io/container_platform/4.5/install/non_alauda_os/installing.html
- Installer Parameters：https://docs.alauda.io/container_platform/4.5/install/non_alauda_os/installer-parameters.html
- Installation Troubleshooting：https://docs.alauda.io/container_platform/4.5/install/non_alauda_os/troubleshooting.html
- Global Cluster Disaster Recovery：https://docs.alauda.io/container_platform/4.5/install/non_alauda_os/global_dr.html
- Plan：https://docs.alauda.io/container_platform/4.5/install/prepare/planning.html
- Validation：https://docs.alauda.io/container_platform/4.5/install/validation.html
- Next Steps：https://docs.alauda.io/container_platform/4.5/install/next_steps.html

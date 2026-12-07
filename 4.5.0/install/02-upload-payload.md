# 02 下载安装包并上传目标版本 payload

用途：下载同版本、同架构的 Core Package 和两组 Common Extensions，把 4.5.0 的完整 payload 上传到外部平台镜像仓库。

适用路径：Alauda OS 与非 Alauda OS 两条路径都要做；本文的解压位置按非 Alauda OS 路径写。

返回：[README](README.md)

> ⚠️ 安装器**不会**把缺失的镜像或安装包复制到仓库里。必须在运行 `setup.sh` 之前完成本文的上传。
>
> ⚠️ 使用与要安装的 ACP Distribution Version、CPU 架构**完全一致**的 Core Package。不要复用其他版本或其他架构的 payload。

## 开工前

- [ ] 有 Customer Portal 授权账号（没有的联系技术支持）
- [ ] 已定好架构：`amd64`（x86）、`arm64`（ARM）或 `hybrid`（同时含 x86 和 ARM 镜像，包更大）
- [ ] 镜像仓库已就绪：组织仓库，或按 [01](01-mirror-registry.md) 搭好的 mirror-registry
- [ ] 镜像仓库满足下方「仓库前提」
- [ ] global 第一个控制平面节点上 `/root/cpaas-install` 所在磁盘至少 120 GB 可用，建议 250 GB（含复制进去的 Extension 包）

## 仓库前提

- 支持 Core Package 工具执行的标准镜像 push 和 pull。
- 地址格式 `<host-or-IPv4>[:port]`，例如 `registry.example.com:5000`；安装器里的仓库地址**不要**带 `http://` 或 `https://`。**仓库用 IPv6 时必须用域名。**
- 安装节点和所有拉平台镜像的集群节点，经过防火墙、代理和路由都能访问到仓库（见 Communication Matrix 的 Image Registry 部分）。
- 上传账号能创建或更新所需仓库路径并推送镜像；传给 `setup.sh` 的账号必须有拉取权限。两者可以是不同账号；给 `setup.sh` 认证时，用户名和密码要一起提供。
- 存储空间够放所有需要的 CPU 架构，以及为升级和节点恢复保留的版本。
- 保留（清理）策略不会删除已安装 ACP 版本、集群或 Extensions 仍在引用的镜像。

## 步骤

### 1. 下载三类安装包

**在哪执行**：能访问 Customer Portal 的机器，下载后拷到安装环境

需要下载三类包，**同一 ACP 版本、同一架构**：

1. ACP 4.5 **Core Package**（与目标架构匹配）
2. **ACP Common Aligned Extensions**
3. **ACP Common Agnostic Extensions**

方式 A：Violet CLI（推荐）。安装 **Violet v4.2.13 或更高版本**，用 `violet version` 确认版本，用 `violet ac login` 登录 Customer Portal。`<target-platform-version>` 填 Core Package 的确切 ACP Distribution Version（如 `v4.5.0`），`<arch>` 填 `amd64`、`arm64` 或 `hybrid`，与 Core Package 一致：

```bash
violet ac scenarios --arch=<arch> --platformVersion=<target-platform-version>
violet ac download-app --arch=<arch> --platformVersion=<target-platform-version> --scenario="ACP Common Aligned Extensions"
violet ac download-app --arch=<arch> --platformVersion=<target-platform-version> --scenario="ACP Common Agnostic Extensions"
```

方式 B：Customer Portal 页面。进入 **Marketplace > Batch Download > Install**，在 **Your ACP Version** 选 Core Package 版本，选对应 **Architecture**，在 **Scenarios** 勾选 **ACP Common Aligned Extensions** 和 **ACP Common Agnostic Extensions**，下载。

**✅ 通过标准**：
- `violet ac scenarios` 的列表里能看到两个 scenario，再下载
- 三类包版本相同、架构相同

**❌ 不通过**：scenario 列表里没有，先核对 `--platformVersion` 和 `--arch`；仍不行联系技术支持。

### 2. 解压 Core Package

**在哪执行**：非 Alauda OS 路径下，在 global 的**第一个控制平面节点**上执行（安装器也在这台机器上启动）。上传 payload 也可以直接在这里的 `installer/` 目录下做。

```shell
mkdir -p /root/cpaas-install
tar -xvf <path-to-core-package>/<core-package-file> -C /root/cpaas-install
cd /root/cpaas-install/installer || exit 1
```

`<path-to-core-package>/<core-package-file>` 是上传到这台机器上的 Core Package 文件路径。

**✅ 通过标准**：
- `/root/cpaas-install/installer/` 存在，下面有 `res/upload.sh`、`setup.sh` 和 `plugins/` 目录

**❌ 不通过**：先核对包的校验值、版本和架构；磁盘空间不足时按开工前的容量要求扩容后重试。

### 3. 把 Aligned Extensions 复制进 `plugins/`

**在哪执行**：同上节点

> ⚠️ 这一步原笔记漏了。不做的话上传的 payload 不完整，必需的 Aligned Extensions 会缺失。

每个 ACP Common Aligned Extensions 包执行一次：

```shell
cp <path-to-extension-package> /root/cpaas-install/installer/plugins/
```

确认目录内容：

```shell
ls -1 /root/cpaas-install/installer/plugins/
```

**✅ 通过标准**：
- ACP Common Aligned Extensions 的**全部**包都在 `plugins/` 里
- **没有** ACP Common Agnostic Extensions 的包（它们装完后用 Violet 发布，见 03 第 6 步）

**❌ 不通过**：缺包就补拷；误拷了 Agnostic 包就删掉。安装器只处理手工放进 `plugins/` 的包，不会从 Customer Portal 下载。

### 4. 设置仓库地址和上传凭据

**在哪执行**：同上节点，`/root/cpaas-install/installer/`

密码交互输入，不进 shell 历史：

```bash
{
  export REGISTRY_ADDRESS="<registry-address>"
  export REGISTRY_USERNAME="<registry-username>"
  read -rsp "Registry password: " REGISTRY_PASSWORD
  export REGISTRY_PASSWORD
  printf '\n'
}
```

仓库允许匿名 push 时，把 `REGISTRY_USERNAME` 和 `REGISTRY_PASSWORD` 都设为空值。

**✅ 通过标准**：
- `REGISTRY_ADDRESS` 是 `<host-or-IPv4>[:port]` 形式，不带协议头
- `REGISTRY_USERNAME` 是上传（push）账号

**❌ 不通过**：地址写错就重新执行本步。

### 5. 上传 payload

**在哪执行**：同上节点，`/root/cpaas-install/installer/`

```bash
bash res/upload.sh all \
  "$REGISTRY_ADDRESS" "$REGISTRY_USERNAME" "$REGISTRY_PASSWORD"

bash res/upload.sh necessary \
  "$REGISTRY_ADDRESS" "$REGISTRY_USERNAME" "$REGISTRY_PASSWORD"
```

**✅ 通过标准**：
- **两条命令都成功结束**

**❌ 不通过**：按下方「排障」表处理后重跑。

### 6. 在仓库侧确认

**在哪执行**：镜像仓库管理界面或 API

**✅ 通过标准**：
- 新上传的 repositories 和 manifests 都在
- 它们不会被保留策略立即清理

**❌ 不通过**：缺内容就回到第 3、5 步检查；清理策略会删的话先调整策略。

上传成功后，进入 [03-non-alauda-os.md](03-non-alauda-os.md)。

## 排障

| 现象 | 可能原因 | 处理 |
|---|---|---|
| `unauthorized` 或 `authentication required` | 上传凭据错误或没有 push 权限 | 核对 `res/upload.sh` 用的账号，确认它能推送到所需仓库路径 |
| `denied` 或创建仓库失败 | 上传账号不能创建或更新所需仓库路径 | 给账号授予所需仓库权限，重跑上传命令 |
| 报告找不到某个必需包 | Core Package 不完整、解压了错误的版本或架构，或必需的 Extension 包没拷进 `plugins/` | 核对包的校验值、版本、架构和 `plugins/` 内容后重试 |

## 官方文档

- Download：https://docs.alauda.io/container_platform/4.5/install/prepare/download.html
- Prepare an External Platform Image Registry：https://docs.alauda.io/container_platform/4.5/install/prepare/external-platform-image-registry.html
- Installing（解压与 `plugins/`）：https://docs.alauda.io/container_platform/4.5/install/non_alauda_os/installing.html

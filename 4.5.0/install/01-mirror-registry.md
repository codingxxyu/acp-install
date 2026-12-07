# 01 用 mirror-registry 搭建平台镜像仓库

用途：现场没有可用镜像仓库时，用 mirror-registry 搭一个小规模仓库，存放 ACP 平台镜像。

适用路径：Alauda OS 与非 Alauda OS 两条路径都适用；**已有组织提供的镜像仓库（如 Harbor）时跳过本文**，直接做 [02](02-upload-payload.md)。

返回：[README](README.md)

## 什么时候用

- 只在没有可用镜像仓库时使用。强烈建议使用组织提供的镜像仓库。
- ⚠️ mirror-registry 不能替代生产级、高可用的镜像仓库，不建议用于生产环境：它是单实例，宕机后调度到其他节点的 Pod 可能因拉不到镜像而起不来。
- 只能存放 ACP 平台镜像，不要放用户构建的内容（包括应用镜像）。
- 不建议多个集群共用一个 mirror-registry（形成单点故障）。多集群请用组织提供的生产级高可用仓库。

## 开工前

- [ ] 一台**不属于任何 ACP 集群**的机器（不要用任何 ACP 集群的节点）
- [ ] Linux，已安装 systemd 和 OpenSSL，能以 `root` 执行命令
- [ ] ≥ 4 vCPU，≥ 8 GB 内存
- [ ] 本地盘：存放数据目录的文件系统 ≥ 200 GB；建议用 LVM，便于以后扩容（多版本、多架构需要更多空间）
- [ ] 仓库端口（默认 `443`）能从安装节点和所有需要拉平台镜像的集群节点访问到
- [ ] 已从 Customer Portal 的 Core Package 下载页拿到与机器架构匹配的 `mirror-registry-<version>.<arch>.tar.gz`
- [ ] 已定好仓库用户名、密码（真实值只记在本地上下文文档）

> 安装会在机器上创建 `/opt/mirror-registry` 目录（二进制、配置、本地存储）和开机自启的 `mirror-registry` systemd 服务。安装脚本**不修改防火墙规则**，端口放通需自己处理。

## 步骤

### 1. 解压安装包

**在哪执行**：mirror-registry 机器，`root`

```bash
tar xzf mirror-registry-<version>.<arch>.tar.gz
cd mirror-registry-<version>.<arch>
```

文件名示例：`mirror-registry-v3.1.2-5.x86_64.tar.gz`。

**✅ 通过标准**：
- 当前目录下有 `mirror-registry` 可执行文件

**❌ 不通过**：确认下载的包与机器架构一致、文件完整，重新下载后再解压。

### 2. 创建凭据文件

**在哪执行**：mirror-registry 机器，`root`，安装包目录

```bash
{
  read -rp "Registry username: " USERNAME
  read -rsp "Registry password: " PASSWORD; printf '\n'
  (umask 077; printf '%s\n%s\n' "$USERNAME" "$PASSWORD" > /root/registry.auth)
  unset USERNAME PASSWORD
}
```

**✅ 通过标准**：
- `/root/registry.auth` 存在，第 1 行是用户名，第 2 行是密码
- 用户名不含空白字符和 `:`；密码不超过 72 字节

**❌ 不通过**：不满足上述字符或长度限制时，换用户名或密码后重新执行本步。安装完成后可以删除这个文件。

### 3. 安装（默认本地存储）

**在哪执行**：mirror-registry 机器，`root`，安装包目录

使用默认数据目录 `/opt/mirror-registry/data`，确认其所在文件系统 ≥ 200 GB 后执行：

```bash
./mirror-registry install --auth-file /root/registry.auth
```

要把数据放到独立数据盘，跳过本步，做第 4 步。

**✅ 通过标准**：
- 命令正常结束，无报错

**❌ 不通过**：看 `systemctl status mirror-registry` 和 `journalctl -u mirror-registry`（见文末「排障」）。

### 4. （可选）独立数据盘 + LVM + `--data-dir`

**在哪执行**：mirror-registry 机器，`root`

> ⚠️ 以下命令会**清空整块数据盘**，需要 `lvm2` 包。示例用空盘 `/dev/vdb`，并新建专用卷组 `vg_registry`（不复用系统盘的卷组，避免镜像数据占用根文件系统）。按现场替换设备名和挂载点，挂载点必须是可写路径。

4.1 创建逻辑卷并挂载：

```bash
pvcreate /dev/vdb
vgcreate vg_registry /dev/vdb
lvcreate -l 100%FREE -n lv_data vg_registry
mkfs.xfs /dev/vg_registry/lv_data
mkdir -p /cpaas/registry
echo "UUID=$(blkid -s UUID -o value /dev/vg_registry/lv_data) /cpaas/registry xfs defaults 0 0" >> /etc/fstab
systemctl daemon-reload
mount -a
df -h /cpaas/registry
```

4.2 用挂载点作为数据目录安装。下面示例同时把端口改成 `8443`（不改端口就去掉 `--listen` 行）：

```bash
./mirror-registry install \
  --auth-file /root/registry.auth \
  --data-dir /cpaas/registry \
  --listen 8443
```

以后扩容：加一块盘（例如 `/dev/vdc`）到卷组，再扩逻辑卷和文件系统：

```bash
pvcreate /dev/vdc
vgextend vg_registry /dev/vdc
lvextend -r -l +100%FREE /dev/vg_registry/lv_data
```

**✅ 通过标准**：
- `df` 输出显示逻辑卷挂载在 `/cpaas/registry`
- `/etc/fstab` 中有对应条目，重启后自动挂载
- `install` 命令正常结束

**❌ 不通过**：先确认设备名正确、`lvm2` 已安装；安装失败看 `journalctl -u mirror-registry`。

### 5. 验证

**在哪执行**：mirror-registry 机器

```bash
./mirror-registry status
curl -k -u <registry-username> https://localhost/v2/_catalog
```

改过端口时把端口加进 URL，例如 `https://localhost:8443/v2/_catalog`。

**✅ 通过标准**：
- `status` 显示服务正常
- 新仓库返回 `{"repositories":[]}`

**❌ 不通过**：看 `systemctl status mirror-registry` 和 `journalctl -u mirror-registry`。

### 6. 记录仓库地址，进入 02

- 仓库地址格式 `<host-or-IPv4>[:port]`（端口不是 `443` 时要带上），记为 `<registry-address>`。**仓库用 IPv6 时必须用域名。**
- 上传和安装时使用凭据文件里的用户名和密码。
- 继续 [02-upload-payload.md](02-upload-payload.md)。

> 如果镜像受存储层问题影响，可以重新上传平台镜像，或把 mirror-registry 重装到更稳定的存储上。

## 常用参数

以下参数用于 `install` 和 `upgrade`。默认值只对首次安装生效；再次 `install` 或 `upgrade` 时，未指定的参数保持现有配置。

| 参数 | 说明 | 默认值 |
|---|---|---|
| `--listen` | 监听端口（所有网卡的 IPv4 和 IPv6 地址）。不是 `443` 时，访问和填写仓库地址都要带端口 | `443` |
| `--auth-file` | 凭据文件路径，第 1 行用户名，第 2 行密码。首次安装必填 | 无 |
| `--tls-cert` | TLS 证书路径（含完整证书链），与 `--tls-key` 一起指定 | 自动生成自签名证书 |
| `--tls-key` | TLS 私钥路径，与 `--tls-cert` 一起指定 | 自动生成私钥 |
| `--regen-cert` | 重新生成自签名证书 | 保留现有证书 |
| `--storage` | 存储类型 `filesystem` 或 `s3`，安装后不能改 | `filesystem` |
| `--data-dir` | 本地存储的数据目录（绝对路径），不能与 `--storage s3` 同用 | `/opt/mirror-registry/data` |
| `--s3-*` | S3 相关参数（endpoint、region、bucket、凭据文件、根目录），本文不展开 | — |

## 更新 mirror-registry

⚠️ 更新时服务会重启，仓库短暂不可用。

解压新版本安装包，在其目录下执行：

```bash
./mirror-registry upgrade
```

未指定的参数保持现有配置。更新后服务不健康会自动回滚到上一版本。

## 更换证书

⚠️ 执行后服务会重启，仓库短暂不可用。

- 使用自有证书（两个参数一起给，私钥不能有密码保护）：

  ```bash
  ./mirror-registry install --tls-cert <full-chain-file> --tls-key <key-file>
  ```

- 机器 IP 或主机名变了，重新生成自签名证书：

  ```bash
  ./mirror-registry install --regen-cert
  ```

自动生成的证书覆盖：主机名、`localhost`、`127.0.0.1`、`::1`，以及生成时机器的全局 IP 地址，有效期 10 年。通过其他域名访问仓库时，请使用自有证书。

## 排障

mirror-registry 安装的是 `mirror-registry.service` systemd 服务。

```bash
systemctl status mirror-registry
journalctl -u mirror-registry
```

## 本文未覆盖

- 使用 S3 兼容对象存储部署（Deploy with S3-Compatible Object Storage）
- 为 Global 集群容灾部署 mirror-registry（主备两侧各一套，不同步数据，用专用域名切换）

见官方文档同一页。

## 官方文档

- Create an Image Registry with mirror-registry：https://docs.alauda.io/container_platform/4.5/install/prepare/mirror-registry.html
- Prepare an External Platform Image Registry：https://docs.alauda.io/container_platform/4.5/install/prepare/external-platform-image-registry.html

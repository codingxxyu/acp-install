# ACP 4.5.0 升级到 4.5.1（非 Alauda OS + 外部镜像仓库）

`<...>` 换成现场值。命令来自 ACP 4.5 官方升级文档：https://docs.alauda.io/container_platform/4.5/upgrade/overview.html

先升 global，再逐个升业务集群。升级不能回滚。

## 一、准备

除特别说明外，所有命令都在**执行机**上执行。执行机是一台不属于任何集群、能访问平台和镜像仓库的 Linux 机器。

### 1. 准备执行机

```bash
mkdir -p /root/cpaas-upgrade
tar -xvf <path-to-core-package>/<core-package-4.5.1-file> -C /root/cpaas-upgrade
cd /root/cpaas-upgrade/installer || exit 1
sudo cp res/amd64/ac /usr/local/bin/ac      # aarch64 执行机用 res/arm64/ac

unset KUBECONFIG
ac login https://<platform-address> --name <session>
ac config use-cluster global
ac whoami --show-server                     # 以 /kubernetes/global/ 结尾
```

执行机还需要装好 `kubectl` 和 Violet（v4.2.13 及以上）。

### 2. 查看各集群当前版本

```bash
ac -n cpaas-system get cvsh
ac -n cpaas-system get clusters.clusterregistry.k8s.io -o custom-columns='NAME:.metadata.name,KUBERNETES:.status.version'
```

### 3. 检查节点内核和 cgroup

在 global 和每个业务集群的**每个节点**上执行（内核要 ≥ 5.8，第二条要输出 `cgroup2fs`）：

```bash
uname -r
stat -fc %T /sys/fs/cgroup/
```

### 4. 检查 etcd 备份

最近一条记录要是 `Success`：

```bash
# global
ac config use-cluster global
ac get etcdbackupconfiguration etcd-backup-default \
  -o jsonpath='{range .status.records[*]}{.backupTimestamp}{"\t"}{.result}{"\n"}{end}'

# 每个业务集群
ac config use-cluster <cluster-name>
ac get etcdbackupconfiguration etcd-backup-default \
  -o jsonpath='{range .status.records[*]}{.backupTimestamp}{"\t"}{.result}{"\n"}{end}'
ac config use-cluster global
```

### 5. 下载已装扩展的 4.5.1 版本包

在执行机上导出已装扩展清单：

```bash
read -rsp "Platform password: " PLATFORM_PASSWORD; printf '\n'
violet list --platform-address "https://<platform-address>" \
  --platform-username "<platform-username>" --platform-password "${PLATFORM_PASSWORD}" \
  --output-file ./apps.yaml
unset PLATFORM_PASSWORD
```

把 `apps.yaml` 拷到能访问 Customer Portal 的机器上，下载扩展包，再把下载的包拷回执行机：

```bash
read -rsp "Customer Portal token: " AC_TOKEN; printf '\n'
violet ac login --access-token="${AC_TOKEN}" --ac-url=<customer-portal-url>
violet ac import-yaml --arch=<arch> --platformVersion=v4.5.1 --path=./apps.yaml --download=true
unset AC_TOKEN
```

### 6. 上传 Core 镜像到仓库

在 `/root/cpaas-upgrade/installer/` 下执行，两条都必须成功：

```bash
REGISTRY_ADDRESS="<registry-address>"
REGISTRY_USERNAME="<registry-username>"
read -rsp "Registry password: " REGISTRY_PASSWORD; printf '\n'
bash res/upload.sh all "$REGISTRY_ADDRESS" "$REGISTRY_USERNAME" "$REGISTRY_PASSWORD"
bash res/upload.sh necessary "$REGISTRY_ADDRESS" "$REGISTRY_USERNAME" "$REGISTRY_PASSWORD"
```

### 7. 推送扩展包

接着在同一个终端，推送第 5 步下载的包。集群插件推到 global；Operator 推到 global 和装了它的业务集群：

```bash
read -rsp "Platform password: " PLATFORM_PASSWORD; printf '\n'

# 集群插件
violet push <cluster-plugin-package>.tgz \
  --platform-address "https://<platform-address>" \
  --platform-username "<platform-username>" --platform-password "${PLATFORM_PASSWORD}" \
  --dest-repo "${REGISTRY_ADDRESS}" --username "${REGISTRY_USERNAME}" --password "${REGISTRY_PASSWORD}"

# Operator
violet push <operator-package>.tgz \
  --platform-address "https://<platform-address>" \
  --platform-username "<platform-username>" --platform-password "${PLATFORM_PASSWORD}" \
  --clusters "global,<cluster-name-1>,<cluster-name-2>" \
  --dest-repo "${REGISTRY_ADDRESS}" --username "${REGISTRY_USERNAME}" --password "${REGISTRY_PASSWORD}"

unset REGISTRY_USERNAME REGISTRY_PASSWORD PLATFORM_PASSWORD
```

### 8. 预检 global

在 `/root/cpaas-upgrade/installer/` 下执行。仓库账号密码必须已经 `unset`，否则预检会停：

```bash
ac config use-cluster global
unset REGISTRY_USERNAME REGISTRY_PASSWORD
ac get productmanifests
bash upgrade.sh --preflight       # Summary 为 Passed 或 PassedWithWarnings
```

`ac get productmanifests` 报 `the server doesn't have a resource type` 时，跳过这条预检，到第 10 步再做。

预检报 `ResourcePatchUpgradeable` 失败（原因 `UnexemptResourcePatches`，报错只列前 5 个）时，按下面的列表把 `EXEMPT` 为空的 ResourcePatch 逐个和技术支持核对，再打豁免注解（值写目标版本，不要用 `*`），然后重跑预检：

```bash
ac config use-cluster global
ac get resourcepatches \
  -o custom-columns='NAME:.metadata.name,EXEMPT:.metadata.annotations.config\.cpaas\.io/exempt-for-ver'
ac get resourcepatches <rp-name> -o yaml
ac annotate resourcepatches <rp-name> config.cpaas.io/exempt-for-ver=4.5.1 --overwrite
bash upgrade.sh --preflight
```

## 二、升级 global

在执行机的 `/root/cpaas-upgrade/installer/` 下执行。

### 9. 部署 CVO

```bash
ac config use-cluster global
ac whoami --show-server           # 以 /kubernetes/global/ 结尾
bash upgrade.sh --skip-sync-image
ac get productmanifest v4.5.1     # READY 为 True
```

### 10. 最终预检

```bash
bash upgrade.sh --preflight       # Summary 为 Passed 或 PassedWithWarnings
```

`ResourcePatchUpgradeable` 失败时，按第 8 步的命令打豁免注解后重跑。

### 11. 发起升级

```bash
ac adm upgrade
ac adm upgrade --cluster=global --to=4.5.1
```

### 12. 查看进度

反复执行，直到 `Current` 是 `4.5.1`、`Ready` 为 `True`：

```bash
ac adm upgrade status --cluster=global
```

### 13. 验证 global

```bash
ac adm upgrade status --cluster=global
ac get moduleinfo -l cpaas.io/cluster-name=global \
  -o custom-columns='MODULE:.metadata.labels.cpaas\.io/module-name,CURRENT:.status.version,TARGET:.spec.version,PHASE:.status.phase'
ac get clustermodule global -o jsonpath='{.status.base.deployStatus}{"\n"}'
ac version
ac get nodes
ac get pods --all-namespaces \
  | awk '{if ($4 != "Running" && $4 != "Completed")print}' \
  | awk -F'[/ ]+' '{if ($3 != $4)print}'
```

## 三、升级业务集群

global 升完后，每个业务集群做一遍第 14～17 步。可以同时发起多个集群的升级，平台会排队执行。

### 14. 预检业务集群

在 `/root/cpaas-upgrade/installer/` 下执行：

```bash
ac config use-cluster global
bash upgrade.sh --preflight --cluster=<cluster-name>    # Summary 为 Passed 或 PassedWithWarnings
```

`ResourcePatchUpgradeable` 失败时，在业务集群上打豁免注解，再回 global 重跑预检：

```bash
ac config use-cluster <cluster-name>
ac get resourcepatches \
  -o custom-columns='NAME:.metadata.name,EXEMPT:.metadata.annotations.config\.cpaas\.io/exempt-for-ver'
ac get resourcepatches <rp-name> -o yaml
ac annotate resourcepatches <rp-name> config.cpaas.io/exempt-for-ver=4.5.1 --overwrite
ac config use-cluster global
bash upgrade.sh --preflight --cluster=<cluster-name>
```

### 15. 发起升级

```bash
ac config use-cluster global
ac adm upgrade --cluster=<cluster-name>
ac adm upgrade --cluster=<cluster-name> --to=4.5.1
```

### 16. 查看进度

反复执行，直到 `Current` 是 `4.5.1`、`Ready` 为 `True`：

```bash
ac adm upgrade status --cluster=<cluster-name>
```

### 17. 验证业务集群

```bash
ac get moduleinfo -l cpaas.io/cluster-name=<cluster-name> \
  -o custom-columns='MODULE:.metadata.labels.cpaas\.io/module-name,CURRENT:.status.version,TARGET:.spec.version,PHASE:.status.phase'
ac get clustermodule <cluster-name> -o jsonpath='{.status.base.deployStatus}{"\n"}'

ac config use-cluster <cluster-name>
ac version
ac get nodes
ac get pods --all-namespaces \
  | awk '{if ($4 != "Running" && $4 != "Completed")print}' \
  | awk -F'[/ ]+' '{if ($3 != $4)print}'
ac config use-cluster global
```

## 四、升级 Agnostic 扩展

### 18. 按各扩展自己的文档升级

升级请求不包含 Agnostic 扩展（如 Alauda AI、Alauda DevOps），要按各自的升级文档单独升级。

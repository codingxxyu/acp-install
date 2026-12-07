# ACP 4.5.0 安装步骤（非 Alauda OS + mirror-registry）

`<...>` 换成现场值。命令来自 ACP 4.5 官方文档：https://docs.alauda.io/container_platform/4.5/install/overview.html

## 一、搭镜像仓库

在一台**不属于任何 ACP 集群**的 Linux 机器上，以 root 执行。

### 1. 解压

```bash
tar xzf mirror-registry-<version>.<arch>.tar.gz
cd mirror-registry-<version>.<arch>
```

### 2. 生成凭据文件

```bash
{
  read -rp "Registry username: " USERNAME
  read -rsp "Registry password: " PASSWORD; printf '\n'
  (umask 077; printf '%s\n%s\n' "$USERNAME" "$PASSWORD" > /root/registry.auth)
  unset USERNAME PASSWORD
}
```

### 3. 安装

```bash
./mirror-registry install --auth-file /root/registry.auth
```

### 4. 验证

```bash
./mirror-registry status
curl -k -u <registry-username> https://localhost/v2/_catalog    # 新仓库返回 {"repositories":[]}
```

## 二、部署平台

### 5. 解压 Core Package

在 global 的**第一个控制平面节点**上执行（安装器在这台机器上运行）：

```bash
mkdir -p /root/cpaas-install
tar -xvf <path-to-core-package>/<core-package-file> -C /root/cpaas-install
cd /root/cpaas-install/installer || exit 1
```

### 6. 节点预处理

把 `/root/cpaas-install/installer/res/init.sh` 拷到 global 的**每个节点**上，以 root 执行：

```bash
bash init.sh
```

### 7. 复制 Aligned 扩展包到 plugins/

ACP Common Aligned Extensions 的每个包复制一次（Agnostic 扩展包不要放进来）：

```bash
cp <path-to-extension-package> /root/cpaas-install/installer/plugins/
ls -1 /root/cpaas-install/installer/plugins/
```

### 8. 上传镜像到仓库

在 `/root/cpaas-install/installer/` 下执行，两条 `upload.sh` 都必须成功：

```bash
{
  export REGISTRY_ADDRESS="<registry-address>"
  export REGISTRY_USERNAME="<registry-username>"
  read -rsp "Registry password: " REGISTRY_PASSWORD
  export REGISTRY_PASSWORD
  printf '\n'
}

bash res/upload.sh all \
  "$REGISTRY_ADDRESS" "$REGISTRY_USERNAME" "$REGISTRY_PASSWORD"

bash res/upload.sh necessary \
  "$REGISTRY_ADDRESS" "$REGISTRY_USERNAME" "$REGISTRY_PASSWORD"
```

### 9. 启动安装器

接着在同一个终端执行：

```bash
bash setup.sh \
  --registry "$REGISTRY_ADDRESS" \
  --username "$REGISTRY_USERNAME" \
  --password "$REGISTRY_PASSWORD"

unset REGISTRY_PASSWORD
```

### 10. 在 Web UI 填参数并安装

约 5 分钟后，用浏览器打开终端输出的安装器地址，填写参数后提交安装。

### 11. 验证

安装完成后，在控制平面节点上执行：

```bash
kubectl get nodes
kubectl get clustermodule global -o jsonpath='{.status.base.deployStatus}{" "}{.status.base.runningStatus}{"\n"}'    # 输出 Completed Healthy
kubectl get apprelease -A
kubectl get pod --all-namespaces | awk '{if ($4 != "Running" && $4 != "Completed")print}' | awk -F'[/ ]+' '{if ($3 != $4)print}'
```

### 12. 发布 Common Extensions

在有 Violet（v4.2.13 及以上）和 `plugins/` 目录的机器上执行：

```bash
read -rsp "Platform token: " PLATFORM_TOKEN; printf '\n'
violet push /root/cpaas-install/installer/plugins/ --platform-address "https://<platform-address>" --platform-token "${PLATFORM_TOKEN}" --skip-push

REGISTRY_ADDRESS="<registry-address>"
REGISTRY_USERNAME="<registry-username>"
read -rsp "Registry password: " REGISTRY_PASSWORD; printf '\n'
violet push <agnostic-packages-dir> --platform-address "https://<platform-address>" --platform-token "${PLATFORM_TOKEN}" \
  --dest-repo "${REGISTRY_ADDRESS}" --username "${REGISTRY_USERNAME}" --password "${REGISTRY_PASSWORD}"
unset PLATFORM_TOKEN REGISTRY_PASSWORD
```

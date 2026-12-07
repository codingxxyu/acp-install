# ACP 部署与升级

按 ACP 版本维护 Alauda Container Platform（ACP）的安装和升级材料。

## 目录结构

```text
acp-install/
├── README.md            # 本文件：项目索引与约定
├── 4.5.0/
│   ├── install/         # 全新安装 4.5.0
│   └── upgrade/         # 从上一版本升级到 4.5.0
├── 4.5.1/
│   ├── install/         # 全新安装 4.5.1
│   └── upgrade/         # 从 4.5.0 升级到 4.5.1
└── 4.6.0/
    ├── install/         # 全新安装 4.6.0
    └── upgrade/         # 从上一版本升级到 4.6.0
```

## 版本索引

| 版本 | install | upgrade | 官方文档 |
|---|---|---|---|
| 4.5.0 | [非 Alauda OS + mirror-registry](4.5.0/install/README.md)；Alauda OS 路线待补 | 待补 | https://docs.alauda.io/container_platform/4.5/install/overview.html |
| 4.5.1 | 待补 | [4.5.0 → 4.5.1，非 Alauda OS + 外部仓库](4.5.1/upgrade/README.md) | https://docs.alauda.io/container_platform/4.5/upgrade/overview.html |
| 4.6.0 | 待补 | 待补 | 待补（发布后填写） |

## 约定

- **一个 ACP 版本一个目录**，目录名用完整版本号（如 `4.5.0`）。新版本发布时新建同级目录，旧版本目录保留不删。
- **`install/`**：在该版本上全新安装的材料（global 集群、业务集群等）。
- **`upgrade/`**：**升级到该版本**的材料，例如 `4.6.0/upgrade/` 写从 4.5.x 升到 4.6.0。文档开头注明支持的起始版本。
- `install/`、`upgrade/` 内部按需再分子目录（如 provider、`arm/`、`x86/`），目录名统一小写。
- 空目录用 `.gitkeep` 占位，放进真实文件后删掉。
- 所有版本号、字段、命令以该版本的官方文档为准；拿不到确切值的用 `<...>` 占位，并注明去哪查。
- 密码、registry 凭据、kubeconfig、私钥不得提交。

## 文档写法

- 只写编号步骤和命令（1、2、3……），每步一句话说明在哪台机器上执行，不写检查清单、确认项和大段说明。
- 现场值用 `<...>` 占位，密码用 `read -rsp` 交互输入，用完 `unset`。
- 命令以官方文档的写法为准，文档开头附官方文档链接。

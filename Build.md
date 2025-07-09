# GitHub Action 构建
Fork 该仓库，并使用 Action 中的 `Build ISO` 进行构建
# 本地构建
## 前置要求

- 启用了 nix flakes 功能
- 配置了[ direnv ](https://github.com/nix-community/nix-direnv) 或使用 `nix develop` 命令进入开发环境

## 构建 ISO 镜像

```bash
# 启用 direnv
direnv allow
# 构建
just build
```

构建完成后，ISO 镜像文件将位于 `result/iso/` 目录下。
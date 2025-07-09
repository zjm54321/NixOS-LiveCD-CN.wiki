# NixOS-LiveCD-CN

这是一个基于 [NixOS Gnome 安装镜像](https://github.com/NixOS/nixpkgs/blob/master/nixos/modules/installer/cd-dvd/installation-cd-graphical-gnome.nix) 的自定义 Live CD 镜像项目，并为中国用户优化配置。

***


# 项目背景

这个 LiveCD 是我为了解决在新设备上不能直接部署我的现有配置，而必须创建一个最小系统配置，然后才能远程部署所解决的。

它解决了如下问题：
- 我所在的地区无法直连 GitHub 与 cache
- 我的 [nix-config](https://github.com/zjm54321/nix-config) 里有私人仓库，需要 SSH & GPG 密钥才能访问


# 镜像特点
   - 中文本地化
   - 集成 Clash Verge Rev 代理客户端
   - 支持 GPG 智能卡
   - 启用 Nix Flakes 支持

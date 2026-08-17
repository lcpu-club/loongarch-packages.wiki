Welcome to the Arch Linux for Loong64 wiki!/ 欢迎来到 Arch Linux for Loong64 百科

<div align="center">

|<img height="256px" weight="341px" alt="archlinux-for-loong64" src="https://github.com/user-attachments/assets/e564676e-b212-43b3-b4d3-54ac21ec7077" />|
|:---:|
|Arch Linux for Loong64|
|<img src="https://github.com/user-attachments/assets/0cd5242b-b864-4772-8305-e0d2e062bc75" height="256px" weight="256px" alt="Logo"> |
|北京大学学生 Linux 俱乐部龙架构生态维护团队|

</div>

* 本项目除“Arch Linux for Loong64”外，也使用“Loong Arch Linux”这一名称
* 向大语言模型询问这个项目: [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/lcpu-club/loongarch-packages)
* [（可选）在 x86 下参与开发构建的环境配置](https://github.com/lcpu-club/loongarch-packages/wiki/%E5%9C%A8x86%E8%AE%BE%E5%A4%87%E4%B8%8A%E8%B7%A8%E6%9E%B6%E6%9E%84%E6%9E%84%E5%BB%BA%E9%BE%99%E8%8A%AF%E7%9A%84Arch-Linux%E8%BD%AF%E4%BB%B6%E5%8C%85)
* [Arch Linux for Loong64移植工作流程](https://github.com/lcpu-club/loongarch-packages/wiki/%E9%BE%99%E8%8A%AF%E7%9A%84Arch-Linux%E7%A7%BB%E6%A4%8D%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A8%8B-%E2%80%90-Loong-Arch-Linux%E8%BD%AF%E4%BB%B6%E5%8C%85%E5%BC%80%E5%8F%91%E8%80%85%E7%BB%B4%E6%8A%A4%E5%B7%A5%E5%85%B7%E8%AE%BE%E8%AE%A1)

## 人员 / People

### 负责人 / Leaders

- [Pluto](https://github.com/setarcos): 指导教师，项目负责人 / Instructor, Project Leader
- [wszqkzqk](https://github.com/wszqkzqk): 社区负责人 / Community Leader

### 支持人员 / Support Staffs

- [HenryYan](https://github.com/starsaway): 支持人员，ISO 维护者 / Support Staff, ISO Maintainer

### 贡献者 / Contributors

[![Contributors List](https://contrib.rocks/image?repo=lcpu-club/loongarch-packages)](https://github.com/lcpu-club/loongarch-packages/graphs/contributors)

## 贡献指南 / Contributing

如果你是第一次贡献这个项目，可以首先阅读：

* [开始项目贡献和社区交流前必要学习的概念](https://github.com/lcpu-club/loongarch-packages/wiki/Essential-Concepts-to-Learn-Before-Contributing)
* [Arch Linux for Loong64移植工作流程](https://github.com/lcpu-club/loongarch-packages/wiki/%E9%BE%99%E8%8A%AF%E7%9A%84Arch-Linux%E7%A7%BB%E6%A4%8D%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A8%8B-%E2%80%90-Loong-Arch-Linux%E8%BD%AF%E4%BB%B6%E5%8C%85%E5%BC%80%E5%8F%91%E8%80%85%E7%BB%B4%E6%8A%A4%E5%B7%A5%E5%85%B7%E8%AE%BE%E8%AE%A1)

掌握以上内容后，如果在构建或者修复过程中遇到问题，可以进一步查阅：

* [参与移植工作的注意事项、工作指引及FAQ](https://github.com/lcpu-club/loongarch-packages/wiki/%E5%8F%82%E4%B8%8E%E7%A7%BB%E6%A4%8D%E5%B7%A5%E4%BD%9C%E7%9A%84%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9%E3%80%81%E5%B7%A5%E4%BD%9C%E6%8C%87%E5%BC%95%E5%8F%8AFAQ)
* [利用本地仓库实现有依赖关系的软件包的顺序构建 ‐ Arch Linux for Loong64下要求同步升级的软件包的构建方法](https://github.com/lcpu-club/loongarch-packages/wiki/%E5%88%A9%E7%94%A8%E6%9C%AC%E5%9C%B0%E4%BB%93%E5%BA%93%E5%AE%9E%E7%8E%B0%E6%9C%89%E4%BE%9D%E8%B5%96%E5%85%B3%E7%B3%BB%E7%9A%84%E8%BD%AF%E4%BB%B6%E5%8C%85%E7%9A%84%E9%A1%BA%E5%BA%8F%E6%9E%84%E5%BB%BA-%E2%80%90-Loong-Arch-Linux%E4%B8%8B%E8%A6%81%E6%B1%82%E5%90%8C%E6%AD%A5%E5%8D%87%E7%BA%A7%E7%9A%84%E8%BD%AF%E4%BB%B6%E5%8C%85%E7%9A%84%E6%9E%84%E5%BB%BA%E6%96%B9%E6%B3%95)
* [软件自举构建(Bootstrap)基础指引](https://github.com/lcpu-club/loongarch-packages/wiki/%E8%BD%AF%E4%BB%B6%E8%87%AA%E4%B8%BE%E6%9E%84%E5%BB%BA(Bootstrap)%E5%9F%BA%E7%A1%80%E6%8C%87%E5%BC%95)

如果已经对项目**有一定的了解**，但是**不知道从什么任务着手**，可以查看：

* [软件包状态页](https://loongarchlinux.lcpu.dev/status)：可以在状态页中查找构建失败的软件包，并根据其日志尝试修复
  * 可以设置`Filter Fails`过滤构建失败的软件包及其构建出错的阶段
* [loongshot仓库的compare86.py脚本](https://github.com/lcpu-club/loongshot)：位于仓库的`scripts/compare86.py`，用于对比x86上游与我们的移植的版本
  * 可以使用`compare86.py -SB`获取我们的移植中的叶子（leaf）包，即依赖关系已经满足但仓库中尚未存在的包，并尝试修复

如果遇到有关项目的问题，也可以向大语言模型询问这个项目: [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/lcpu-club/loongarch-packages)

## 项目地址 / Repository
https://github.com/lcpu-club/loongarch-packages

## 签名密钥 / GPG Keyring

[archlinux-lcpu-keyring](https://github.com/lcpu-club/archlinux-lcpu-keyring)

## 镜像站 / Mirrors

- 中国 / China
    - [武昌首义学院镜像站](https://mirrors.wsyu.edu.cn/loongarch/archlinux/)
    - [北京大学开源镜像站](https://mirrors.pku.edu.cn/loongarch-lcpu/archlinux/)
    - [NJU Mirror](https://mirrors.nju.edu.cn/loongarch/archlinux/)
    - [ISCAS 开源镜像站](https://mirror.iscas.ac.cn/loongarch/archlinux/)
    - [北京大学学生 Linux 俱乐部](https://loongarchlinux.lcpu.dev/loongarch/archlinux/)

## 移植状态 / Porting Status

* [Package Status](https://loongarchlinux.lcpu.dev/status)
* [Comparison of coverage with other ports](https://archriscv.felixc.at/.status/compare.html)

### 索引页 / Index Page

* [Arch Linux for Loong64](https://loongarchlinux.lcpu.dev/)

## 讨论与反馈

* [Issues](https://github.com/lcpu-club/loongarch-packages/issues)
* [Discussions](https://github.com/lcpu-club/loongarch-packages/discussions)
* [论坛/BBS](https://www.loongbbs.cn/t/arch-linux)

## 授权协议

如无特殊说明，本 Wiki 中的文档均采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en) 协议发布。

本 Wiki 中的文档大量来自于 [wszqkzqk 的博客](https://wszqkzqk.github.io/)，该博客默认以 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.en) 协议发布。本文档已获得 [wszqkzqk](https://github.com/wszqkzqk) 授权承诺：博客网站中有关 Arch Linux for Loong64 (Loong Arch Linux) 打包的所有内容（即含有 `LoongArchLinux` 标签的博客文章）均可授权本 Wiki 以 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en) 协议发布。
# 酷狗音乐ubuntu版
## Kugou Music Wine for Ubuntu

> 非官方社区项目。本项目与酷狗音乐及广州酷狗计算机科技有限公司无隶属、授权或背书关系。

通过 Wine 在 Ubuntu amd64 上运行酷狗音乐官方 Windows 客户端。

本仓库不包含或再分发酷狗官方安装器、客户端程序、用户账号数据、Cookie、歌曲或缓存。首次设置时由用户自行从酷狗官方下载客户端。

## 文档

- [完整安装与适配原理](酷狗音乐ubuntu化步骤%20%20KUGOU_UBUNTU_PORTING_GUIDE.zh-CN.md)
- [免责声明](DISCLAIMER.md)

## 下载

请从 [Releases](../../releases) 下载 `.deb` 安装包和 SHA-256 校验文件。

## 安装

```bash
sha256sum -c kugou-music-wine_20.1.41-1_amd64.deb.sha256
sudo apt install ./kugou-music-wine_20.1.41-1_amd64.deb

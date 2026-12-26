# 如何贡献

CapivaraOS 是一个开源项目，欢迎各种形式的帮助。

## 文档

本文档托管在 [capivaraos-docs](https://github.com/capivaraos/capivaraos-docs) 仓库中。要提出修复建议或添加新页面：

1. Fork 该仓库
2. 在 `docs/zh-CN/` 目录下编辑或创建 Markdown 文件
3. 提交 Pull Request

## 本地预览

如果你想在本地预览文档修改效果，可以通过以下方式运行本地服务：

**方式一：使用 `uv`（推荐，快速）**

```bash
uvx --with mkdocs-material mkdocs serve
```

**方式二：使用虚拟环境 + `pip`**

如果你没有安装 `uv`，可以使用 Python 虚拟环境：

```bash
python -m venv venv
source venv/bin/activate  # Windows 用户请使用 venv\Scripts\activate
pip install mkdocs-material
mkdocs serve
```

启动后，在浏览器中打开 `http://127.0.0.1:8000` 即可预览。

## 测试

下载 ISO 镜像，在真实机器或虚拟机上安装，并报告你的发现。你可以在 [论坛](https://capivaraos.discourse.group/) 上报告问题，或者在 GitHub 上提交 issue。

## 评价

在 [SourceForge](https://sourceforge.net/projects/capivaraos/) 上发表评价，有助于其他用户发现该项目，并提高社区工作的知名度。

## 社交媒体

分享、评论、展示你的配置。在 [Instagram](https://www.instagram.com/capivaraos/)、[X](https://x.com/CapivaraOS) 和 [YouTube](https://www.youtube.com/@Capivara-OS) 上找到我们。
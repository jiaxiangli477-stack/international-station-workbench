# 国际站工具包

本目录按用途保存原始分发压缩包和独立的通用 Skill 版本。下载后可按各包自己的说明使用；压缩包上仓库不代表已经安装、配置或验证可运行。

| 分类 | 工具包 | 状态 |
| --- | --- | --- |
| 商品视觉 | 视觉工具包 `b2b-image-skill-standalone.zip` | **已移出仓库**（67.2 MB） |
| 商品上架 | 上品助手 v9.2.38 Windows 版 `.rar` | **已移出仓库**（37.2 MB） |
| 询盘分析 | [询盘分析工具包](03-inquiry-analysis/alibaba-inquiry-dossier-share%282%29.zip) | 在库（134 KB） |
| 通用上品与商品视觉 | [最新版、使用说明与源码](05-general-listing-visuals/) | 在库 |
| 经营看板 | [经营看板工具包](04-growth-dashboard/alibaba-growth-os-share-统一更新版-20261111.zip) | 在库（788 KB） |

工具包为独立资料，与本仓库 `workbench/` 的运行环境和依赖分别管理。使用前请阅读包内说明，核查平台权限、依赖和实际数据。

## 大文件为什么移出仓库

`b2b-image-skill-standalone.zip`（67.2 MB）与 `阿里上品助手-v9.2.38-Windows64-同事免安装.rar`（37.2 MB）曾直接提交进 git，把仓库体积撑到 **106 MB**，其中 99% 是这两个二进制包，11 次提交的历史里也没人再改动过它们。

现在这两个包已从全部历史中剥离（`git filter-repo --strip-blobs-bigger-than 30M`），仓库降到 **1.89 MB**，11 个 commit 全部保留，代码与文档的提交历史完整。

**这两个包仍在本地磁盘**，位于：

```
E:\破甲工作区\packages-archive\
  b2b-image-skill-standalone.zip                    67.2 MB
  阿里上品助手-v9.2.38-Windows64-同事免安装.rar        37.2 MB
```

需要分发时用 GitHub Releases 挂附件的方​式，不要重新提交进 git 工作树——每次修改都会在历史里再存一份完整副本。

## 引用这两个包的地方

`REPOSITORIES.md` 与 `SOURCE-MANIFEST.json` 中指向这两个包的路径已失效，按需改为 Releases 链接。

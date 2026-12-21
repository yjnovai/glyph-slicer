# 字域切片 GlyphSlicer

跨平台字体子集化桌面应用。拖入字体文件或文件夹，输入需要保留的字符集文本，一键生成仅含所需字符的精简字体（TTF / WOFF / WOFF2），输出永不覆盖源字体。

- 官网：https://yjnovai.github.io/glyph-slicer/
- 下载：[Releases](../../releases/latest)
- 反馈：yjnova@126.com

## 下载

安装包发布在 Releases，官网下载按钮始终指向最新版本。

| 平台 | 安装包 |
|---|---|
| Windows x64 | `glyph-slicer-desktop-<版本>.exe` |
| macOS（Apple 芯片） | `glyph-slicer-desktop-arm64-<版本>.dmg` |
| macOS（Intel） | `glyph-slicer-desktop-x64-<版本>.dmg` |

## 特性

- 批量子集化：单个字体、多个字体或整个文件夹（可递归子目录）
- 字符集可控：粘贴文本或导入 .txt，只保留出现过的字形
- 多格式输入：TTF / OTF / WOFF / WOFF2 / TTC（字体集合自动展开）
- 输出 TTF / WOFF / WOFF2，默认 WOFF2
- 并发处理（1–4）、保留相对目录结构、永不覆盖源字体

## 说明

本仓库为官网静态页与安装包发布仓库，应用源码不公开。

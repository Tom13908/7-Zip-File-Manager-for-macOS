**简体中文** | [English](README.md)

<div align="center">

<img src="images/icon.png" width="112" alt="7-Zip File Manager 图标">

# 7-Zip File Manager

**极简的原生外壳，装着官方 7-Zip 引擎，布局仍是熟悉的那一套。**
一个小巧的 AppKit 应用：浏览、解压、压缩、编辑归档；双面板，工具栏与功能键同 Windows 原版。

![macOS 13.0+](https://img.shields.io/badge/macOS-13.0%2B-black?logo=apple)
![Swift + AppKit](https://img.shields.io/badge/Swift-AppKit-F05138?logo=swift&logoColor=white)
![7-Zip 26.03](https://img.shields.io/badge/7--Zip-26.03-blue)
![Universal](https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-lightgrey)
![License: LGPL-2.1](https://img.shields.io/badge/license-LGPL--2.1-green)

<br>

<img src="images/main.png" width="820" alt="在项目文件夹中使用 7-Zip File Manager">

</div>

---

## 为什么选它

- **引擎就是官方 7-Zip。** 官方 26.03 的 `7zz` 内置在应用里。引擎能读的格式——7z、zip、rar、tar、gz、bz2、xz、zst、iso、dmg、cab、wim、deb、rpm 等——都走它。
- **布局不用重新学。** 工具栏、地址栏、双面板（`F9`）以及 `F2`–`F9` 功能键都与官方 Windows 版 7-Zip File Manager 一致，没有新的操作模型要记。
- **极简设计。** Swift + AppKit，不用 SwiftUI，无第三方依赖。一个 DMG、一个应用包，引擎就在里面，别的什么都不用装。
- **智能解压。** macOS 独有的命令：看归档顶层结构，决定是新建「归档名」文件夹装进去，还是直接解到当前目录。
- **融入 macOS。** 五项 Finder 服务、文件可拖进拖出、归档类型以备选身份注册——不会抢走你现在的默认程序。

## 功能

**浏览**

- 文件和归档在同一个列表里：进出目录或归档、按列排序、查看属性、重命名、删除、新建文件夹 / 文件、按掩码选择。
- 双面板（`F9`），可在两个面板间复制、移动。
- `.tar.gz` 等嵌套归档按一棵树打开。归档列包含大小、压缩后大小、CRC、算法与加密。
- 整包测试；CRC32/64、SHA-1/256/512、SHA3-256、BLAKE2sp 等校验值；文件比较；分割与合并。

**解压与压缩**

- 解压到当前文件夹、解压到…、智能解压；浏览归档时可单独解出条目。
- 创建 7z、zip、tar、xz、gzip、bzip2、wim 与校验值文件；参数包括压缩等级、方法、字典与单词大小、固实块、线程数、分卷大小、AES-256 与文件名加密。
- 覆盖提示（覆盖 / 跳过 / 改名）在三条解压命令里行为一致。

**macOS 集成**

- 五项 Finder 服务：智能解压、解压到当前文件夹、解压到…、使用 7-Zip 压缩…、校验归档。
- 把文件或文件夹拖到窗口即压缩，按住 `⌘` 拖入则复制；拖到归档面板则追加。
- 界面与 Finder 服务支持 11 种语言，跟随系统语言。

## 截图

| 双面板 | 归档内部 |
| ------ | -------- |
| ![双面板](images/two-panel.png) | ![归档内部](images/archive.png) |

![添加到压缩包](images/add-archive.png)

## 安装

1. 从 [Releases](https://github.com/Tom13908/7-Zip-File-Manager-for-macOS/releases) 下载最新的 DMG 并打开。
2. 把 **7-Zip File Manager** 拖进 **Applications**。
3. 打开一次应用。应用未经公证，首次启动会被 Gatekeeper 拦截：macOS 15 及以上打开 **系统设置 → 隐私与安全性**，点 **仍要打开**；macOS 13 / 14 右键点击应用图标并选 **打开**。同一次启动还会问一次是否将其设为归档的默认打开方式。
4. 在 **系统设置 → 键盘 → 键盘快捷键 → 服务 → 文件与文件夹** 中启用五项 Finder 服务。之后右键点击归档或文件即可看到。

引擎随应用分发（`Contents/Resources/7zz`），无需另行安装 7-Zip。

## 文档

- [使用说明](docs/USAGE.zh-CN.md) —— Finder 服务、智能解压规则、覆盖行为、启动位置、隐藏项、快捷键、卸载。
- [开发笔记](DEVELOPING.md) —— 源码结构、构建与自检脚本、自动化参数。

## 从源码构建

没有第三方依赖。构建需要 Xcode 命令行工具，打包脚本另外用到 Python 3。

```sh
git clone https://github.com/Tom13908/7-Zip-File-Manager-for-macOS.git
cd 7-Zip-File-Manager-for-macOS
scripts/fetch-source.sh     # 下载并校验 7-Zip 26.03 源码
scripts/build-engine.sh     # 编译 arm64 与 x86_64 的 7zz
scripts/build-app.sh        # 生成 build/7-Zip File Manager.app
scripts/build-dmg.sh        # 可选：打成 DMG
```

## 许可

GNU LGPL 2.1+（RAR 解压部分另带 unRAR restriction），与 7-Zip 本身相同。全文见 [LICENSE](LICENSE)；7-Zip 版权归 Igor Pavlov 所有。

界面图标、英文原文与各语言译文来自官方 7-Zip，引擎由官方 26.03 源码原样编译。应用代码、翻译与构建脚本由 DeepSeek-V4.1-Flash 生成。

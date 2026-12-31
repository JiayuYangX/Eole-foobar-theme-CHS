# Eole Foobar 主题 — HiDPI 简体中文版

Eole 是一款由社区维护的 [foobar2000](https://www.foobar2000.org) 主题，本仓库提供的是它的简体中文版本。主题需要 foobar2000 2.26 或更高版本，支持 32 位和 64 位版本，并同时支持 Columns UI（分栏用户界面，CUI）和 Default UI（默认用户界面，DUI）两种用户界面。安装时请参照[下方说明](#安装)。

## 汉化说明

本汉化版基于 [Eole-foobar-theme](https://github.com/Ottodix/Eole-foobar-theme) 的最新上游源码修改而来，替换了主题本体和[简介面板（Biography）](https://github.com/Wil-B/Biography)中的界面字符串，并随仓库附带了汉化版组件。

部分脚本依赖 foobar2000 的汉化菜单项才能正常工作，因此建议搭配 [Asion](https://www.cnblogs.com/asionwu) 的 foobar2000 汉化版使用；使用原版或其他汉化版本可能导致部分菜单命令及面板设置无法正常调用。

## 参与贡献

如果你具备一定的 JavaScript 知识，欢迎提出代码性能改进建议、报告问题或提交修复。你可以提交 issue、分享相关代码，或者发起 pull request。

## 预览

![预览图](https://raw.githubusercontent.com/Ottodix/Eole-foobar-theme/master/preview.png)

## 安装

1. 请先关闭 foobar2000。

2. 前往 [Releases](https://github.com/JiayuYangX/Eole-foobar-theme-CHS/releases) 下载与你的 foobar2000 位数和用户界面匹配的压缩包。文件名格式为 `Eole-foobar-theme-CHS_<版本>_<架构>_<界面>.zip`：
   - 架构：`x64` 对应 64 位 foobar2000，`x86` 对应 32 位 foobar2000。
   - 界面：`CUI` 对应 Columns UI（分栏用户界面），`DUI` 对应 Default UI（默认用户界面）。
   - 每个安装包只包含对应架构的组件和所选界面的预设文件。

3. 解压下载的压缩包，将对应的文件夹复制到 foobar2000 的配置目录（`themes` 和 `milkdrop2`，以及对应架构的组件文件夹）：
   - 64 位 foobar2000：`user-components-x64`
   - 32 位 foobar2000：`user-components`
   - 标准安装的配置目录位于 `%AppData%\foobar2000` 或 `%AppData%\foobar2000-v2`。
   - 便携版的配置目录为安装目录下的 `profile` 文件夹。

4. 启动 foobar2000，选择与安装包对应的用户界面；如果启动时没有出现选择提示，也可以稍后前往 `文件 > 参数选项 > 显示` 进行切换，并按提示重启 foobar2000：
   - `CUI` 安装包：选择“分栏用户界面”（Columns UI）。
   - `DUI` 安装包：选择“默认用户界面”（Default User Interface）。

5. 导入对应的界面预设：
   - **Columns UI（CUI）**：打开 `文件 > 参数选项 > 显示 > 分栏用户界面`，点击“导入”，然后选择文件 `[FOOBAR_PROFILE_DIRECTORY]\themes\eole\columnsUI_eole.fcl`。
   - **Default UI（DUI）**：打开 `文件 > 参数选项 > 显示 > 默认用户界面`，在“主题管理”中点击“导入主题”，然后选择文件 `[FOOBAR_PROFILE_DIRECTORY]\themes\eole\defaultUI_eole.fth`；如果询问要导入哪些部分，保持全选并确认。

## 可选设置

如果你希望进一步完善界面，可以更换系统托盘图标：点击左上角的 `Foobar` 按钮，进入 `文件 > 参数选项 > 显示 > 分栏用户界面`，打开“通知区域”选项卡，勾选“使用自定义图标”，再点击“选择图标...”，选择 `[FOOBAR_PROFILE_DIRECTORY]\themes\eole\img\systray icons\white\uniEC4F.ico`。也可以从该文件夹中另选其他图标。

到这里就全部完成了，接下来尽情享受音乐吧。

## 使用提示

- Eole 使用封面缓存。缓存是逐步建立的：每次显示封面时，如果它还没有存入缓存，就会被加入缓存。因此首次显示某张封面时会稍慢一些，以后再显示同一张封面就会快很多。缓存以 `%album artist%` 和 `%album%` 标签为依据。更新已有封面后，需要在 foobar2000 中手动刷新：在要刷新的封面上单击右键，选择“刷新此图像”。

- 媒体库浏览器面板有一个选项，可在启动时载入图片缓存中的全部封面。该选项默认开启，启用后浏览媒体库时无需等待封面加载。不过，所有封面都会载入内存，foobar2000 的内存占用也会相应增加。这项设置只有在图片缓存已经建立后才会真正发挥作用；图片缓存本身是逐步生成的，每次显示封面时，尚未存入缓存的封面会被加入缓存。

- 多数面板都有设置菜单，单击右键即可打开。也可以留意界面上的汉堡菜单（三个点）图标。如果你想自己动手修改某个面板，请先按住 `SHIFT` 再单击右键，然后点击“配置...”，即可查看相关脚本所在的具体文件。

## 致谢

- [eepytofu](https://github.com/eepytofu/)：64 位移植
- [NeroWolfe75](https://github.com/NeroWolfe75)：HiDPI 版本
- [dima-lur](https://github.com/dima-lur)：[JSplitter](https://github.com/dima-lur/jsplitter)
- [TheQwertiest](https://github.com/TheQwertiest)：Spider Monkey Panel 原版项目 [foo_spider_monkey_panel](https://github.com/TheQwertiest/foo_spider_monkey_panel)
- [marc2003](https://github.com/marc2k3)：原版 [foo_jscript_panel](https://github.com/marc2k3/foo_jscript_panel)
- [T.P. Wang](https://hydrogenaud.io/index.php?action=profile;u=44175)：原版 [WSH Panel Mod](https://code.google.com/archive/p/foo-wsh-panel-mod)
- [Br3tt aka Falstaff](https://www.deviantart.com/br3tt)：多数面板的原始代码
- [WilB](https://github.com/Wil-B)：[媒体库树面板](https://github.com/Wil-B/Library-Tree)和[简介面板](https://github.com/Wil-B/Biography)的原始代码

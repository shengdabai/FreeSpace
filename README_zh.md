# FreeSpace — 标签页会话管理

[English](README.md) · [MIT 许可证](LICENSE)

FreeSpace 是一款受 OneTab 启发的 Chrome 扩展。它把当前浏览器资料中的多个窗口保存成标签页列表，按站点或类别分组，并关闭符合条件的未固定标签页。你可以在历史会话中按标题、网址或关键词搜索，再打开单条链接或一组链接。

## 从源码安装

使用 [manifest.json](manifest.json) 指定的 Chrome 116 或更新版本。本仓库提供解压安装入口，没有链接到已核验的 Chrome 网上应用店页面或打包版。

```bash
git clone https://github.com/shengdabai/FreeSpace.git
cd FreeSpace
```

第一次请在单独的 Chrome 测试资料中安装。打开 `chrome://extensions/`，启用「开发者模式」，点「加载未打包的扩展程序」，选择包含 `manifest.json` 的目录。加载扩展不需要安装 npm 依赖或构建。参见 [Chrome 扩展文档](https://developer.chrome.com/docs/extensions/)。

当前清单只配置了 Chrome 后台 Service Worker，没有 Firefox 使用的后台脚本。清单中有 Gecko 字段，不代表这一版本能在 Firefox 中使用。参见 [MDN 后台脚本兼容性说明](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/background#browser_support)。

## 第一次整理

1. 在测试资料中打开几个可随手关闭的页面，其中一个固定、一个不固定。先保存正在编辑的内容。点击工具栏图标会开始整理该资料中的多个窗口，不限于当前窗口。如果 Chrome 分配了清单建议的快捷键，也可按 macOS 上的 `Cmd+Shift+M` 或其他系统上的 `Ctrl+Shift+M`。
2. 扩展会尝试识别可能含未保存内容的页面。如果出现确认通知，可取消、关闭通知或等它超时，标签会保持打开，但仍可能保存会话。正在播放音频的通知仅作提醒，不会阻止关闭。检测不完整，也不能判断每个表单是否真的已保存。
3. 进入关闭流程后，扩展先保存会话，再尝试关闭未固定标签页并打开面板。固定标签可以被记录，但不会被这次整理关闭。`chrome://` 等内部页面会跳过。写入会话失败时不会关闭标签页。

## 撤回、重新打开与存储

- **撤回**：最近一次整理记录产生后，可在五秒内点面板上的「撤回」。扩展只重开实际关闭的标签，并尽量回到原窗口和位置。原窗口不存在时，标签可能在其他窗口中打开。撤回记录只用于短时恢复，不是备份。
- **重新打开**：撤回过期后，仍可在面板选择历史会话，点击单条链接或「恢复此组」。这是按网址新开标签。固定标签或未关闭的页面可能被重复打开。两种恢复方式都不能恢复未保存表单、原标签页的浏览历史或页面运行状态。
- **本地存储**：会话的标题、网址和窗口分组保存在本地 IndexedDB。设置保存在扩展的本地存储中。当前没有会话导出或云同步。删除会话、清除扩展数据、卸载扩展或丢失浏览器资料，都可能丢掉唯一副本。重新打开网址或加载站点图标仍可能连接相应网站。

## 开发与验证

在仓库根目录使用 Node.js 22.12+（22.x）或 Node.js 24：

```bash
npm ci
npm test
```

[测试](tests/)用模拟接口核对分类、标题清理、面板渲染和「先保存、后关闭」流程，不代替实际 Chrome 权限、通知或恢复验收。

代码入口包括[后台任务](background.js)、[面板](dashboard/app.js)、[会话存储](lib/storage.js)和[撤回实现](lib/undo.js)。一般问题可发到 [GitHub Issues](https://github.com/shengdabai/FreeSpace/issues)，安全问题请参照 [SECURITY.md](SECURITY.md)。反馈时不要附上私人会话网址。

## 许可证

采用 [MIT 许可证](LICENSE)。

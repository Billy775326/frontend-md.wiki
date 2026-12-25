**Workspace navigation · 工作区导航** shows how an analyst can make room for a comparison without losing a filter or note. The three views below are states of the same fictional workspace.

[Home](https://github.com/Billy775326/frontend-md/wiki) · [Interaction patterns · 交互模式](https://github.com/Billy775326/frontend-md/blob/main/patterns/README.md) · [Decision record · 设计取舍](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/sidebar.md)

## Desktop · 桌面

The brand opens Monitoring. The chevrons change only the width of the navigation. Keep the toggle beside **Workspace** when expanded and centered above the icons when compact. Check the Atlas row and note in both views.

品牌入口回到监测页，双箭头只改变导航宽度。展开时开关归属工作区标题行，收起后仍在图标栏顶部。两图中的筛选、当前页与草稿应一致。

<details>
<summary><strong>Expanded · 展开　/　Compact · 收起</strong>　Select the images to expand or collapse<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/navigation-expanded.png" width="49%" align="top" alt="Expanded workspace with the toggle beside the heading and Atlas selected"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/navigation-compact.png" width="49%" align="top" alt="Compact workspace with an expand button and unchanged project note"></picture></summary>

**Expanded · 展开** · [Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/navigation-expanded.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/navigation-expanded.png" width="100%" alt="218 pixel navigation with the current monitoring page marked in blue"></picture>

**Compact · 收起** · [Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/navigation-compact.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/navigation-compact.png" width="100%" alt="72 pixel rail with the same filter and note"></picture>

</details>

## Small screens · 窄屏

Below 1056 CSS pixels the desktop control gives way to a temporary menu. Close it to return to the menu button. Choose a destination to move focus to the new heading. Widen the viewport to restore the previous desktop choice.

窄屏菜单用完即关。取消回入口，选择页面后聚焦新标题，返回桌面沿用原偏好。这里的断点来自示例布局，接入其他项目需按内容重新验证。

<details>
<summary><strong>Menu · 导航菜单</strong><br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/navigation-drawer.png" width="160" alt="Narrow menu over the monitoring page"></picture></summary>

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/navigation-drawer.png" width="320" alt="Modal navigation with keyboard focus on Close navigation"></picture>

[Open PNG](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/previews/navigation-drawer.png)

</details>

## Walkthrough · 操作流程

[Download the ZIP](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) and open `examples/navigation/index.html`. 下载解压后用浏览器打开该文件。

| Action · 操作 | Check · 核对 |
| --- | --- |
| Filter for Atlas and write a note · 搜索 Atlas 并填备注 | One row remains · 只剩一行 |
| Tab to the toggle and press Enter · 键盘切换 | Focus stays on the toggle and its name changes · 焦点保留，名称更新 |
| Narrow the window, open the menu and press Escape · 缩窄窗口再取消菜单 | The opener has focus · 焦点回到入口 |
| Widen the window and open Settings · 回到桌面并打开设置 | Icons only is selected · 仅图标已选中 |
| Choose Icons and labels and return to Monitoring · 改回图文并返回 | Atlas and the note remain · 筛选和备注仍在 |

Only the desktop preference is saved across reloads when browser storage is available. No task or note is sent to a service. 浏览器允许存储时只保存桌面显示偏好，备注和筛选仅在本次页面内保留。

## See also · 参见

[IBM · Compare batches](https://github.com/Billy775326/frontend-md/wiki/Example-ibm) · [Linear · Read successive plans](https://github.com/Billy775326/frontend-md/wiki/Example-linear-app) · [Anthropic · Read in context](https://github.com/Billy775326/frontend-md/wiki/Example-anthropic)

## References · 参考资料

[Design and alternatives](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/sidebar.md) · [Offline implementation](https://github.com/Billy775326/frontend-md/tree/main/examples/navigation) · [Browser checks](https://github.com/Billy775326/frontend-md/blob/main/tests/navigation.mjs)

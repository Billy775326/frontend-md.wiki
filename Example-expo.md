**Expo · 测试构建分发**

**Distribute a test build**　Derive a tester handoff from the active build. Always include platform and channel with the link to prevent cross-device mixups. 按平台生成测试交接信息，切换系统时同时更新构建号和下载地址。

[Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools)　·　[DESIGN.md](#user-content-design) · [DESIGN.md + UX.md](#user-content-design-ux) · [Walkthrough · 操作流程](#user-content-trial) · [Review · 设计评审](#user-content-review)

> **给参与者的任务**　测试员临时换成 Android 手机。把适用于新设备的内测信息整理好，核对构建号和链接。

<a name="example-expo"></a>

**Same action · 同一步操作**　`Android` → `Build A-28`

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design.png" width="49%" align="top" alt="Expo · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design-ux.png" width="49%" align="top" alt="Expo · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design.png" width="100%" align="top" alt="Expo · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/docs/gallery/expo-design-ux.png" width="100%" align="top" alt="Expo · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-example-expo)

</details>

Both pages use the same fictional data. 两版均由本项目实现，使用同一组虚构数据。

<a name="design"></a>

## DESIGN.md

> **Share a test build**
>
> Select the right test build for a teammate’s device.

**Base example · 基础示例**　`Android` → `Build A-28`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Beta 3.4
iOS
Android
Build A-28
preview.example/android/a28
Internal channel · Sample link
~~~

</details>

[DESIGN.md · 视觉规范](https://github.com/VoltAgent/awesome-design-md/blob/990a5dcc995de6690a4af28ad65c2cad0b2eb475/design-md/expo/DESIGN.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/expo-design.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/scenes/developer-tools.js#L22)

**Visual reference · 视觉参考**　Sky-blue gradients introduce a white surface with distinct ecosystem tiles.

<a name="design-ux"></a>

## DESIGN.md + UX.md

**体验目标**　白底按平台分组，扫码和链接共用当前版本与渠道，切换后同步更新。

**Same action · 同一步操作**　`Android` → `Build A-28`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Tester handoff
Android device
Internal channel
A-28 link verified
Beta 3.4
iOS
Android
Build A-28
preview.example/android/a28
Internal channel · Sample link
Prepare tester note
~~~

</details>

[UX.md · 体验设计与取舍](https://github.com/Billy775326/frontend-md/blob/main/ux/developer-tools/expo/UX.md) · [Image file · 仓库截图](https://github.com/Billy775326/frontend-md/blob/main/docs/gallery/expo-design-ux.png) · [Code · 示例代码](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/interactions/developer-tools.js#L35)

<a name="trial"></a>

## Walkthrough · 操作流程

**User journey · 用户旅程**　A tester preparing a device handoff needs the link to match the selected platform and internal channel.

[Offline guide](https://github.com/Billy775326/frontend-md/wiki/Getting-Started) · [离线指南](https://github.com/Billy775326/frontend-md/wiki/Getting-Started-zh-CN)　·　`index.html#expo`

Reset before each trial. Keep the steps within a trial together. Open **Release notes** and press Esc to verify the result is retained.

每轮开始前点 **Reset**，同一路径的步骤连续操作。打开 **Release notes**，按 Esc 返回，核对操作结果是否保留。

**试走路径**　先准备 iOS 测试信息，切到 Android，核对构建号和链接，再切回。

`Prepare tester note` → `Android` → `iOS`

[Journey code · 流程实现](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/routes/developer-tools.js#L23)

**Separate trial · 重置后另试**

**UX.md**　`Prepare tester note` → `Internal · iOS`　·　Undo / 返回　`Discard note`

<details>
<summary>Text version after the action · 查看操作结果（文字版）</summary>

~~~text
Beta 3.4
iOS
Android
Build I-12
preview.example/ios/i12
Internal channel · Sample link
Discard note
Internal · iOS · I-12
preview.example/ios/i12
~~~

</details>

<a name="review"></a>

## Review · 设计评审

**Control choice and limits · 控件与适用边界**　[Switching views · 同级视图切换](https://github.com/Billy775326/frontend-md/blob/main/patterns/navigation/tabs.md)　Keep the QR code and text link under one platform heading. A private build should reveal its access requirement before offering either route.

扫码与链接共用平台选择，私有构建先说明权限。

Group builds by platform, with version and channel beside each install target. Offer a text link alongside any scan code.

**Trade-off · 取舍**　One global install link hides platform differences.

**Check in your project · 项目验收**　Switch platform and confirm both the code and link resolve to the newly labeled build.

**Study prompt · 用户验证**　For a beta download include the distribution track. Compare what was shared with the device in hand.

These are proposed interactions with fictional data. 以上是设计提案，尚未通过真实用户测试验证效果。

## See also · 参见

[← Cursor](https://github.com/Billy775326/frontend-md/wiki/Example-cursor) · [Developer Tools & IDEs · 开发工具与 IDE](https://github.com/Billy775326/frontend-md/wiki/Gallery-developer-tools#user-content-example-expo) · [GitHub →](https://github.com/Billy775326/frontend-md/wiki/Example-github)

## References · 参考资料

[Profile and sources · 方案与来源](https://github.com/Billy775326/frontend-md/blob/main/profiles/developer-tools/expo.md) · [Page data · 页面数据](https://github.com/Billy775326/frontend-md/blob/main/examples/gallery/pages.js#L213) · [01. Information architecture](https://github.com/Billy775326/frontend-md/blob/main/UX.md#01-information-architecture)

[↑ Compare · 返回对照图](#user-content-example-expo)

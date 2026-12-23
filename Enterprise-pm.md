[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　

# PM / Redmine · Issue assignment · 问题状态与分派

> When can an issue be assigned to the current user?　什么时候可以把问题指派给自己？

[redmine/redmine · 71482a88](https://github.com/redmine/redmine/tree/71482a889ea6c7a120fd13b9c53026e156927c2e) · [File change · 文件变更 2026-12-10](https://github.com/redmine/redmine/commit/a929e35b0958a2ef4d4563d12f648bbaf4f9efb5) · [Project reference · 项目参考](https://github.com/redmine/redmine/tree/71482a889ea6c7a120fd13b9c53026e156927c2e)

**Reading order · 阅读顺序**　Read status restrictions separately from the assignee list.　分别查看状态变更约束与可分派人员。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design.png" width="49%" align="top" alt="Redmine · Issue assignment · 问题状态与分派 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-ux.png" width="49%" align="top" alt="Redmine · Issue assignment · 问题状态与分派 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design.png" width="100%" align="top" alt="Redmine · Issue assignment · 问题状态与分派 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/pm/design-ux.png" width="100%" align="top" alt="Redmine · Issue assignment · 问题状态与分派 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Status　状态变更

The form can show a selector, transition warning or read-only status.　表单按条件展示选择器、状态警告或只读文本。

[_attributes.html.erb · L5–19](https://github.com/redmine/redmine/blob/71482a889ea6c7a120fd13b9c53026e156927c2e/app/views/issues/_attributes.html.erb#L5-L19)　`allowed_statuses` `transition_warning` `status_id`

### Priority　优先级

Priority is required when its selector is rendered.　优先级选择器出现时必填。

[_attributes.html.erb · L21–23](https://github.com/redmine/redmine/blob/71482a889ea6c7a120fd13b9c53026e156927c2e/app/views/issues/_attributes.html.erb#L21-L23)　`safe_attribute` `priority_id` `required`

### Assignment　指派给我

The shortcut checks membership and current assignment.　快捷入口检查当前用户是否可分派及是否已是负责人。

[_attributes.html.erb · L25–32](https://github.com/redmine/redmine/blob/71482a889ea6c7a120fd13b9c53026e156927c2e/app/views/issues/_attributes.html.erb#L25-L32)　`assigned_to_id` `assignable_users` `User.current`

## UX proposals · 体验建议

**Status　状态变更**　Expose the transition reason without hovering.　无需悬停即可阅读状态变更限制。

**Priority　优先级**　Preserve the selection on status refresh.　刷新状态字段时保留已选优先级。

**Assignment　指派给我**　Show the selected owner when the shortcut disappears.　快捷入口消失时明确显示选中的负责人。

**Verify in source · 源码复核**　Locate both checks for the self-assignment link.　查明指派给我的两个条件。

**Scope · 边界**　No issue or assignment is changed.　未修改问题或分派关系。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pm/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pm/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pm/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/pm/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

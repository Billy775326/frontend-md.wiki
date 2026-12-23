[Enterprise · 企业应用](https://github.com/Billy775326/frontend-md/wiki/Enterprise)　[Compare · 同类案例　Keycloak · Role mappings · 直接与继承角色](https://github.com/Billy775326/frontend-md/wiki/Enterprise-admin)

# ADMIN / 芋道 Yudao · Department access · 角色部门数据范围

> What happens to selected departments outside custom scope?　切出自定义范围后，部门选择如何提交？

[yudaocode/yudao-ui-admin-vue3 · 96de5789](https://github.com/yudaocode/yudao-ui-admin-vue3/tree/96de5789c50a6d89b794f5cb4dde65a075467a67) · [File change · 文件变更 2026-12-22](https://github.com/yudaocode/yudao-ui-admin-vue3/commit/b4fe03de77de1383a86a965aeb2d7f37f81ae1e6) · [Project reference · 项目参考](https://github.com/yudaocode/yudao-ui-admin-vue3/tree/96de5789c50a6d89b794f5cb4dde65a075467a67)

**Reading order · 阅读顺序**　Read role identity and scope above the conditional department tree.　部门树上方保留角色标识与数据范围。

These images show our source reader. UX proposals have not been tested with participants. 对照图展示本项目的源码解读与 UX 建议，未采集产品运行截图、用户研究结果或业务记录。

<a name="pair"></a>

<details>
<summary><strong>DESIGN.md　/　DESIGN.md + UX.md</strong> · Expand or collapse · 点图展开或收起<br>
<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design.png" width="49%" align="top" alt="芋道 Yudao · Department access · 角色部门数据范围 · DESIGN.md"></picture> <picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux.png" width="49%" align="top" alt="芋道 Yudao · Department access · 角色部门数据范围 · DESIGN.md + UX.md"></picture></summary>

**DESIGN.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design.png" width="100%" align="top" alt="芋道 Yudao · Department access · 角色部门数据范围 · DESIGN.md"></picture>

**DESIGN.md + UX.md** · [Open PNG · 打开原图](https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux.png)

<picture><img src="https://raw.githubusercontent.com/Billy775326/frontend-md/main/enterprise/scope/design-ux.png" width="100%" align="top" alt="芋道 Yudao · Department access · 角色部门数据范围 · DESIGN.md + UX.md"></picture>

[↑ Back to thumbnails · 回到缩略图](#user-content-pair)

</details>

## Implementation · 现有实现

### Role　角色定位

The form shows role name, code and scope.　表单同时显示角色名称、标识与权限范围。

[data-permission-form.vue · L135–150](https://github.com/yudaocode/yudao-ui-admin-vue3/blob/96de5789c50a6d89b794f5cb4dde65a075467a67/src/views/system/role/modules/data-permission-form.vue#L135-L150)　`name` `code` `dataScope`

### Departments　部门树

Custom scope reveals separate select-all and expand controls.　自定义范围展示独立的全选和展开开关。

[data-permission-form.vue · L151–174](https://github.com/yudaocode/yudao-ui-admin-vue3/blob/96de5789c50a6d89b794f5cb4dde65a075467a67/src/views/system/role/modules/data-permission-form.vue#L151-L174)　`DEPT_CUSTOM` `treeNodeAll` `deptExpand`

### Submit　提交范围

Only custom scope collects checked IDs. Other scopes send an empty list.　仅自定义范围读取勾选标识，其他范围提交空列表。

[data-permission-form.vue · L55–81](https://github.com/yudaocode/yudao-ui-admin-vue3/blob/96de5789c50a6d89b794f5cb4dde65a075467a67/src/views/system/role/modules/data-permission-form.vue#L55-L81)　`dataScopeDeptIds` `getCheckedKeys` `assignRoleDataScope`

## UX proposals · 体验建议

**Role　角色定位**　Keep the role code visible while editing a long tree.　浏览长树时固定角色标识。

**Departments　部门树**　Separate expansion from selection and announce selection changes.　展开与全选拉开距离，播报选中变化。

**Submit　提交范围**　Warn before switching away from a populated custom selection.　切出已有勾选的自定义范围前说明提交影响。

**Verify in source · 源码复核**　Find the empty list initialization and missing-tree guard.　定位空列表初始化与部门树未挂载的处理。

**Scope · 边界**　Runtime data access remains a server decision.　实际数据访问由服务端判定。

[DESIGN.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scope/DESIGN.md) · [UX.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scope/UX.md) · [WORKFLOW.md](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scope/WORKFLOW.md) · [example.js](https://github.com/Billy775326/frontend-md/blob/main/enterprise/scope/example.js)

[Download ZIP · 下载仓库](https://github.com/Billy775326/frontend-md/archive/refs/heads/main.zip) → `enterprise/index.html`. Read offline in English or Chinese. Follow source links online. 解压后可离线切换中英文和阅读模式，同类案例可并排阅读，查看上游源码需要联网。

[Compare · 同类案例　Keycloak · Role mappings · 直接与继承角色](https://github.com/Billy775326/frontend-md/wiki/Enterprise-admin)

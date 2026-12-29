# 项目规则：ota_index

## 更新 ota-index.json 后自动公开发布

- 固定公开下载地址：https://senhom-tech.github.io/ota-index/ota-index.json
- 每当 ota-index.json 被修改/更新，默认自动发布，无需用户再次提醒。
- 发布载体：GitHub Pages（source: main 分支根目录，public，https 强制）。Pages 为仓库级设置，已启用；换电脑重新克隆后只需 push 即自动重建。

### 标准操作流程

1. 确认登录：`gh auth status`（需 senhom-tech 账号，具备 repo 权限；未登录执行 `gh auth login`）
2. 确认 Pages 已启用：`gh api repos/senhom-tech/ota-index/pages`
   - 若返回 404，则启用：`gh api -X POST repos/senhom-tech/ota-index/pages -f "source[branch]=main" -f "source[path]=/"`
3. 修改 ota-index.json 后提交并推送到 main
4. 可选手动触发构建：`gh api -X POST repos/senhom-tech/ota-index/pages/builds`
   查看状态：`gh api repos/senhom-tech/ota-index/pages/builds/latest --jq '.status'`（等到 `built`）
5. 验证公开可下载：HTTP 200、`Content-Type: application/json; charset=utf-8`、`Access-Control-Allow-Origin: *`
6. 向用户回报最终下载地址

### 备用地址
https://raw.githubusercontent.com/senhom-tech/ota-index/main/ota-index.json
（公开无需登录，但 Content-Type 为 text/plain）

### 约束
- 未经用户明确要求，不执行 commit/push 之外的破坏性 git 操作。
- 保持 ota-index.json 字段结构（version / updatedAt / items / app）不变，除非用户要求变更。

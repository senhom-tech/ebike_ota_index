# ebike_ota_index

OTA 升级索引（`ota-index.json`）发布仓库。

## 固定下载地址

```
https://github.com/senhom-tech/ebike_ota_index/releases/download/index/ota-index.json
```

- Release tag 固定为 `index`，标题「OTA Index」，附件固定命名 `ota-index.json`
- 无需登录即可下载，始终为最新内容
- 分发只走 Releases 附件；GitHub Pages 已停用，不再提供 `senhom-tech.github.io` 地址

## 标准操作流程

1. 确认登录：`gh auth status`（需 senhom-tech 账号，具备 repo 权限；未登录执行 `gh auth login`）
2. 修改仓库内的 `ota-index.json`（仓库内保留一份，作为可编辑源文件）
3. 提交并推送：

```powershell
git add ota-index.json
git commit -m "update ota-index"
git push
```

4. 覆盖发布到 Release：

```powershell
gh release upload index ota-index.json --clobber
```

   首次创建（release 尚不存在时执行一次）：

```powershell
gh release create index ota-index.json --title "OTA Index" --notes "OTA 索引"
```

5. 验证可下载：`curl.exe -sL -o NUL -w "%{http_code}" https://github.com/senhom-tech/ebike_ota_index/releases/download/index/ota-index.json`，返回 200 即可

## 客户端读取注意

- 该地址返回 302 跳转到 CDN，客户端必须允许跟随重定向
- 响应带 `Content-Disposition: attachment` 且 `Content-Type` 为 `application/json`/`application/octet-stream`，按字节读入后自行 JSON 解析，不要依赖 Content-Type
- CDN 有缓存，刚发布后短时间内可能仍拿到旧内容

## 字段约定

- `version`：索引结构版本
- `updatedAt`：最后更新时间
- `items[]`：固件升级表，`version`（当前版本）→ `latest`（目标版本）/ `url` / `size` / `md5` / `note`
- `app`：Android App 升级信息（`version`、`versionCode`、`url`、`size`、`md5`、`note`）

## 约束

- 未经用户明确要求，不执行 commit/push 之外的破坏性 git 操作。
- 保持 ota-index.json 字段结构（version / updatedAt / items / app）不变，除非用户要求变更。

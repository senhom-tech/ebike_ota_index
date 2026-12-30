# ebike_ota_index

OTA 升级索引（`ota-index.json`）发布仓库。仓库只对应**一个**部件：`ota-index.json`，下载地址永久不变；仓库内只保留本说明文件，索引文件不进仓库。

## 下载地址

固定链接（无需登录，始终为最新内容）：

```
https://github.com/senhom-tech/ebike_ota_index/releases/download/index/ota-index.json
```

- Release tag 固定为 `index`，标题「OTA Index」，附件固定命名 `ota-index.json`，地址不含版本号、永久有效
- 分发只走 Releases 附件，仓库内不存放 `ota-index.json`
- GitHub Pages 已停用，不提供 `senhom-tech.github.io` 地址

## 发布流程

1. 在本地修改 `ota-index.json`
2. 覆盖 Release 附件（发行版与 tag 不删除；发行版不存在时执行首次创建）：

```powershell
gh auth status                                                                   # 需 senhom-tech 账号且具备 repo 权限
gh release upload index ota-index.json --clobber                                 # 覆盖附件
gh release create index ota-index.json --title "OTA Index" --notes "OTA 索引"    # 仅首次
```

3. 验证：`curl.exe -sL -o NUL -w "%{http_code}" https://github.com/senhom-tech/ebike_ota_index/releases/download/index/ota-index.json`，返回 200 即可

## 客户端读取注意

- 该地址返回跳转到 CDN，客户端必须允许跟随重定向
- 响应带 `Content-Disposition: attachment`，`Content-Type` 不可靠，应按字节读入后自行 JSON 解析
- CDN 有缓存，刚发布后短时间内可能仍拿到旧内容

## 字段约定

- `version`：索引结构版本
- `updatedAt`：最后更新时间
- `items[]`：固件升级表，每个客户/每条固件线各占一个条目，`version`（当前版本）→ `latest`（目标版本）/ `url` / `size` / `md5` / `note`
- `app`：Android App 升级信息（`version`、`versionCode`、`url`、`size`、`md5`、`note`）
  - `app.url` 永远是 Android APK 仓库的固定链接，不带版本号：

```
https://github.com/senhom-tech/ebike_android_apk/releases/download/apk/RideLink.apk
```

  - 发布新 APK 时只覆盖 APK 仓库的 Release 附件，`app.url` 不需要改；只需同步 `version`、`versionCode`、`size`、`md5`

## 约束

- 仓库内只保留本 README，索引、安装包、固件等文件一律不进仓库，只通过 Releases 附件分发
- 修改索引时保持字段结构（version / updatedAt / items / app）不变；改完必须同步覆盖 Release 附件，否则客户端拿到的仍是旧内容
- 索引内所有 URL（`items[].url`、`app.url`）**必须使用 GitHub 链接**，不得出现 `gitee.com` 地址；Gitee 版索引同理只用 Gitee 链接
- 未经用户明确要求，不执行 commit/push 之外的破坏性 git 操作

## Gitee 用 OpenAPI 发布（可选，免网页手工）

Gitee 侧同样可以用 API 上传，需要账号 `senhom-tech` 的私人令牌（`projects` 权限，向项目负责人索取；生成入口 <https://gitee.com/profile/personal_access_tokens>）。

```powershell
$env:GITEE_TOKEN = "<私人令牌>"

# 1) 验证身份，应返回 login 为 senhom-tech
curl.exe -s "https://gitee.com/api/v5/user?access_token=$env:GITEE_TOKEN"

# 2) 查发行版数字 id
curl.exe -s "https://gitee.com/api/v5/repos/senhom-tech/ebike_ota_index/releases?access_token=$env:GITEE_TOKEN"

# 3) 首次创建发行版（tag 固定 index，默认分支 master）
curl.exe -s -X POST "https://gitee.com/api/v5/repos/senhom-tech/ebike_ota_index/releases" -F "access_token=$env:GITEE_TOKEN" -F "tag_name=index" -F "name=OTA Index" -F "target_commitish=master"

# 4) 列出该发行版附件，取附件 id（当前发行版 id 为 1546430）
curl.exe -s "https://gitee.com/api/v5/repos/senhom-tech/ebike_ota_index/releases/1546430/attach_files?access_token=$env:GITEE_TOKEN"

# 5) 覆盖发布＝先删旧附件（返回 204），再传同名文件（返回 201），顺序不能反
curl.exe -s -X DELETE "https://gitee.com/api/v5/repos/senhom-tech/ebike_ota_index/releases/1546430/attach_files/<附件id>?access_token=$env:GITEE_TOKEN"
curl.exe -s -X POST "https://gitee.com/api/v5/repos/senhom-tech/ebike_ota_index/releases/1546430/attach_files" -F "access_token=$env:GITEE_TOKEN" -F "file=@ota-index.json;filename=ota-index.json"
```

要点：

- 附件接口只认数字 `release_id`，把 tag 填进路径（如 `/releases/index/attach_files`）会返回 404/500
- 同名附件**不会覆盖**，会变成两个同名附件，固定地址可能取到新传的那个，所以覆盖发布必须「先删旧附件，再传同名文件」；这一步出错最容易把 GitHub 版索引传到 Gitee，导致固定地址返回跨平台链接
- 首次创建发行版时 Gitee 会自动附带 `index.zip` / `index.tar.gz` 源码包，属正常现象，不影响固定地址

## 镜像仓库

- GitHub：<https://github.com/senhom-tech/ebike_ota_index>
- Gitee：<https://gitee.com/senhom-tech/ebike_ota_index>

两个仓库规则一致，仅下载域名与上传方式不同（GitHub 用 `gh` 命令，Gitee 用网页发行版或上面的 OpenAPI 方式）。

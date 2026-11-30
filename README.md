# 发布包（用于给 StructureDump 提供 HTTPS 下载地址）

本目录三个文件就是全部需要上传的内容：

| 文件 | 用途 |
|---|---|
| `index.json` | 版本索引（mod 启动时拉这个，比对版本和 sha1） |
| `explorerscompass-zh_cn-v1.4.zip` | 汉化包本体（2427 键，pack_format 15） |
| `README.md` | 本说明 |

`index.json` 里的 `sha1` / `size` 已经按当前 zip 算好，换包后必须重新算，否则 mod 会判定校验失败。

---

## 方案 A：GitHub Pages（免费、自带 HTTPS、无需备案）

1. 打开 https://github.com/new
   - Repository name：`structuredump-pack`
   - 可见性：**Public**（私有仓库的 Pages 需要付费账号）
   - 勾选 Add a README，Create
2. 进入仓库 → `Add file` → `Upload files`，把 `index.json` 和 `explorerscompass-zh_cn-v1.4.zip` 拖进去 → Commit
3. `Settings` → 左侧 `Pages` → Source 选 `Deploy from a branch`，Branch 选 `main`、目录选 `/ (root)` → Save
4. 等 1–2 分钟，访问下面两个地址确认能打开：

```
https://<你的用户名>.github.io/structuredump-pack/index.json
https://<你的用户名>.github.io/structuredump-pack/explorerscompass-zh_cn-v1.4.zip
```

`index.json` 能直接在浏览器里看到 JSON 内容、zip 点了能下载，就说明地址可用。

**更新流程**：改包 → 重算 sha1 → 改 `index.json` 的 `version` / `sha1` / `size` / `file` → 上传新 zip 和新 `index.json`（旧 zip 可留可删）。

国内访问 `github.io` 偶尔慢，如果 mod 端需要，可用镜像前缀兜底：

```
https://ghproxy.net/https://<你的用户名>.github.io/structuredump-pack/index.json
```

---

## 方案 B：Gitee Pages

国内速度快，但需要**实名认证**，且 Pages 服务要手动申请开通、每次更新要手动点“更新部署”。步骤同 A，只是域名变成
`https://<用户名>.gitee.io/<仓库名>/index.json`。

---

## 方案 C：Cloudflare Pages（R2/Pages 免费额度）

需要 Cloudflare 账号，`Pages` → `Upload assets` 直接拖文件夹，得到的域名形如
`https://structuredump-pack.pages.dev/index.json`，全球速度都还行，但控制台是英文。

---

## 注意事项

- 这个包里含有第三方译者的成果（CLOTLIU 的 v3.4 修改版、Paxi 的 v3.1、以及你原来的 B 包），公开发布建议在仓库 README 里写清来源与致谢，避免版权争议；只想自己用的话，把仓库设 Private 后改用别的方式（例如 Gitee 私有 + Pages，或直接局域网静态服务）。
- GitHub Pages 只做静态文件托管，**不要**把 GitHub Token、账号密码之类写进仓库。
- 上传后如果 mod 报 `sha1 mismatch`，八成是 `index.json` 里的 sha1 没跟着新 zip 更新。

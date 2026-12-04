# 上线手册（后端 + 落地页 web/）

> 记录《奶蛙横跳》的三套环境、D1 结构和上线步骤。改环境或发布流程时同步更新这里。

## 一、三套环境

| 环境 | 小游戏 envVersion | API 域名 | Cloudflare Worker | D1 库 |
| --- | --- | --- | --- | --- |
| 本地 | develop | http://127.0.0.1:8788 | `wrangler dev`（web/ 目录） | `web/.wrangler/state`（本地文件） |
| 测试 | trial | https://dev.milkyfrog.vip | milkyfrog-web-staging | milk-frog-jump-staging |
| 线上 | release | https://milkyfrog.vip | milkyfrog-web | milk-frog-jump |

域名映射写在 `js/config/api.js` 的 `API_BASE_URL_BY_ENV_VERSION`，改完必须重新上传体验版/重新发版才生效。

当前状态（2026-10-31）：线上 `milkyfrog-web`（`https://milkyfrog.vip`，Workers 路由）与测试 `milkyfrog-web-staging`（`https://dev.milkyfrog.vip`，Custom Domain）均已部署到 Cloudflare 账号 `milkyfrog.vip`，两套 D1 已建表并各写入三个密钥；线上首页 200、排行榜返回空列表、无效 code 登录返回 401，测试环境同样通过。旧账号的 `milkyfrog-jump.toolsbox.vip`、`milkyfrog-jump-dev.toolsbox.vip` 及其 Worker、D1 已删除，旧域名不再解析。

## 二、接口与读行数

| 方法 路径 | 用途 | 鉴权 | 写库 |
| --- | --- | --- | --- |
| `POST /api/login` | `code` 换 7 天 token | 不需要 | 不写库（首次交分才建 players 行） |
| `POST /api/score` | 上报本局分数，只在破纪录时更新 | 需要 | 破纪录才写 1 行 |
| `GET /api/leaderboard` | 前 6 名 + 自己的名次 | 可选 | 不写 |

- `players_rank (best_score DESC, best_at ASC, openid ASC, nickname)` 同时覆盖榜单排序和名次统计；前 3 列顺序不能改，末尾的 
ickname` 让 6 条榜单只读索引、不回表。
- 名次不扫全表：`score_stats` 用单行 JSON 存「分数 → 人数」直方图，查询只读这 1 行；每次破纪录也只写这 1 行，不按分桶逐行写。
- 登录 token 是 HMAC 签名，不建会话表；客户端缓存 7 天，过期 401 自动重登一次。
- 昵称是 openid 的 SHA-256 前 8 位（`奶蛙xxxxxxxx`），不展示 openid 原文。
- 榜单固定 6 条，和游戏面板行数一致；不要在客户端传 `limit`。
- 客户端只在本局超过本地最高分时上报，服务端确认成功后才更新本地最高分；上报失败时本地不变，下一局超过最高分还能再试。`POST /api/score` 破纪录时用 `RETURNING` 直接带回新分，不再回查（省 1 行读）；只有没写成功（分数没变高）才回查一次。
- 已经在前 6 名时直接用榜单项当「我」，不再跑名次查询；只有 7 名以后才读直方图。
- 客户端每次开榜都请求最新数据，不在本地缓存榜单；每次请求 URL 带时间戳，避开微信和 CDN 的旧响应。

## 三、首次建库

```powershell
cd D:\giteeContent\deep-sea-dash-of-the-milk-frog\web

# 线上库
npx wrangler d1 execute milk-frog-jump --remote --file=db/schema.sql

# 测试库
npx wrangler d1 execute milk-frog-jump-staging --remote --file=db/schema.sql
```

`schema.sql` 可重复执行（`IF NOT EXISTS`），末尾没有清表语句。

已执行过的增量迁移（两个库都已跑过，新库直接跑 `schema.sql` 即可）：

```powershell
npx wrangler d1 execute milk-frog-jump-staging --remote --file=db/migrations/2026-10-31-covering-rank-index.sql
npx wrangler d1 execute milk-frog-jump --remote --file=db/migrations/2026-10-31-covering-rank-index.sql
```

名次改为同分并列同名次（分数桶 1 分一桶），必须先迁移再发布 worker：

```powershell
npx wrangler d1 execute milk-frog-jump-staging --remote --file=db/migrations/2026-10-31-score-bucket-width1.sql
npx wrangler d1 execute milk-frog-jump --remote --file=db/migrations/2026-10-31-score-bucket-width1.sql
```

直方图改为单行 JSON（重建触发器并删除 `score_buckets`），同样必须先迁移再发布 worker：

```powershell
npx wrangler d1 execute milk-frog-jump-staging --remote --file=db/migrations/2026-10-31-json-histogram.sql
npx wrangler d1 execute milk-frog-jump --remote --file=db/migrations/2026-10-31-json-histogram.sql
```

## 四、密钥

两个环境各设置一次，值来自微信公众平台；**不要把密钥写进代码或提交到 Git**。

```powershell
npx wrangler secret put WECHAT_APP_ID
npx wrangler secret put WECHAT_APP_SECRET
npx wrangler secret put TOKEN_SECRET

npx wrangler secret put WECHAT_APP_ID --env staging
npx wrangler secret put WECHAT_APP_SECRET --env staging
npx wrangler secret put TOKEN_SECRET --env staging
```

两个环境的 `TOKEN_SECRET` 要不同；跨环境 token 会被拒绝，客户端会自动重登。

## 五、部署

> 本项目**没有接 Cloudflare Workers Builds / GitHub 自动构建**：`git push` 只更新代码仓库，不会发布线上。只有在本机手动执行下面的命令才会更新 Worker；如果后台以后被接上构建连接，先断开再 push。

```powershell
cd D:\giteeContent\deep-sea-dash-of-the-milk-frog\web

# 测试环境（只影响 dev.milkyfrog.vip）
npx wrangler deploy --env staging

# 线上（不带 --env）
npx wrangler deploy
```

部署后验证：

```powershell
curl.exe -s https://milkyfrog.vip/api/leaderboard
curl.exe -s https://dev.milkyfrog.vip/api/leaderboard
```

应返回 `{"list":[],"me":null}`；返回 `{"error":"接口不存在"}` 说明还是旧代码。

## 六、微信后台

开发管理 → 开发设置 → 服务器域名 → request 合法域名，需要加：

- `https://milkyfrog.vip`
- `https://dev.milkyfrog.vip`

域名每月修改次数有限，加之前确认两个都要用。开发者工具本地调试不受影响（`project.config.json` 已关闭 urlCheck）。

## 七、本地调试

```powershell
cd D:\giteeContent\deep-sea-dash-of-the-milk-frog\web
npx wrangler dev
```

本地 workerd 暂不支持 `wrangler.toml` 里的 `compatibility_date = "2026-10-31"`，起服务时临时降一天，不要改配置文件：

```powershell
npx wrangler dev --compatibility-date 2026-10-30
```

本地首次建表：

```powershell
npx wrangler d1 execute milk-frog-jump --local --file=db/schema.sql
```

`web/.dev.vars` 只放本地假值，已被 `.gitignore` 和 `.assetsignore` 排除。

## 八、上线顺序

1. 先跑 `db/schema.sql`（新库）或增量迁移
2. 再 `npx wrangler deploy` / `--env staging`
3. 微信后台加 request 合法域名
4. 开发者工具上传体验版验证 trial 环境
5. 审核通过后发布正式版

## 十一、发布记录

### 2026-12-04：奶蛙跳跳跳快捷入口

- 测试环境：`npx wrangler deploy --env staging`
- 测试版本：`d23676f1-fc5e-4604-b2e2-8846ff49aa8f`
- 测试验证：`https://dev.milkyfrog.vip/milk-frog-jump`、`/articles/milk-frog-jump-entry`、`/images/projects/jump/wclogo.png`、`/api/leaderboard` 均返回 200；作品页包含微信文章快捷入口和小程序码。
- 线上环境：`npx wrangler deploy`
- 线上版本：`651d89e1-3b17-4f86-8df0-98eb6ab3aa62`
- 线上验证：`https://milkyfrog.vip/milk-frog-jump`、`/articles`、`/articles/milk-frog-jump-entry`、`/images/projects/jump/wclogo.png`、`/sitemap.xml`、`/api/leaderboard` 均返回 200；文章列表和站点地图已包含新文章。

### 2026-12-04：首页入口与 HTML 缓存修正

- 测试环境：`npx wrangler deploy --env staging`，版本 `83d7b595-ffeb-403f-9c3c-15dbb89b6582`
- 线上环境：`npx wrangler deploy`，版本 `a92cbcfa-9883-424a-8cc5-23290ee85732`
- 修正：首页显示“奶蛙跳跳跳”作品卡片，首屏增加“快捷入口文章”按钮；HTML 缓存改为 `max-age=0, must-revalidate`。
- 验证：测试与线上首页均包含作品卡片和文章入口，不再包含隐藏卡片标记；首页、文章页返回 200。

### 2026-12-04：跳跳跳短链接展示修正

- 测试环境：`npx wrangler deploy --env staging`，版本 `e9242de9-844b-47d4-91ac-2e06349c2ea7`
- 线上环境：`npx wrangler deploy`，版本 `02bf97cb-e1d4-458e-b26f-c65a62eb34e5`
- 修正：作品页和入口文章统一展示、复制 `#小程序://奶蛙跳跳/dP2HN1gS4cVIYpu`。
- 验证：测试与线上作品页均有“微信小程序短链接”及完整短链接，不再显示“微信搜索名称”；入口文章同步更新并返回 200。

### 2026-12-04：跳跳跳文章收敛与吃吃吃改名

- 测试环境：`npx wrangler deploy --env staging`，版本 `515187d1-d6d7-401d-8a17-99e5168fd4e4`
- 线上环境：`npx wrangler deploy`，版本 `da13c8e0-8420-4f9b-bac5-5129469d03d3`
- 修正：首页移除“快捷入口文章”按钮；删除重复的跳跳跳入口文章，仅保留面向玩家的玩法文章；全站“奶蛙贪吃蛙”文案改为“奶蛙吃吃吃”。
- 验证：测试与线上首页、文章列表、跳跳跳文章和吃吃吃作品页返回 200；文章列表为十篇，已删除文章路径返回 404。

### 2026-12-04：跳跳跳四篇文章合并

- 测试环境：`npx wrangler deploy --env staging`，版本 `00a018c8-d309-498e-93db-ec3a8aebd53b`
- 线上环境：`npx wrangler deploy`，版本 `ea6de13e-cc1d-4c0e-9faa-966253e09955`
- 修正：将跳跳跳玩法、难度、障碍和排行榜四篇文章合并为一篇面向玩家的玩法指南；旧三篇地址保留跳转；全站移除“横跳”和开发术语。
- 验证：测试与线上文章列表为七篇，跳跳跳入口只有一个；作品页和玩法指南返回 200，旧地址均跳转到合并后的文章。
- 最终文案同步：测试版本 `74273aa0-3058-4192-b985-58acba3c994c`，线上版本 `63edb12c-0035-4537-a922-82ed54ad8af2`。

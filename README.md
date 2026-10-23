# Cloudflare 第三方管理面板 v2

单文件 Cloudflare Module Worker，前端只调用同源 `/api`，
所有 Cloudflare API 请求都由 Worker 后端代理转发，浏览器不再直连 `api.cloudflare.com`（无 CORS 问题）。

> 当前版本：v2.8.2（`worker.js` 单文件，前后端都打包在里面）。

## 功能

- **Workers**：列表、部署/编辑/删除、workers.dev 开关、环境变量、Secrets 批量更新、
  KV / D1 / R2 绑定、账号级自定义域名、版本列表（Beta）
- **批量创建 Worker**：多账号批量部署、KV 模板、GitHub 链接自动转换、自动创建 KV/D1、执行日志
- **KV**：命名空间 CRUD、键分页/前缀搜索、单键 CRUD、批量写入/删除
- **D1**：数据库 CRUD、参数化查询、Raw 模式、导出备份（轮询）
- **R2**：存储桶管理（jurisdiction 支持 EU/US/FedRAMP；对象级操作需走 S3 兼容接口）
- **域名/DNS**：Zone 管理、记录 CRUD、PATCH 更新、批量导入
  - 注意：2026-06-30 起 DNS 记录不能通过更新接口改类型，需删除重建
- **Pages**：项目管理、部署记录、触发/重试/回滚/删除部署、自定义域名
- **隧道管理**：Cloudflare Tunnel 列表、新建、详情（令牌与 `cloudflared` 启动命令）、路由规则编辑、删除；新建/删除时自动维护 CNAME 记录
- **用量统计**：GraphQL 今日请求、按 Worker 排行；KV / D1 / R2 用量卡（当日读写量与存储，对照免费额度显示进度）
- **设置**：workers.dev 子域名、鉴权方式查看、反馈入口
- **OAuth 登录**：点"使用 Cloudflare 账号登录"，走官方 OAuth 2.0 + PKCE 授权，
  不用创建/粘贴 API Token；token 快过期自动刷新；多账号切换互不干扰

## 新功能说明（v2.1 → v2.8.2）

- **v2.8.2**
  - OAuth 授权范围新增 `argotunnel.read` / `argotunnel.write`（隧道管理）
  - 「检测 Token 权限」新增隧道探针，添加账号的所需权限说明同步补 Argo Tunnel
- **v2.8**
  - 新增「隧道管理」：列表 / 新建 / 详情 / 路由规则编辑 / 删除，自动维护 CNAME（v2.8.1 起新建与编辑改成「子域名 + 主域名下拉」）
- **v2.7**
  - 概览与 KV / D1 / R2 页新增用量卡（自动加载、限流自动重试）
  - 修复用量排行被 `__unknown__` 占榜
- **v2.5**
  - 设置页删除整个 OAuth 登录配置卡片，界面更干净
  - Workers 列表路由加载改为并行（原逐 zone 串行，zone 多时明显变快）
- **v2.4**
  - OAuth Client ID 改由部署环境变量 `OAUTH_CLIENT_ID` 统一预置，设置页不再手动填写
- **v2.3**
  - 支持 `OAUTH_CLIENT_ID` 环境变量（32 位 hex 校验，未配置则保持内置默认）
- **v2.2**
  - OAuth scope 改用 `workers-scripts.admin`，修复 `invalid_scope` 报错
- **v2.1**
  - 修复重新部署时清空 secrets 的数据丢失 bug
  - Pages 资源哈希改为原始字节，与 wrangler 口径一致

## 功能截图

![Workers 管理](screenshots/workers.png)

![批量创建 Worker](screenshots/batch-create.png)

![Workers KV 管理](screenshots/workers-kv.png)

![D1 数据库管理](screenshots/d1.png)

![域名管理](screenshots/domains.png)

![Pages 管理](screenshots/pages.png)

![Pages 部署记录](screenshots/pages-deployments.png)

![OAuth 账号切换](screenshots/oauth-accounts.png)

## 部署教程

### 方式一：wrangler 命令行（推荐）

**1. 准备环境**

- 安装 Node.js（LTS 版，官网 https://nodejs.org 下载）
- 安装 wrangler：`npm install -g wrangler`

**2. 解压源码**，进到 `cf-manager-src` 目录。

**3. 登录 Cloudflare**

```bash
wrangler login
```

会打开浏览器授权，点允许就行。

**4. 设置面板访问密码**

```bash
wrangler secret put ACCESS_PASSWORD
```

按提示输入你想要的面板登录密码（`wrangler.toml` 里已经配好了变量名，不用改文件）。
密码忘了就重复这一步，重新设置会直接覆盖。

**5. 部署**

```bash
wrangler deploy
```

成功后会输出一个地址，类似 `https://cf-manager-v2.xxx.workers.dev`，打开输入密码就能用。

**可选：批量部署模板**

如果你想用面板里的「批量创建 Worker」内置模板，先创建 KV 再绑定：

```bash
wrangler kv namespace create CF_ACCOUNTS_KV
```

把返回的 id 填到 `wrangler.toml` 底部注释掉的那段里（去掉 `#`），再 `wrangler deploy` 一次。

### 方式二：Cloudflare 官网部署

**1. 创建 Worker**

- 登录 https://dash.cloudflare.com → 左侧「Workers 和 Pages」→「创建」→「创建 Worker」
- 名字填 `cf-manager-v2` → 点「部署」

**2. 粘贴代码**

- 进到 Worker 页面 → 右上角「编辑代码」
- 把编辑器里的示例代码全删掉
- 用记事本打开本地的 `worker.js`，全选复制，粘贴进去（文件约 520KB，粘贴时页面可能卡几秒，耐心等）
- 点「保存并部署」

注意：`worker.js` 已经是打包好的完整单文件（前端都嵌在里面了），只贴这一个文件就行。

**3. 设置访问密码**

- Worker 页面 →「设置」→「变量和机密」→「添加」
- 类型选「机密」，名称填 `ACCESS_PASSWORD`，值填你的面板密码 → 保存

**4. 设置运行时（跟 wrangler.toml 对齐）**

- 「设置」→「运行时」
- 兼容性日期填 `2026-09-01`
- 兼容性标志加 `nodejs_compat`

**5. 访问**

地址是 `https://cf-manager-v2.你的子域名.workers.dev`，输入密码登录。

> 提醒：官网方式每次更新都要重新粘贴一遍，适合偶尔改一次；经常改的话还是 wrangler 一行命令更省事。

### 日常更新

- 直接改 `worker.js`（单文件）：前端 HTML/CSS/JS 都嵌在里面，改完重新粘贴部署即可
- 想换 Worker 名字就改 `wrangler.toml` 第一行的 `name`

部署完成后访问 `https://<worker名>.<子域>.workers.dev`，
先输入访问密码，再添加 Cloudflare 凭据（推荐 API Token，最小权限原则）。

## 鉴权方式

- **OAuth 2.0 登录（推荐）**：登录页点橙色的"使用 Cloudflare 账号登录"，
  跳转 Cloudflare 官方授权页点允许即可，不用创建 API Token、不用复制粘贴密钥
- **API Token**：Bearer 鉴权，按最小权限配置
- **Global API Key（旧版兼容）**：拥有账号全部权限，请妥善保管

OAuth 说明：标准 Authorization Code + PKCE（S256）流程；access token 过期前 2 分钟
自动用 refresh token 续期；OAuth 应用为公开应用，任何 Cloudflare 账号都能授权登录；
账号列表显示 Cloudflare 账号邮箱（绿色 OAuth 徽标），多账号切换互不干扰；
Client ID 通过部署环境变量 `OAUTH_CLIENT_ID` 预置（未配置时使用内置默认）；Client ID 是公开标识，可放心填写。

凭据保存在浏览器 localStorage，每次请求发送给同源 Worker 后端，
不直接发往前端的 `api.cloudflare.com`。

## 所需权限清单

面板功能要全开，三种登录方式分别需要配的权限：

### API Token 模式（在令牌编辑页逐项添加）

- Workers Scripts（读写）、Workers KV Storage（读写）、D1（读写）、Workers R2 Storage（读写）
- Zone / DNS（读写）
- Account Settings（读）、Account Analytics（读）
- Cloudflare Pages（读写）
- **Argo Tunnel (Legacy)（读写）** — v2.8 起隧道管理需要；在令牌编辑页的「Cloudflare One / Zero Trust」分组里，搜 Argo Tunnel

> 面板设置页的「检测 Token 权限」会逐项探测以上权限是否到位（含隧道一项）。

### OAuth 模式（在 OAuth 客户端里勾选）

客户端必须包含以下 23 个 scope，少勾任何一个，登录时都会报 `invalid_scope`：

```
workers-scripts.admin workers-routes.read workers-routes.write workers-tail.read workers-kv-storage.read workers-kv-storage.write d1.read d1.write workers-r2.read workers-r2.write zone.read zone.write dns.read dns.write page.read page.write analytics.read account-analytics.read account-settings.read memberships.read user-details.read argotunnel.read argotunnel.write
```

其中 `argotunnel.read` / `argotunnel.write` 在客户端编辑界面里对应 **Argo Tunnel (Legacy)** 一行的 Edit / Read（搜索 Cloudflare Tunnel 也能定位到）。图文步骤见下方 OAuth 客户端配置教程。

### Global API Key 模式

无需任何配置：Global Key 本身就是账号全部权限。

## OAuth 客户端配置

自建 OAuth 客户端（用于"使用 Cloudflare 账号登录"）：

👉 **[OAuth 客户端配置图文教程](https://fangnb.github.io/cf-manager-v2/oauth-setup-tutorial.html)**（从零创建 → 域名验证 → 设为公开 → 接入面板）

## 已知限制

- Versions API 为 Beta 接口，权限不足时会优雅降级提示
- R2 仅做存储桶管理，对象上传/下载需走 S3 兼容接口
- Secrets 批量更新、Analytics 等接口需要 Token 具备对应权限

## 反馈

问题反馈 / 交流群：https://t.me/yifang_chat

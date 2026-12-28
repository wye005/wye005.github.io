# 个人主页 · 上线指引（0 元 / 几元方案）

一个纯静态单页站点，只有一个 `index.html`，无任何外部依赖（不依赖 Google Fonts / CDN，国内访问不受拖累）。
自带浅色 / 深色主题切换、进场动画、响应式布局。

## 已上线（2026-12-28）

- 访问地址：https://wye005.github.io/
- 仓库：https://github.com/wye005/wye005.github.io （公开仓库，Pages 已开启，分支 `main` / 根目录）
- 后续改内容只需三步：改 `index.html` → `git add . && git commit -m "update"` → `git push`，等 1 分钟自动重新发布。
- 绑定自有域名：Settings → Pages → Custom domain 填 `me.你的域名`，再到域名 DNS 加 `CNAME` 记录指向 `wye005.github.io`。

---

## 一、先改内容（5 分钟）

打开 `index.html`，搜索并替换：

| 位置 | 改什么 |
|---|---|
| `<title>` / `.brand` / `<h1>` / `<footer>` | `你的名字` → 你的名字 |
| `.lead` 段落 | 一句话自我介绍 |
| `#about` 卡片里的两段 `<p>` | 关于你 |
| `#works` 三张卡片 | 项目 / 文章 / 工具，可复制整块 `<article>` 增加 |
| `#contact` 里的 `mailto:` 和链接 | 邮箱、GitHub、微信等 |
| 顶部 `<meta name="description">` | 搜索引擎摘要 |

改完双击 `index.html` 用浏览器打开即可本地预览。

---

## 二、托管：三条路线，按预算挑

### 路线 A（推荐，0 元）：GitHub Pages

1. 注册 GitHub 账号 → 新建仓库，名字用 `<你的用户名>.github.io`（勾选 Public）。
2. 把 `index.html` 上传到仓库根目录（网页上 Add file → Upload files 即可，不用命令行）。
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main` / 目录 `/ (root)` → Save。
4. 等 1 分钟，访问 `https://<你的用户名>.github.io` 即可，HTTPS 自动。

> 绑定自己的域名：Settings → Pages → Custom domain 填 `me.你的域名`；然后去域名 DNS 控制台加一条记录：
> 类型 `CNAME`，主机记录 `me`，记录值 `<你的用户名>.github.io`。保存后等几分钟，GitHub 里勾选 Enforce HTTPS。

### 路线 B（0 元）：Cloudflare Pages

1. 把 `index.html` 放进一个 GitHub 仓库（或直接拖拽文件夹上传）。
2. Cloudflare 控制台 → Workers & Pages → Create → Pages → 连接 Git 仓库（或 Direct Upload）。
3. 构建命令留空，输出目录填 `/`；部署完给一个 `xxx.pages.dev` 地址。
4. 绑定域名：Pages 项目 → Custom domains → 添加 `me.你的域名`。如果域名 DNS 在 Cloudflare 托管，会自动加记录；不在的话按提示去原服务商加 `CNAME` 指向 `xxx.pages.dev`。

> 提示：`*.pages.dev` 在国内部分网络偶有访问不稳，绑自有域名通常好一些；如果主要给国内同事看，路线 C 更稳。

### 路线 C（0 元，国内访问最稳）：腾讯云 EdgeOne Pages 免费版

1. 腾讯云控制台搜「EdgeOne Pages」→ 创建项目 → 直接上传文件夹或连 Git 仓库。
2. 部署后得到 `xxx.edgeone.app` 默认域名。
3. 绑定自定义域名按页面提示操作；是否要求备案以平台当时页面提示为准（境内节点通常要求域名已备案）。

---

## 三、独立域名：几块钱 / 年怎么买（可选）

你已经有一个自己的域名了，**完全可以不买新域名**，直接用路线 A/B/C 的免费地址或现有域名的子域名，0 元/年。

如果就是想要个全新的、属于纯自己的域名：

| 后缀 | 首年促销价（约） | 续费价（约） | 说明 |
|---|---|---|---|
| `.top` | 1–9 元 | 25–35 元/年 | 最便宜的一档，促销常见 |
| `.xyz` | 6–12 元 | 60–75 元/年 | 纯数字的 6 位域名常年几元首年 |
| `.icu` / `.vip` | 6–15 元 | 35–60 元/年 | 促销多，续费中等 |
| `.cn` | 20–30 元 | 约 35 元/年 | 国内身份 / 备案更顺 |
| `.com` | 55–70 元 | 约 80 元/年 | 最通用，也最贵 |

**避坑三条：**
1. **首年便宜、续费贵**是常态，下单前看清「续费价格」而不是只看首年价。
2. 国内注册商（腾讯云 / 阿里云）需实名认证，1–2 天审核，买完不实名会被暂停解析。
3. 如果托管在国内服务器（腾讯云 COS / EdgeOne 境内节点），域名需要 ICP 备案；用 GitHub Pages / Cloudflare Pages 这类境外托管则不需要（国内访问速度一般）。

> 上面价格是常见促销区间，实时价格以注册商控制台为准。

---

## 四、子域名开法（用你现有的域名）

域名控制台 → DNS 解析 → 添加记录：

- 主机记录：`me`（想换名字就换，如 `wang`、`home`）
- 记录类型：`CNAME`
- 记录值：托管平台给你的地址（如 `xxx.github.io`、`xxx.pages.dev`）
- TTL：默认

保存后 5–30 分钟生效（`ping me.你的域名` 能解析到地址即成功）。

---

## 五、后续想升级（不着急）

- **加博客**：纯静态用 Hexo / Hugo（本地生成 HTML 再上传），要后台可上 WordPress（需要服务器，约 30–60 元/月）。
- **加访问统计**：Cloudflare Web Analytics 免费，国内可用；或百度统计。
- **加评论区**：Giscus（GitHub Discussions 免费）。

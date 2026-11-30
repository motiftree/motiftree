# Motiftree 静态官网 — 部署说明

纯静态站点：多页面 HTML + 一个 CSS + 一个 JS，无框架、无数据库、无构建步骤。整个文件夹直接上传即可运行。

---

## 1. 目录结构

```
motiftree-site/
├── index.html                              首页
├── products/
│   ├── index.html                          产品分类/目录页（含筛选）
│   ├── aurora-cone-light-tree/index.html
│   ├── cascade-willow-light-tree/index.html
│   ├── monarch-butterfly-motif/index.html
│   ├── blossom-arch-motif/index.html
│   ├── snowflake-pole-motif/index.html
│   └── vine-wall-motif/index.html
├── about/index.html                        关于我们（含 Capabilities / 流程）
├── contact/index.html                      联系页 + 询盘表单
├── 404.html                                404 页
├── robots.txt
├── sitemap.xml
└── assets/
    ├── css/main.css                        全部样式（设计 token 在文件顶部）
    ├── js/main.js                          移动端菜单 / 筛选 / 表单 / 动效
    └── img/                                8 张图片 + favicon
```

**URL 形式**：每个页面是「目录 + index.html」，所以线上地址是干净 URL：

- `/`
- `/products/`
- `/products/aurora-cone-light-tree/`
- `/about/`
- `/contact/`

> 页面里的链接和图片路径都是**根路径**（如 `/assets/img/...`），因此站点必须部署在**域名根目录**。如果只能放在子目录（如 `example.com/motiftree/`），需要把全站 `/assets/` 批量替换为 `/motiftree/assets/`，并同步修改页面间链接。

---

## 2. 本地预览

目录结构用到干净 URL，直接双击 `index.html` 会打不开子页面，请用任意静态服务器：

```powershell
cd motiftree-site
python -m http.server 4173
# 浏览器打开 http://127.0.0.1:4173/
```

---

## 3. 部署（任选其一）

| 平台 | 操作 |
|---|---|
| **Netlify** | 把整个文件夹拖进 Netlify Drop，或连 Git 仓库，Build command 留空，Publish directory 填 `motiftree-site`（或直接把该文件夹作为根） |
| **Vercel** | `vercel --prod`，Framework Preset 选 **Other**，Output Directory 指到该文件夹 |
| **Cloudflare Pages** | 上传直传（Direct Upload）该文件夹 |
| **GitHub Pages** | 推到仓库根目录，Settings → Pages → 分支 `main` / `root` |
| **Nginx** | `root /var/www/motiftree;` + `try_files $uri $uri/ $uri/index.html /404.html;` |
| **Apache** | 放进 `htdocs`，开启 `mod_rewrite`，用 `.htaccess` 把 404 指向 `404.html` |

Nginx 建议片段：

```nginx
server {
    root /var/www/motiftree;
    index index.html;
    error_page 404 /404.html;

    location / {
        try_files $uri $uri/ $uri/index.html =404;
    }

    location ~* \.(css|js|jpg|jpeg|png|svg|woff2)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## 4. 上线前必须替换的占位内容

站内所有内容都是可替换的示例文案，**其中以下几项是占位，必须换成真实信息**（虚构信息对外发布有合规风险）：

| 项目 | 当前值 | 位置 |
|---|---|---|
| 域名 | `https://www.motiftree.com` | 所有页面的 `canonical` / `og:url` / `og:image`、`sitemap.xml`、`robots.txt`、JSON-LD |
| 邮箱 | `sales@motiftree.com` | 页脚、联系页、表单 `data-mailto` |
| 电话 | `+86 760 0000 0000` | 页脚、联系页 |
| 地址 | `Lighting Industrial Zone, Zhongshan, Guangdong, China` | 页脚、联系页、首页 JSON-LD |
| 认证描述 | “CE and RoHS documentation available on request” | 首页 / 关于 / 各产品页 |
| 产品规格 | 尺寸、LED 数量、功率、IP 等级、MOQ、交期 | 6 个产品详情页的规格表 |
| 公司数据 | 关于页 4 个数字（6 款设计 / 3–12 m / IP65 / 24 V） | `about/index.html` |

一次性替换域名（PowerShell，在 `motiftree-site` 目录下执行）：

```powershell
Get-ChildItem -Recurse -Include *.html,*.xml,*.txt |
  ForEach-Object { (Get-Content $_ -Raw) -replace 'https://www\.motiftree\.com','https://你的域名' |
  Set-Content $_ -Encoding UTF8 }
```

---

## 5. 让询盘表单真正收到邮件

表单目前是**纯前端**，默认行为：校验通过后调用本机邮件客户端（`mailto:`），买家点发送后用自己的邮箱发出。这不需要任何后端，但成信率一般。

要改成服务器/第三方收信，只需给 `<form>` 加一个 `data-endpoint`（`contact/index.html`）：

```html
<form class="form" data-inquiry-form
      data-endpoint="https://formspree.io/f/你的ID"
      data-mailto="sales@motiftree.com" ...>
```

- **Formspree**：注册后把 endpoint 填进去即可，$0 档每月 50 封。
- **Netlify Forms**：在 form 上加 `data-netlify="true" name="inquiry"`，并把 `data-endpoint` 留空后仍会走 mailto——所以用 Netlify Forms 时建议删掉 `data-endpoint=""` 判断逻辑，或把 `data-endpoint` 指向 Netlify 的 `/` 提交地址。
- **自建 API**：任何接受 `POST multipart/form-data` 并返回 2xx 的地址都可以，字段名见表单 `name` 属性。

`main.js` 里的提交逻辑：有 `data-endpoint` → `fetch` POST；没有 → 组装 `mailto:`。失败会显示错误提示并把邮箱作为兜底。

---

## 6. 已内置的 SEO 项

- 每页唯一 `<h1>`，标题层级 H1 → H2 → H3
- 每页独立 `title`（≤65 字符）与 `meta description`（≤175 字符）
- `canonical`、Open Graph、Twitter Card
- 结构化数据：Organization + WebSite（首页）、BreadcrumbList + ItemList（目录页）、Product + BreadcrumbList（产品页）、AboutPage、ContactPage
- `sitemap.xml`（9 个 URL）、`robots.txt`
- 所有 `<img>` 带语义化 `alt`、显式 `width`/`height`（防布局抖动）、首屏图 `fetchpriority="high"`、其余 `loading="lazy"`
- 图片文件名语义化（`product-aurora-cone-light-tree.jpg`），不用 `IMG_001.jpg`

上线后建议：Google Search Console 提交 `sitemap.xml`；Bing 同样提交；把 `og:image` 换成 1200×630 的定制图（当前复用首页大图 2016×864，可用，但不是最优比例）。

---

## 7. 图片规范

- 路径：`/assets/img/<语义化名称>.jpg`，全部 JPG（质量 84，渐进式）
- 产品图：1200×1500（4:5 竖构图），深色或近黑背景，产品为唯一亮部
- 首屏大图：2016×864（21:9）
- 场景图：1600×1062（3:2）
- 换图时保持同名同尺寸即可，不用改 HTML；若比例不同，`object-fit: cover` 会自动裁切
- 新增图片请同步补 `alt`（描述产品 + 尺寸/色温/场景，不要写文件名）

当前 8 张图由 AI 生成，属于**概念级产品示意图**，正式对外销售前建议替换为实拍图。

---

## 8. 改版指引

- **配色/字体/间距**：全部集中在 `assets/css/main.css` 顶部 `:root` 变量，改一处全站生效。
- **加一个新产品**：复制任一 `/products/xxx/index.html`，替换标题、图片、规格表、面包屑、JSON-LD 里的 `Product` 名称与 URL；再在 `/products/index.html` 里复制一张卡片（改 `data-category`、链接、图片），并在 `sitemap.xml` 补一条 URL。
- **改产品卡片**：卡片是 `article.card` 结构，`data-category` 用于筛选（取值：`led-light-tree` / `motif-light` / `garden-street-motif`）。
- **移动端菜单/筛选/表单逻辑**：`assets/js/main.js`，无依赖、无 polyfill，ES2019。

---

## 9. 浏览器支持

Chrome / Edge / Safari / Firefox 最近两个大版本，iOS Safari 15+，Android Chrome 100+。用到的现代特性：`aspect-ratio`、`clamp()`、`svh`、`IntersectionObserver`、`backdrop-filter`（仅装饰，不支持时不影响可读性）。表单校验用原生 `required` + JS 兜底，不依赖第三方库。

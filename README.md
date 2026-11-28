# Brant Studio — public site source | 公开站点源码

**The public static-site source for [Brant Studio](https://brant-studio.pages.dev/), a bilingual personal site.**

[Brant Studio](https://brant-studio.pages.dev/) 的公开静态站点源码。站点为中英双语；根路径会跳转到中文首页 [`/zh/`](https://brant-studio.pages.dev/zh/)，也可直接打开 [`/en/`](https://brant-studio.pages.dev/en/)。

> **Project status / 项目状态：** 本仓库只公开 `apps/public-site/` 这一份静态站点源码，供阅读与本地构建。私有后台、管理界面、数据库、部署凭据与内部报告**有意未纳入**。仓库默认 [All Rights Reserved](LICENSE)，公开可见不等于开源授权。

## Live site / 线上站点

- Production: https://brant-studio.pages.dev/
- Chinese home: https://brant-studio.pages.dev/zh/
- English home: https://brant-studio.pages.dev/en/

The hostname is a Cloudflare Pages address. This repository itself contains no `wrangler.toml`, no GitHub Actions workflow, and no deploy script or credential. How production is published is configured **outside** this repository.

线上地址是 Cloudflare Pages 域名。本仓库内没有 Wrangler 配置、GitHub Actions 工作流，也没有部署脚本或凭据；生产发布在仓库外部配置。

## What this is / 这是什么

A small static-site generator that runs on **Node.js ≥ 20** and uses only Node built-in modules plus the files under `apps/public-site/`. It renders bilingual pages, labelled sample journal articles, canonical / hreflang links, a sitemap, `robots.txt`, and a 404 page. The build also writes a Cloudflare Pages-style `_headers` file into the output directory (security headers and cache policy).

这是一个小型静态站点生成器，只依赖 Node 内置模块和 `apps/public-site/` 中的文件，用于生成中英双语页面与站点元数据。

### Public routes / 公开路由

The generator defines two locales (`zh`, `en`) and eight modules:

生成器包含两个语言版本和八个栏目：

`home` · `about` · `research` · `projects` · `journal` · `music` · `life` · `now`

plus two clearly labelled **sample** journal articles (`learning-in-the-margins`, `a-note-on-evidence`). That is **20** path-routed pages, together with:

另有两篇明确标注为示例的公开文章。合计 **20** 条路径路由，再加上：

- `/index.html` — redirect to `/zh/`
- `/404.html`
- `/sitemap.xml` (those 20 URLs, with hreflang alternates)
- `/robots.txt` (`Allow: /`, and a sitemap pointer)
- hashed CSS/JS and copied SVG/PNG assets under `/assets/`

Gallery and Lab are **not** public routes in this build.

Gallery 与 Lab 不在此公开构建的路由中。

## Repository layout / 仓库结构

```text
brant-studio-site/
├── README.md
├── LICENSE                 All Rights Reserved
├── ASSET_NOTICE.md         notes on screenshots and SVG artwork
├── package.json            `npm run build` → node apps/public-site/build.mjs
└── apps/public-site/
    ├── build.mjs           static generator entry
    ├── assets/             screenshots used by generated pages
    ├── src/
    │   ├── articles.js     public sample article metadata and copy
    │   ├── edition.js      edition-page render helpers
    │   ├── enhance.js      optional progressive enhancement
    │   └── public-site.css
    └── legacy/             frozen, hash-verified render/content/style copy
```

`apps/public-site/legacy/` is a frozen copy of the original render/content/style sources used by the generator; it is not meant to be edited by hand. See [`apps/public-site/legacy/README.md`](apps/public-site/legacy/README.md). `dist/` is gitignored.

## Build / 本地构建

No npm dependencies are required for the static build.

静态构建不需要安装 npm 依赖。

```bash
# optional; the generator already defaults to this origin
export PUBLIC_BASE_URL=https://brant-studio.pages.dev
node apps/public-site/build.mjs
```

Or:

```bash
npm run build
```

Output goes to `apps/public-site/dist/` (not committed). You can also set `BUILD_TIME` for a deterministic timestamp, and `INCLUDE_REVIEW_CANDIDATE=true` to include extra review-candidate blocks on the journal page; that flag is off unless you set it.

输出目录是 `apps/public-site/dist/`（不入库）。也可设置 `BUILD_TIME` 以固定构建时间；`INCLUDE_REVIEW_CANDIDATE=true` 会在 journal 页加入额外的审阅候选内容，默认关闭。

## Public edition notes / 公开版说明

- The two journal pieces in `src/articles.js` are **explicitly marked** as public samples, not real personal experiences or published research. The build refuses to emit an article that lacks `visibility: 'public'` and approval metadata.
- The generator redacts a set of personal-identity and related tokens from the **generated HTML** (for example personal name forms, and some education / award / quotation strings present in the frozen legacy copy), replacing them for the public edition. The source tree still contains the legacy copy used as input.
- `ASSET_NOTICE.md` lists the screenshots and SVG artwork. Confirm rights before any reuse outside this repository. No third-party font files are included.

- `src/articles.js` 中的两篇文章被明确标注为公开示例，不是真实经历或已发表研究；缺少公开可见性或批准元数据的文章不会被构建出去。
- 生成器会在**输出的 HTML** 中对一组身份及相关字符串做替换（公开版用 “Brant Studio” 等表述）。作为输入的 `legacy/` 源码仍保留在本仓库中。
- 资源说明见 `ASSET_NOTICE.md`；仓库外再利用前请自行确认权利。仓库未包含第三方字体文件。

## What this is not / 这不是什么

- Not the private CMS / admin backend, database, authentication, or release system.
- Not a deployment credential store, and not a source of user data or private analytics.
- Not an open-source license grant. Public visibility only means the source may be read.

这不是私有后台、数据库、认证或发布系统，也不包含部署凭据、用户数据或私有分析。公开可见并不等于授予开源许可。

## License / 许可

See [`LICENSE`](LICENSE) and [`ASSET_NOTICE.md`](ASSET_NOTICE.md). Copyright (c) 2026 waynewayne893. **All rights reserved.** No permission is granted to copy, modify, publish, distribute, sublicense, sell, or create derivative works, except with prior written permission from the copyright holder.

---

*Personal site source · Bilingual static pages · Brant Studio*

> 官网：[比格网络 · 外贸网站建设](https://sz-xhg.com)
> 外贸网站建设 / 品牌官网设计 / 外贸独立站开发 / Google SEO 优化

---

# tool-001 · Smart Tool Hub（免费在线计算器站）

**Smart Tool Hub** 是一个轻量、免费、隐私友好的在线计算器合集：覆盖日常的金钱、健康、日期与单位换算问题。纯静态站点，无后端、无注册、无弹窗，所有计算全部在浏览器端由 JavaScript 完成，输入的数字只留在你的设备上。

线上地址（canonical）：<https://www.toolifyhub.site/>

## 工具一览（22 个主工具）

| 分类 | 工具 |
| --- | --- |
| 贷款与信用 | Mortgage Calculator（房贷）、Loan Calculator（EMI 贷款）、Car Loan & Depreciation（车贷与折旧）、Credit Card Payoff（信用卡还清）、Compound Interest（复利）、Mortgage Refinance（房贷再融资）、Retirement（退休储蓄）、Savings Goal（储蓄目标）、Life Insurance（寿险需求） |
| 薪资、税务与生意 | Hourly to Salary（时薪转年薪）、Overtime Pay（加班费）、Freelancer Tax Estimator（自由职业者税估）、Profit（利润/利润率）、Tip & Bill Split（小费与 AA 分账）、Percentage（百分比）、Discount（折扣） |
| 健康 | Weight Loss Calorie（减重热量）、BMI（身体质量指数）、BMR & TDEE（基础代谢与每日消耗） |
| 日期与单位 | Age（年龄）、Date Difference（日期间隔）、Unit Converter（单位换算） |

除 22 个主工具页外，还为搜索长尾词准备了 30 个预设参数的子页面（共 52 个计算器页面 + 首页/404 + 6 个信息页，全站 60 个 HTML）：

- `mortgage-calculator/` 下 10 个，如 `30-year-fixed-300k/`、`15-year-fixed-200k/`
- `loan-calculator/` 下 10 个，如 `20000-5-year/`、`100000-10-year/`
- `car-loan-calculator/` 下 10 个，如 `25000-5-year/`、`60000-6-year/`

## 站点特性

- **纯前端计算**：每个计算器都是单页内联脚本，输入即出结果，公式与假设在页面上有说明；不收集、不上传任何用户输入。
- **中英双语**：每个页面内置语言切换（`data-i18n` 文案词典），默认英文，可一键切换中文。
- **内容规范页**：About、Methodology & Sources（公式与 IRS / CFPB / CDC / NIH / WHO / NIST 等公开来源）、Contact、Privacy Policy、Cookie Policy、Terms & Disclaimer。
- **SEO 完备**：每页独立的 `title` / `description` / `canonical` / Open Graph / Twitter Card，JSON-LD 结构化数据（WebSite、ItemList、BreadcrumbList、FAQPage），配套 `assets/og/*.png` 分享图、`sitemap.xml`、`robots.txt`、语义化 404 页。
- **隐私合规**：`assets/js/consent.js` 实现 Cookie 同意条 + Google Consent Mode v2 —— 默认 `denied`，用户同意后才加载 GA4（`G-DV8VL1EZGJ`）；未同意时以无 Cookie 模式统计。
- **响应式布局**：适配桌面与移动端；提供 PWA `site.webmanifest` 与全套图标。
- **广告位预留**：`ads.txt` 已为 Google AdSense 预留注释模板，尚未启用。

## 目录结构

```
.
├── index.html                    首页（22 个工具导航）
├── 404.html                      未找到页面
├── <tool-name>/index.html        22 个计算器主页面
│   ├── mortgage-calculator/…     嵌套长尾页（10 个）
│   ├── loan-calculator/…         嵌套长尾页（10 个）
│   └── car-loan-calculator/…     嵌套长尾页（10 个）
├── about/ contact/ methodology/ privacy-policy/ cookie-policy/ terms/
├── assets/
│   ├── css/base.css              全站样式
│   ├── js/consent.js             Cookie 同意 + GA4 Consent Mode
│   └── og/*.png                  Open Graph 分享图
├── site.webmanifest favicon.* apple-touch-icon.png
├── robots.txt sitemap.xml ads.txt
├── _headers                      Cloudflare Pages 响应头规则
├── _redirects                    Cloudflare Pages 跳转规则（/index.html 与尾斜杠归一 301）
├── .assetsignore                 Cloudflare Pages 上传排除项
└── _tools/                       运维脚本（配置替换、图标、修复、自检）
```

## 本地预览

站点使用根路径引用（`/assets/...`、`/bmi-calculator/` 等），请在项目根目录起一个静态服务器，而不是直接双击 HTML：

```bash
python -m http.server 8080
# 浏览器打开 http://localhost:8080/
```

## 部署

站点是纯静态文件，可直接部署到 Cloudflare Pages（`_headers` / `_redirects` / `.assetsignore` 即为其配置）或任意静态托管。当前所有页面里的绝对地址指向正式域名 `https://www.toolifyhub.site/`。

更换域名或 GA4 测量 ID 时，用自带脚本一键替换全部占位配置（canonical、og:url、JSON-LD、sitemap、robots、GA 等）：

```bash
python _tools/configure-site.py https://你的域名.com G-你的GA4ID
python _tools/configure-site.py --check   # 只体检，不改文件
```

## 开发约定

- 新增计算器：新建 `<tool-name>/index.html`，复用现有页面的 `<head>` 元信息、样式与外链脚本（`assets/css/base.css`、`assets/js/consent.js`），并在 `index.html` 首页、`sitemap.xml` 与相关页面的「More calculators / 相关工具」中登记。
- 新增长尾页：放在对应工具目录下，如 `mortgage-calculator/30-year-fixed-700k/index.html`，可参照同目录已有页面复制改写。
- 修改域名相关配置请用 `_tools/configure-site.py`，不要手工零散替换。

## 官网

官网：[比格网络 · 外贸网站建设](https://sz-xhg.com)
外贸网站建设 / 品牌官网设计 / 外贸独立站开发 / Google SEO 优化
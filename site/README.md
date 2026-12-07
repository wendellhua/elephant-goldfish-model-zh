# egm.dev

Elephant-Goldfish Model 的网站与文档，托管于 GitHub Pages，地址为 https://egm.dev。

| 浅色 | 深色 |
| --- | --- |
| ![首屏，浅色主题](screenshots/hero-light.png) | ![首屏，深色主题](screenshots/hero-dark.png) |

<details>
<summary>完整页面与移动端</summary>

![完整页面，浅色主题](screenshots/full-light.png)

![完整页面，深色主题](screenshots/full-dark.png)

![移动端，浅色主题，宽 375px](screenshots/mobile.png)

![移动端，深色主题，宽 375px](screenshots/mobile-dark.png)

</details>

## 技术栈

- [Astro](https://astro.build) 静态输出，包含自定义首页和 [Starlight](https://starlight.astro.build) 文档。Starlight 提供本地 Pagefind 搜索、响应式侧边栏和页面目录面板。
- [gBreeze](https://www.npmjs.com/package/@material/web)（`@material/web` `labs/gb`），采用其原生元素形式：页面输出该包自身的类名（`btn`、`icon-btn`、`list-item`、`badge`、`divider`），并导入该包的样式表。gBreeze 控件使用原生 HTML，不依赖 Lit 运行时。
- Google Sans Flex 和 Google Sans Code，自托管于 `src/assets/fonts/` 下（OFL 许可）。

## 规则

- 仅通过 gBreeze 设计令牌（`src/styles/tokens.css`）和组件已文档化的自定义属性进行主题设置。不要重新设计组件外框的样式。
- 技能名称和命令须与仓库 README 保持一致。
- **解说视频**：`src/components/Explainer.astro` 在一个按钮内渲染自托管的海报图，只有访问者点击播放后才会创建 `youtube-nocookie.com` 的 iframe。
- **Cookie 与分析（仅限 `egm.dev`）**：EGM 插件本身不收集任何遥测数据。仅在规范站点 `https://egm.dev` 上（即构建时设置了 `PUBLIC_GA_MEASUREMENT_ID` 且 `window.location.hostname === 'egm.dev'`），页面才会加载 Google Cookie 通知栏（Cookie Notification Bar，CNB，`cookienotificationbar.min.js`）。Google Analytics 4（`gtag.js`）仅在该通知栏报告了带有 `loaded.detail.required === true` 的肯定性接受选择之后才会加载。待定、被拒绝、缺失以及同意初始化失败的情况，都不会加载 GA。CNB 的非必需回退不构成肯定性同意。文档中所述的实例 `statuschange` 监听器会更新 Consent Mode v2。撤销同意时，先设置 GA 的测量禁用标志，再排队已拒绝的同意状态，并阻止之后的 event/config 调用。CNB 使用独立的数据层，因此其默认设置无法启用分析或广告功能。Google Signals 以及广告存储/个性化功能保持禁用。脚本在配置前会清除 URL 和 referrer。外部分支、预览域名、本地构建以及未设置测量 ID 的构建，不会向 Google 主机发出任何请求。

### 同意（Consent）集成契约

该集成遵循公开的 [CNB 脚本](https://www.gstatic.com/glue/cookienotificationbar/cookienotificationbar.min.js)（于 2026-10-30 审查，SHA-256 为 `e99eda4f401f141e55dcf8ccc1baa988e5165c99e89372d126841b8e7d26cd26`）。其构造函数会在 `loaded` 事件上注册全局回调。获取配置和存储之后，它会发出 `detail: { required, status }`。自动加载的实例可通过 `glue.CookieNotificationBar.instance` 访问。其 `listen('statuschange', callback)` 方法接收 `detail: { status }`。其受支持的 `customDataLayerName` 选项用于选择其自身同意命令所使用的数据层。浏览器测试夹具（fixtures）模拟了这些源码契约。

Google 的[以编程方式关闭 Google Analytics 的文档](https://developers.google.com/tag-platform/security/guides/privacy#turn_off_google_analytics)指出，标签在设置 Cookie 或发送数据之前，会检查 `ga-disable-MEASUREMENT_ID`。该检查为库加载后的撤销提供依据，包括不经过页面 `gtag` 包装器的自动事件。撤销时会先设置该标志，再排队已拒绝的同意状态。

浏览器检查会拦截每一个网络响应。它们检查待定与被拒绝的同意、授权、脚本执行前后的撤销、重新授权，以及禁用的构建。其 GA 夹具实现了文档中记载的禁用标志。这些是集成回归检查，而不是对 Google 库的实时审计。

## 技能图标

`src/components/SkillIcon.astro` 使用 `?url` 导入标准的 `../skills/egm-*/assets/icon.svg` 文件。网站和插件包使用的是同一套资源。不要将它们复制到 `public/` 中，也不要在组件中重新绘制。每个装饰性图形为 28px，置于 40px 圆形内，使用现有的表面令牌；相邻的技能名称或命令提供其无障碍标签。文档页面标题在每个技能名称旁使用该组件。

## 开发

```sh
npm install
npm run dev      # http://localhost:4321
npm run check    # astro check
npm run build    # writes dist/
npm run check:docs # validates built documentation and Markdown exports
npm run capture  # rebuilds, then regenerates public/og.png and screenshots/*.png
```

`npm run capture` 需要本地安装 Chrome（若 Chrome 不在 `PATH` 中，请设置 `CHROME_PATH`）。
社交分享图片来自 `scripts/og.html`。请编辑该文件，而不是 PNG 文件。
每次进行可见的改动后，请运行 `npm run capture`，以保证已提交的图片保持同步。

## 搜索元数据

首页以 JSON-LD 形式声明站点名称，并同时链接自适应 SVG 网站图标（favicon）和 96px PNG 备用图标。PNG 使用 SVG 的浅色主题配色；当 `public/favicon.svg` 变化时需要重新生成。构建过程会为首页和每个文档页面生成 `sitemap-index.xml`。

## 文档

文档集合从仓库中加载 `docs/site/**/*.md`。加载器将这些文件映射到 `/guide`、`/install`、`/getting-started`、`/workflow`、`/skills` 和 `/skills/<command>`。`docs/site/skills/` 中的每个技能页面都面向读者介绍一个技能，并链接到其标准的 `SKILL.md`。

每个文档页面都有对应的 `.md` URL，并在其 HTML 中包含一个备用链接（alternate link）。`starlight-llms-txt` 会生成 `/llms.txt`、`/llms-full.txt` 和 `/llms-small.txt`。这些都是静态文件，不依赖任何 AI 服务或 API 密钥。

“复制页面”按钮显示在桌面端目录列表下方以及移动端标题附近。首页和文档均使用共享的页眉、页脚、栅格和 gBreeze 控件。构建时会获取一次 GitHub 星标数；若 GitHub 不可用，则省略该数字。页眉会将超过 1,000 星的数字四舍五入到最接近的千位。

## 部署

`.github/workflows/deploy-site.yml` 会在每次推送到 `main` 且修改了 `site/`、`docs/site/` 或技能图标的情况下，构建并发布 `dist/`。每日的定时构建会刷新星标数。该工作流也支持手动触发。`public/CNAME` 固定了自定义域名。

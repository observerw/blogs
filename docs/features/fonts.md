# 字体方案

## 问题与目标

上游只配置一套英文字体，中文会落到系统默认字体。本站需要同时照顾西文与中文的阅读质感，并保证字体加载不依赖外部网络。

## 实现思路

- 西文使用自托管的 Libertinus Sans（SIL OFL 1.1），字体文件放在 `src/assets/fonts/libertinus-sans/`，按 latin 与 latin-ext 子集、400 与 700 两个字重、正体与斜体拆分，用 `@font-face` 声明在 `src/styles/fonts.css` 中，并写明 `unicode-range` 与 `font-display: swap`。
- 中文正文使用霞鹜文楷（LXGW WenKai，SIL OFL 1.1），通过 npm 包 `lxgw-wenkai-webfont` 引入 regular 与 bold 两份样式，依赖其自带的 unicode-range 分片，页面只下载实际用到的字块。
- 思源宋体（Noto Serif SC）通过 Astro Fonts API 加载，provider 选用 fontsource，权重 400、600、700，子集包含简体中文与 latin。它既是字体栈里的缺字兜底，也用于需要宋体风格的场合。
- `theme.css` 中定义两个字体变量：`--font-app` 的选择顺序是 Libertinus Sans、霞鹜文楷、思源宋体、Source Han Serif SC、Songti SC、SimSun、serif；`--font-code` 是等宽字体栈。`global.css` 导入 `fonts.css`，并把 code、kbd、samp、pre 的字体指向 `--font-code`。
- `Layout.astro` 的 head 里只保留一个 `Font` 组件，指向思源宋体的 CSS 变量，不预加载全部字重。
- 新增 `/font-preview` 对比页，同时展示思源宋体、霞鹜文楷、霞鹜文楷屏幕阅读版与思源黑体，页面里从 CDN 临时加载对比用字体，因此仅作工具页使用，设置为 noindex，并从 sitemap 和 llms 导出中排除。

## 与上游的关系

删除上游的 Google Sans Code 字体配置；新增 `fonts.css`、自托管字体文件与字体对比页；上游 Layout 的 `Font` 组件改为指向思源宋体；`global.css` 增加字体样式导入与代码字体规则。

## 预期效果

- 中英文混排时西文呈现人文主义无衬线风格，中文呈现楷体风格，缺字由宋体兜底。
- 正文字体全部本地提供，不产生第三方字体请求；代码块保持等宽。
- `/font-preview` 方便比较候选字体，但不会被搜索引擎收录。

## 验证

`pnpm dev` 打开首页、文章页与 `/font-preview`，在浏览器网络面板确认字体分片按需加载、无外部请求失败；检查缺字字符的回退效果。

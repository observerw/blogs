# 中文界面与子路径部署

## 问题与目标

上游默认提供英文界面，部署在站点根路径。本站是中文博客，部署在 GitHub Pages 的项目子路径 `/blogs/`，同时希望本地开发在根路径直接访问。

## 实现思路

- 站点级配置集中在 `astro-paper.config.ts`：站点地址（带 `/blogs/`）、标题、简介、作者、语言 `zh-CN`、时区、分页数量、功能开关、社交与分享链接。
- Astro i18n 只配置 `zh-CN` 一个 locale，并关闭默认语言前缀。`astro.config.ts` 的 `base` 在开发环境取 `/`，其它环境取 `/blogs`，README 写明这处差异。
- i18n 增加中文文案表，覆盖上游的全部界面字符串，并补充本站新增的键：复制 Markdown 相关文案、简历入口。类型定义与英文表同步维护。
- 页面脚本和组件里的硬编码英文改为中文或翻译键：分页导航的 aria-label、主题切换按钮的 aria-label、搜索页的 Pagefind 界面翻译与开发提示、文章页代码块的复制按钮文案、图片灯箱的 aria 标签、搜索结果数量提示等。
- 正文里写的站内链接（例如 `/posts/foo`）在构建时补上站点 `base`。新增一个 remark 插件遍历 mdast 的链接节点，只处理以单个 `/` 开头的路径，跳过 `//host` 形式。插件与 `astro.config.ts` 共用同一个 `base` 变量，开发环境的前缀为空，不做处理。
- 附件放在 `src/assets/attachments/<文章 slug>/`，通过 `tsconfig.json` 的 `@attach/*` 别名在文章里导入。图片交给 `astro:assets` 转 webp 并生成带 hash 的地址，文本附件用 `?url&no-inline` 避免被内联或被当成脚本解析。README 记录这些约定。
- 根目录 `references/` 不提交、不参与类型检查（由 `.gitignore` 与 `tsconfig.json` 排除），`.ignore` 让 ripgrep 仍然能搜到它。
- 上游 Layout 中指向 `favicon.ico` 的 link 删除，本站 `public/` 只有 `favicon.svg`。

## 与上游的关系

替换上游的英文文案、固定的 `base`、脚本里的硬编码英文；新增 remark 插件和附件别名；删除上游的 `favicon.ico` 引用。

## 预期效果

- 界面、导航、交互提示全部为中文，没有英文残留。
- 生产构建在 `/blogs/` 下所有站内链接、图片、附件、RSS 链接都能解析；开发服务器在根路径可用。
- 文章里可以直接写 `/posts/...` 形式的站内链接，不必关心部署路径。

## 验证

`pnpm dev` 下检查首页、文章页和附件链接；`pnpm build && pnpm preview` 下检查 `/blogs/` 前缀下的页面与资源；在文章中插入站内链接后检查构建产物里的 href。

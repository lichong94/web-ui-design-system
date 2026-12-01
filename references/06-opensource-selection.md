# 开源选型速查

> 按「场景 → 项目 → 技术栈 → 协议 → 要点」一张表取用。星标与组件数量以仓库实时信息为准，本表只记定位与取舍边界。除特别注明外，项目均为 TypeScript。

## 一、总表

| 场景 | 项目 / 仓库 | 技术栈 | 协议 | 一句要点 |
| --- | --- | --- | --- | --- |
| React 可复制式组件库 | [shadcn/ui](https://github.com/shadcn-ui/ui) · [文档](https://ui.shadcn.com) | React + Tailwind + Radix UI，支持 Next.js / Vite | MIT | 组件源码复制进项目自有维护，无障碍与主题/暗色/表单/表格/弹窗覆盖全；按需添加单个组件 |
| React 落地页模板 | [Cruip Simple Light](https://github.com/cruip/tailwind-landing-page-template) · [演示](https://simple.cruip.com/) | Tailwind + React / Next.js（App Router、RSC），另供 Vite 版 | GPL | 简洁营销单页骨架，改文案图片即可上线；免费 Figma 文件；**禁重新发布/转售模板本身** |
| Next.js 全栈 SaaS 脚手架 | [SaaS-Boilerplate](https://github.com/ixartz/SaaS-Boilerplate) · [演示](https://react-saas.com) | Next.js App Router + React 19 + Tailwind + shadcn + Drizzle ORM + Clerk | MIT | 内置认证/多租户团队/RBAC/i18n/表单/SEO/测试/监控，生产级起步；高级能力（Stripe、暗色、自托管认证等）在付费版 |
| Vue 3 组件库 | [Naive UI](https://github.com/tusen-ai/naive-ui) · [文档](https://www.naiveui.com) | Vue 3 + TypeScript | MIT（`result` 图形资源 CC-BY 4.0） | 90+ 组件全 Tree Shaking，类型安全主题覆盖对象，无需 CSS 变量/loader，数据组件默认虚拟列表；图标配 xicons |
| React 动效组件库 | [Magic UI](https://github.com/magicuidesign/magicui) · [文档](https://magicui.design/docs) | React + Next.js + Tailwind + Framer Motion + shadcn | MIT | 复制粘贴式氛围感动效：滚动/入场动画、特效区块；偏官网与产品展示页，不替代表单表格组件库 |
| React MUI 后台仪表盘 | [Devias Kit - React](https://github.com/devias-io/material-kit-react) · [演示](https://material-kit-react.devias.io/) | React + Next.js + MUI | MIT | Material 风格后台骨架：仪表盘/客户/集成/设置/账户/登录注册/重置密码；免费版 8 页，暗色/多认证后端/完整流程在 Pro 版 |

## 二、选型组合建议

- **React 中后台 / 管理系统**：shadcn/ui 为组件底座；数据看板骨架可参考 Devias Kit；需要动效区块时补 Magic UI。
- **React 营销落地页**：Cruip Simple Light 起步；动效与特效区块用 Magic UI。
- **带账号、团队、权限的付费 SaaS**：SaaS-Boilerplate 直接二次开发，省去登录/权限/国际化/测试/监控重复工作。
- **Vue 3 中后台 / 数据密集页**：Naive UI。
- **技术栈不匹配时**：React 系与 Vue 系项目不能互相直接安装；PHP / ThinkPHP 传统页面只能参考其版式与交互，不能当模板套用。

## 三、关键上手与边界

### shadcn/ui
- 在已有 React + Tailwind 项目按文档初始化，再按需把单个组件加入源码；组件不是封闭 npm 依赖，复制后由项目自行维护。

### Cruip Simple Light
- 起步：`npm run dev`（或 yarn / pnpm dev），访问 http://localhost:3000 ，主编辑入口 `app/page.tsx`。
- GPL 边界：个人与商业项目可用，但不得再分发、转售模板；React 高级特性（App Router、RSC）之外的改造不在官方支持范围；仓库另含付费 Simple Pro。

### SaaS-Boilerplate
- 要求 Node.js 24+；起步：`git clone --depth=1 <仓库> my-project-name` → `npm install` → `npm run dev`（同时起 Next.js、本地 PGlite、Sentry Spotlight）。
- 认证：Clerk 后台建应用，写入 `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`、`CLERK_SECRET_KEY`，并开启 Organization；远程库用 PostgreSQL 连接串（推荐 Neon）经 Drizzle 接入。
- 改表结构：编辑 `src/models/Schema.ts` 后 `npm run db:generate` 生成迁移；单测 `npm run test`，E2E 先 `npx playwright install` 再 `npm run test:e2e`。
- 免费版已含认证/社交登录/MFA/多租户/RBAC/落地页/i18n/Drizzle/GitHub Actions/Sentry/shadcn；付费版额外提供自托管认证、事务邮件、Bun、Stripe 支付、oRPC、暗色模式、完整仪表盘扩展、视觉回归。差异以官方对比表为准。

### Naive UI
- 安装：`npm i naive-ui`，字体 `npm i vfonts`；图标用 xicons。

### Magic UI
- 按文档把对应组件代码复制进项目；具体组件清单与参数以官方文档站点为准。

### Devias Kit - React
- 起步：`git clone <仓库>` → `npm install` → `npm run dev`，访问 http://localhost:3000 。
- 免费版 8 页；Pro 版 80+ 页、Amplify/Auth0/Firebase/Supabase 认证、Vite 版、暗色模式、完整用户流程与高级支持。

## 四、通用注意事项

- 上述 React / Next.js 工程化模板均不能直接用于 PHP / ThinkPHP 传统页面，只能参考版式与布局。
- 免费版与 Pro 版能力差异，选型前先对照官方版本对比表。
- 仓库、协议、组件清单随时间变化，落地前以官方仓库与文档实时信息为准。

## Vibe Music Client 详细设计说明书

版本: 1.0.0  
应用: vibe-music-client (Vue 3 + Vite)  
最后更新: 2025-09-25

### 1. 概述

Vibe Music Client 是一款基于 Vue 3、Vite、Pinia、Tailwind CSS、Element
Plus 的现代 Web 音乐播放器，前端通过可配置的后端 API（Vibe Music
Server）获取音乐、歌单、艺术家、用户等数据，并提供播放、收藏、评论等交互。

目标：

- 提供顺畅的音乐浏览与播放体验
- 支持登录注册、个人中心与数据持久化
- 具备良好的可维护性与可扩展性（模块化、类型化、分层清晰）

### 2. 技术栈与运行环境

- 前端框架: Vue 3 (Composition API)
- 构建工具: Vite 5/6（基于仓库配置）
- 语言: TypeScript
- 状态管理: Pinia + pinia-plugin-persistedstate
- UI 组件库: Element Plus
- 样式: Tailwind CSS + 自定义 SCSS
- 路由: Vue Router 4（Hash/History 可切换）
- HTTP: Axios 封装
- 其他: @vueuse/core, nprogress, unplugin-auto-import, unplugin-vue-components,
  unplugin-icons
- Node >= 18.12.0, pnpm >= 7

### 3. 高层架构

前端采用典型的分层与模块化架构：

- 界面层（pages、components、layout）：负责展示与交互
- 路由层（routers）：页面切换与导航
- 业务状态层（stores）：业务状态集中管理与持久化
- 数据访问层（api、utils/http）：与后端交互的统一封装
- 配置与构建（build、vite.config.ts）：插件、代理、环境变量与打包策略

目录概览：

```
src/
  api/           # API 封装与接口类型
  components/    # 通用与业务组件（Auth、表格、播放器等）
  hooks/         # 自定义 Hook（如 useAudioPlayer）
  layout/        # 布局（头部/侧栏/主区域/底部）
  pages/         # 页面（首页、库、歌手、歌单、喜欢、用户）
  routers/       # 路由配置
  stores/        # Pinia 模块（audio/user/...）
  utils/         # 工具（http、日期、主题等）
  style/         # 样式
```

### 4. 路由设计

文件：`src/routers/index.ts`

- 路由模式: 通过环境变量 `VITE_ROUTER_MODE` 在 Hash 与 History 间切换
- 滚动行为: 切换页面时回到顶部
- 路由表（按需加载）：
  - `/` → `pages/index.vue`
  - `/library` → `pages/library/index.vue`
  - `/artist` → `pages/artist/index.vue`
  - `/artist/:id` → `pages/artist/[id].vue`
  - `/playlist` → `pages/playlist/index.vue`
  - `/playlist/:id` → `pages/playlist/[id].vue`
  - `/like` → `pages/like/index.vue`
  - `/user` → `pages/user/index.vue`

访问控制：

- 使用 `components/Auth/AuthGuard.vue` 作为受保护内容的包装组件。在 `onMounted`
  检查 `UserStore.isLoggedIn`，未登录时弹出登录页卡片并阻止进一步导航。

### 5. 布局与 UI 设计

文件：`src/layout/index.vue`

- 结构：`Header` + `Aside` + `Main` + `Footer`
- 背景与毛玻璃效果：通过 Tailwind 类与自定义主题变量实现
- 全局提供音频播放器实例：`provide('audioPlayer', AudioPlayer())`

通用组件：

- `components/Common/FeedbackDialog.vue`：通用反馈对话框
- `components/Table.vue`：表格组件（用于展示歌曲/歌单等列表数据）
- `components/Artplayer.vue`：基于 ArtPlayer 的多媒体展示（若用于音频可视化/封面动画）

认证组件：

- `components/Auth/*`：登录、注册、重置密码表单与入口选项卡

### 6. 状态管理（Pinia）

全局 Pinia：`src/stores/index.ts`，挂载 `pinia-plugin-persistedstate`
实现持久化。

关键模块：

- `AudioStore`（`src/stores/modules/audio.ts`）

  - 状态：`trackList`、`currentSongIndex`、`volume`、`quality`、`currentPageSongs`
  - 动作：
    - `setAudioStore(key, value)` 任意键更新
    - `addTracks()` 新增或跳转至已存在曲目
    - `deleteTrack(id)` 删除曲目
    - `setCurrentPageSongs(songs)` 设置当前页歌曲集合
  - 持久化：通过 `persist.ts` 配置

- `UserStore`、`ArtistStore`、`PlaylistStore`、`FavoriteStore`、`LibraryStore`、`ThemeStore`、`SettingStore`、`MenuStore`（见
  `src/stores/modules/*`）
  - 用于管理用户信息、艺术家与歌单数据、收藏、主题与设置等

### 7. 音频播放子系统

文件：`src/hooks/useAudioPlayer.ts`

- 提供能力：
  - 播放控制：`play` / `pause` / `togglePlayPause` / `seek`
  - 曲目切换：`nextTrack` / `prevTrack`（支持顺序、随机、列表循环、单曲循环）
  - 进度与时长：`currentTime`、`duration`（基于 `<audio>` 事件）
  - 音量控制：`setVolume`（同步 `AudioStore.volume`）
  - 资源加载：`loadTrack`（动态检查/填充歌曲 URL）
  - 播放模式：`setPlayMode`（带 UI 提示）
- 生命周期：在 `onMounted` 创建 `Audio` 实例并注册
  `timeupdate/ended/loadedmetadata` 事件；在 `onUnmounted` 清理监听
- 歌词：存在注释的歌词解析逻辑入口，后续可对接 `/lyric/new`
  接口并融合到当前曲目对象

### 8. API 访问与 HTTP 封装

文件：`src/api/index.ts`

- `urlV1(id)`：按音质（来自 `AudioStore.quality`）请求歌曲播放 URL，返回
  `data: { url: string }[]`

文件：`src/utils/http.ts`

- 统一封装
  `httpGet/post/put/delete`（假定：Axios 实例配置、拦截器、错误处理与鉴权注入）
- 基础地址：从环境变量/代理中解析 `VITE_APP_BASE_API` 或通过 Vite 代理
  `VITE_PROXY` 转发

文件：`src/api/system.ts`、`src/api/interface.ts`

- 统一管理接口路径与 TypeScript 类型（如
  `Song`、分页响应等）。当前仓库含有部分接口定义与占位。

### 9. 构建与运行配置

文件：`vite.config.ts`

- 插件：`createVitePlugins(viteEnv)`（自动导入、组件按需、图标系统、Vue 插件等）
- 代理：`createProxy(viteEnv.VITE_PROXY)`（解决跨域并屏蔽后端地址）
- 别名：`@` → `src`
- 基础路径：`base = viteEnv.VITE_PUBLIC_PATH`
- 构建：按 `node_modules` 包名分块，静态资源按类型分类输出，文件名带 hash

文件：`build/getEnv.ts`、`build/plugins.ts`、`build/proxy.ts`

- 环境变量解析与布尔/数值包装
- 插件组合（AutoImport、Components、Icons、Vue 等）
- 代理规则生成（基于 `VITE_PROXY` 配置）

### 10. 主题与样式

- Tailwind CSS + 自定义变量（`style/index.scss` 与 `style/base.scss` 等）
- 主题切换：`stores/modules/theme.ts` 与 `utils/themeTools.ts`（暗色/亮色）
- Element Plus 样式覆盖：`style/element-plus.css`

### 11. 国际化与可访问性

- 依赖包含 `vue-i18n`，可扩展为多语言（当前仓库未见具体配置文件，可按需启用）
- UI 组件选择与语义化标签配合以增强可访问性（a11y）。

### 12. 错误处理与用户反馈

- 网络错误：统一在 `utils/http.ts` 拦截，分类处理（超时、鉴权失败、业务错误）
- 业务提示：使用 `ElMessage`、`ElNotification` 与自定义 `FeedbackDialog`
- 路由层：未登录访问受限内容时在 `AuthGuard` 弹出登录提示

### 13. 安全与合规

- 身份鉴权：建议通过请求拦截器注入 Token（`Authorization: Bearer <token>`）
- XSS/CSRF：
  - 输入校验与转义（组件层）
  - 避免在 DOM 中直接插入不可信的 HTML
  - Token 存储建议使用 `httpOnly` Cookie（若后端支持）或安全地使用
    `localStorage`+CSP
- 隐私：用户数据、播放记录等敏感信息仅在登录后端安全传输与存储

### 14. 性能与优化

- 代码分割：按路由懒加载与 `manualChunks` 自动分块
- 资源缓存：构建产物带 hash，结合 CDN/缓存策略
- 列表优化：长列表建议结合虚拟滚动（可引入 `vue-virtual-scroller`）
- 播放器：事件监听最小化、仅在可见/需要时渲染重组件

### 15. 配置与环境变量

- `.env.*`：
  - `VITE_APP_BASE_API`：后端基础 API 地址
  - `VITE_PUBLIC_PATH`：部署子路径
  - `VITE_ROUTER_MODE`：`hash` 或 `history`
  - `VITE_PROXY`：开发阶段代理表（数组/对象）

示例：

```
VITE_APP_BASE_API='http://localhost:8080'
VITE_ROUTER_MODE='hash'
VITE_PUBLIC_PATH='/'
VITE_PROXY='[["/api","http://localhost:8080"],["/mock","http://localhost:3000"]]'
```

### 16. 关键数据模型（节选）

来源：`src/stores/interface`、`src/api/interface.ts`

- `Song`：歌曲对象（id、name、artist、album、duration、cover、url、lyrics?）
- `trackModel`：播放器使用的曲目结构（与 `Song` 接近，带 `url/lyrics` 等）
- `AudioState`：播放器状态（trackList、currentSongIndex、volume、quality、currentPageSongs）
- 分页响应：`{ list: T[]; total: number; page: number; pageSize: number }`（建议）

### 17. 典型流程（顺序描述）

播放一首歌：

1. 用户在列表点击播放 → 触发 `AudioStore.addTracks(track)` 并设置
   `currentSongIndex`
2. `useAudioPlayer.loadTrack()` 检查当前曲目的 `url`
3. 若无 `url`：调用 `api.urlV1(id)`，将返回的首个 URL 写回
   `AudioStore.trackList`
4. `<audio>` 设置 `src` 并 `load()`，随后用户触发 `play()`
5. 事件链：`loadedmetadata` → 设置 `duration`；`timeupdate` → 更新
   `currentTime`；`ended` → `nextTrack()`

受保护内容访问：

1. 页面包含 `<AuthGuard>` 包裹的插槽内容
2. `onMounted` 检查 `UserStore.isLoggedIn`
3. 未登录：`ElMessage.warning('请先登录')`，弹出 `AuthTabs` 并阻止路由继续
4. 登录成功后发出 `success` 事件，隐藏 `AuthTabs`，恢复内容可见

### 18. 测试策略（建议）

- 单元测试：
  - Store：状态变更、动作逻辑（如 `addTracks/nextTrack`）
  - Hooks：`useAudioPlayer` 在不同播放模式与事件下行为
  - Utils：HTTP 包装、错误处理
- 组件测试：
  - 表单校验（登录/注册/重置密码）
  - 列表渲染与交互（表格、喜欢列表、歌单详情）
- 端到端测试（E2E）：
  - 登录 → 浏览 → 播放 → 收藏 的核心路径
  - 路由守卫与受保护视图

### 19. 部署与运维

- 构建：`pnpm build`/`pnpm build:test`
- 预览：`pnpm preview`/`pnpm preview:test`
- 部署平台：支持静态托管（如 Netlify，仓库含 `netlify.toml`）
- Nginx/静态服务器：若使用 `history` 模式需配置 404 回退到 `index.html`

### 20. 日志与监控（建议）

- 前端日志：捕获全局错误（window.onerror / unhandledrejection），上报到日志平台
- 性能监控：使用 Web Vitals/Performance API 上报 FCP、LCP、CLS、TTI 等

### 21. 兼容性

- 现代浏览器（Chromium、Firefox、Safari 最新版），移动端适配
- 音频播放依赖 `<audio>` 能力，需 HTTPS/用户交互触发自动播放策略

### 22. 风险与限制

- 歌词功能目前为占位/注释，需与后端接口协调完成
- 依赖后端服务质量：API 可用性、鉴权、版权合规
- 代理与 CORS：开发环境通过代理解决，生产需后端配置 CORS 或同源部署

### 23. 迭代与规划（Roadmap）

- 完成歌词解析与高亮同步
- 增加离线缓存与渐进式应用（PWA）能力
- 增加播放器迷你栏/全屏动画与可视化
- 引入虚拟列表优化超大数据集
- 增强国际化：中/英切换与文案规范化
- 引入测试框架（Vitest/Playwright）并建立 CI

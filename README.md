# Vibe Music Client 🎵

## 介绍 📖

**Vibe Music Client** 是一款基于 **Vue 3**、**Vite 5**、**Pinia**、**Tailwind
CSS** 和 **Element Plus**
开发的现代化 Web 音乐播放器。本项目旨在提供美观、流畅且功能丰富的音乐播放体验，后端服务由

## 主要特性 ✨

本项目根据用户角色提供不同的功能：

### 游客 (未登录)

- **浏览音乐内容**: 可以浏览歌曲、歌手、歌单等。
- **音乐搜索与播放**: 可以通过关键词搜索音乐，并进行播放操作（支持核心播放控制）。
- **界面**: 支持暗黑模式切换。

### 用户 (需注册/登录)

- **包含游客所有功能**
- **用户认证**: 提供注册、登录、注销功能。
- **个人信息管理**: 编辑个人资料（如昵称、简介）并更换头像。
- **个性化推荐**: 基于用户的听歌历史和偏好，获取个性化音乐推荐。
- **评论与互动**: 对歌曲、歌单发表评论，并可以点赞。
- **内容管理**: 收藏喜爱的歌曲和歌单。
- **歌曲下载**: 支持将歌曲下载到本地。

## 技术栈 🛠️

- **前端框架**: [Vue 3](https://vuejs.org/)
- **构建工具**: [Vite 5](https://vitejs.dev/)
- **状态管理**: [Pinia](https://pinia.vuejs.org/)
- **UI 库**: [Element Plus](https://element-plus.org/)
- **CSS 框架**: [Tailwind CSS](https://tailwindcss.com/)
- **语言**: TypeScript

## 系统需求 ⚙️

- **Node.js**: `>=18.12.0`
- **pnpm**: `>=7`

## 安装与启动 🚀

 **安装依赖** (推荐使用 `pnpm`)

    ```bash
    pnpm install
    ```

  **配置环境变量**

    - 复制 `.env.development` 文件并重命名为 `.env.development.local`
      (推荐) 或直接修改 `.env.development`。
    - 修改文件中的 `VITE_APP_BASE_API` 为你本地运行或部署的 **Vibe Music
      Server** 后端服务地址。

    ```env
    # .env.development.local

    # Vibe Music Server API 地址 (示例)
    # 请确保替换为你的实际后端服务地址和端口
    VITE_APP_BASE_API = 'http://localhost:8080'
    ```

    - **注意**: 启动前端应用前，请确保你的 `Vibe Music Server`
      后端服务已经成功配置、启动并正在运行。

4.  **启动开发服务器**

    ```bash
    pnpm dev
    ```

    启动后，访问浏览器中显示的本地地址即可。

5.  **构建项目**

    ```bash
    # 构建生产环境
    pnpm build

    # 构建测试环境
    pnpm build:test
    ```

6.  **预览构建结果**

    ```bash
    # 预览生产环境构建
    pnpm preview

    # 预览测试环境构建
    pnpm preview:test
    ```

## 项目脚本 📜

- `pnpm dev`: 启动开发服务器。
- `pnpm build`: 构建生产版本。
- `pnpm preview`: 本地预览生产版本。
- `pnpm build:test`: 构建测试版本。
- `pnpm preview:test`: 本地预览测试版本。
- `pnpm lint`: 使用 ESLint 检查代码规范。
- `pnpm lint:fix`: 使用 ESLint 自动修复代码规范问题。
- `pnpm format`: 使用 Prettier 格式化代码。
- `pnpm type-check`: 使用 vue-tsc 进行 TypeScript 类型检查。

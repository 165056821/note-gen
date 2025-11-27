# CLAUDE.md

此文件为 Claude Code (claude.ai/code) 提供操作本代码库的指导。

## 项目概述

NoteGen 是一个跨平台的桌面应用，用于记录 Markdown 笔记，结合 AI 助手连接记录和写作。基于 Tauri、Next.js 15 和 Rust 构建，支持 Windows、macOS、Linux、iOS 和 Android 平台。

## 开发命令

### 前端开发
```bash
# 开发服务器（在 3456 端口运行）
pnpm dev

# 构建 Next.js 前端
pnpm build

# 代码检查
pnpm lint

# 启动生产服务器
pnpm start
```

### Tauri 桌面应用开发
```bash
# 开发模式（运行 Tauri 开发环境）
pnpm tauri dev

# 为当前平台构建桌面应用
pnpm tauri build

# 为所有平台构建（使用 GitHub Actions）
# 查看 .github/workflows/release.yml 了解 CI/CD 命令

# 移动端开发
pnpm tauri android dev
pnpm tauri ios dev
```

### 文档
```bash
# 构建文档
pnpm docs:build
```

## 架构概览

### 技术栈
- **前端框架**：Next.js 15 (App Router) + TypeScript + React 19
- **桌面框架**：Tauri 2.0（基于 Rust，替代 Electron）
- **样式方案**：Tailwind CSS + Radix UI 组件原语
- **状态管理**：Zustand stores
- **数据库**：SQLite（通过 Tauri SQL 插件）
- **构建工具**：Turbopack（Next.js 打包器）

### 项目结构

```
src/                          # Next.js 前端应用
├── app/                      # App Router 页面和功能
│   ├── page.tsx             # 平台检测和路由
│   ├── layout.tsx           # 根布局（包含 providers）
│   ├── core/                # 桌面端功能（记录、文章、图片、设置）
│   └── mobile/              # 移动端优化 UI
├── components/              # 可复用 React 组件
│   ├── ui/                  # shadcn/ui 组件（Radix UI 封装）
│   └── providers/           # Context providers
├── stores/                  # Zustand 状态管理
│   ├── useRecordStore.ts   # 记录状态
│   ├── useArticleStore.ts  # 文章/笔记状态
│   └── useImageStore.ts    # 图片资源状态
├── lib/                     # 工具函数和辅助函数
│   ├── sync/               # WebDAV 和 Git 同步
│   ├── imageHosting/       # 图片上传服务
│   ├── mcp/                # MCP（Model Context Protocol）
│   └── shortcut/           # 键盘快捷键
├── hooks/                   # 自定义 React hooks
├── i18n/                    # 国际化配置
└── db/                      # 数据库查询和模式

src-tauri/                   # Tauri 后端（Rust）
├── src/
│   ├── main.rs             # 桌面应用入口
│   ├── lib.rs              # 移动端应用入口
│   ├── screenshot.rs       # 截图功能
│   ├── webdav.rs           # WebDAV 同步实现
│   └── mcp.rs              # MCP 协议处理器
├── tauri.conf.json         # Tauri 配置
└── Cargo.toml              # Rust 依赖

messages/                    # 翻译文件
docs/                        # 文档站点
```

### 核心功能和流程

**桌面端流程**（`src/app/core/`）：
1. **记录面板 **：截图、粘贴剪贴板或输入文本
2. ** 文章面板 **：使用 Vditor 编写 Markdown 笔记
3. ** 图片面板 **：管理图片并支持 OCR 搜索
4. ** 设置面板 **：配置 AI、同步和偏好设置

** 移动端流程 **（`src/app/mobile/`）：
1. 基于聊天的优化界面
2. 简化的记录和写作流程

** 数据流程**：
1. 记录捕获 → SQLite 数据库
2. 文章 → 笔记文件夹中的 Markdown 文件
3. 图片 → 文件夹中组织并带 OCR 索引
4. 搜索 → 所有内容的模糊匹配
5. 同步 → WebDAV 或 Git 仓库

**AI 集成**：
- 内置免费 AI 模型（Qwen、GLM-4-VL 视觉模型）
- RAG（检索增强生成）支持
- MCP（模型上下文协议）支持外部工具

### 重要开发说明

**Tauri 相关**：
- 开发模式前端服务运行在 `http://localhost:3456`
- 生产环境前端构建到 `../out`
- 配置中启用全局 Tauri API
- Cargo.toml 中配置平台特定功能

**Next.js 配置**：
- 静态导出模式（`output: "export"`）
- 使用 next-intl 国际化
- 启用 Turbopack
- 路径别名配置（`@/*` → `src/*`）

**数据库**：
- 使用 Tauri SQL 插件的 SQLite
- 迁移文件在 `src/db/`
- 记录、文章和图片使用独立 stores

**状态管理模式**：
- 每个主要功能使用 Zustand stores（记录、文章、图片）
- Stores 同时处理 UI 状态和数据库操作
- 通过 SQLite 持久化

**样式方案**：
- Tailwind CSS 自定义主题
- Radix UI 原语（通过 shadcn/ui）
- 使用 next-themes 支持深色/浅色模式
- 自定义滚动条和动画

## 常见开发任务

### 添加新 UI 组件
组件使用 Radix UI 原语，通过 shadcn/ui 模式。新组件应放置在 `src/components/ui/`，遵循现有模式。

### 修改 AI 集成
AI 功能通过以下方式处理：
- 前端：`src/lib/` 中的 OpenAI SDK 集成
- 后端：`src-tauri/src/mcp.rs` 中的 MCP 协议支持
- 内置模型通过设置 UI 配置

### 数据库相关开发
数据库模式更改需要：
1. `src/db/` 中的 SQL 迁移
2. `src/stores/` 中 Zustand stores 的更新
3. Tauri SQL 插件配置的更新

### 添加翻译
翻译文件在 `messages/`：
- 使用 ICU 消息格式
- 每种语言的独立文件
- 与 next-intl 集成

### 测试同步功能
同步功能在以下位置实现：
- 前端：`src/lib/sync/`
- 后端：`src-tauri/src/webdav.rs`、`src-tauri/src/lib.rs`
- 使用 WebDAV 服务器或 Git 仓库测试

### 安全注意事项
- 开发灵活性考虑禁用 CSP
- 启用资源协议用于本地文件访问
- 配置平台特定权限
- API 密钥存储在 Tauri store（不提交到版本控制）

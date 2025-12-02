# FFBox 架构设计文档

## 📐 整体架构

本项目采用 **清洁架构（Clean Architecture）** 设计，结合 Wails 框架特性，实现前后端分离的桌面应用。

```
┌─────────────────────────────────────────────────────────┐
│                      Frontend (Vue 3)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   UI Layer   │  │  State Mgmt  │  │   Services   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                          ↕ Wails Bridge
┌─────────────────────────────────────────────────────────┐
│                    Backend (Go + Wails)                  │
│  ┌──────────────────────────────────────────────────┐  │
│  │              Interface/Adapter Layer              │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐ │  │
│  │  │ Controller │  │ Repository │  │   Bridge   │ │  │
│  │  └────────────┘  └────────────┘  └────────────┘ │  │
│  └──────────────────────────────────────────────────┘  │
│                          ↕                              │
│  ┌──────────────────────────────────────────────────┐  │
│  │                UseCase Layer                      │  │
│  │         (业务逻辑，工具核心功能)                    │  │
│  └──────────────────────────────────────────────────┘  │
│                          ↕                              │
│  ┌──────────────────────────────────────────────────┐  │
│  │                Domain Layer                       │  │
│  │         (领域模型，实体，接口定义)                  │  │
│  └──────────────────────────────────────────────────┘  │
│                          ↕                              │
│  ┌──────────────────────────────────────────────────┐  │
│  │           Infrastructure Layer                    │  │
│  │  (文件系统，数据库，外部服务，工具实现)              │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

## 📂 目录结构

```
ffbox/
├── .cursorrules              # 开发规范
├── .gitignore                # Git 忽略文件
├── LICENSE                   # 许可证
├── README.md                 # 项目说明
├── ARCHITECTURE.md           # 架构文档（本文件）
│
├── app/                      # Wails 应用配置
│   ├── app.go               # Wails 应用入口
│   └── main.go              # 主程序入口
│
├── internal/                 # 内部代码（不对外暴露）
│   │
│   ├── domain/              # 领域层（Domain Layer）
│   │   ├── entity/          # 实体定义
│   │   │   ├── tool.go      # 工具实体
│   │   │   └── user.go      # 用户实体（使用频率等）
│   │   └── repository/      # 仓储接口定义
│   │       ├── tool_repo.go
│   │       └── user_repo.go
│   │
│   ├── usecase/             # 用例层（UseCase Layer）
│   │   ├── tool/            # 工具相关用例
│   │   │   ├── list_tools.go
│   │   │   ├── open_tool.go
│   │   │   └── close_tool.go
│   │   └── user/            # 用户相关用例
│   │       └── update_usage.go
│   │
│   ├── adapter/             # 适配器层（Interface/Adapter Layer）
│   │   ├── controller/      # 控制器
│   │   │   ├── tool_controller.go
│   │   │   └── app_controller.go
│   │   ├── repository/      # 仓储实现
│   │   │   ├── tool_repo_impl.go
│   │   │   └── user_repo_impl.go
│   │   └── bridge/          # Wails Bridge 绑定
│   │       └── bridge.go
│   │
│   └── infrastructure/      # 基础设施层（Infrastructure Layer）
│       ├── storage/         # 存储实现
│       │   ├── file_storage.go
│       │   └── config_storage.go
│       └── tools/           # 工具实现
│           ├── base/        # 工具基类
│           │   └── base_tool.go
│           └── [tool_name]/ # 具体工具实现
│               ├── domain/  # 工具领域层
│               ├── usecase/ # 工具用例层
│               ├── adapter/ # 工具适配层
│               └── infrastructure/ # 工具基础设施层
│
├── frontend/                 # 前端代码
│   ├── src/
│   │   ├── assets/          # 静态资源
│   │   │   ├── icons/       # 图标
│   │   │   └── styles/      # 样式文件
│   │   │
│   │   ├── components/      # Vue 组件
│   │   │   ├── common/      # 通用组件
│   │   │   │   ├── SideBar.vue      # 侧边栏
│   │   │   │   ├── ToolBar.vue      # 工具栏
│   │   │   │   ├── ToolTabs.vue     # 工具选项卡
│   │   │   │   └── ToolSelector.vue # 工具选择器
│   │   │   └── tools/       # 工具组件
│   │   │       └── [tool_name]/     # 具体工具组件
│   │   │
│   │   ├── stores/          # 状态管理（Pinia）
│   │   │   ├── tool.store.ts
│   │   │   └── user.store.ts
│   │   │
│   │   ├── services/        # 服务层（与后端通信）
│   │   │   ├── tool.service.ts
│   │   │   └── api.service.ts
│   │   │
│   │   ├── utils/           # 工具函数
│   │   │   ├── request.ts
│   │   │   └── helpers.ts
│   │   │
│   │   ├── App.vue          # 根组件
│   │   └── main.ts          # 入口文件
│   │
│   ├── package.json
│   └── vite.config.ts
│
├── tools/                    # 工具文档和资源
│   └── [tool_name]/          # 具体工具目录
│       └── README.md        # 工具说明文档
│
└── wails.json                # Wails 配置文件
```

## 🏗️ 架构层次说明

### 1. Domain Layer (领域层)
- **职责**: 定义业务实体和接口
- **特点**: 最内层，不依赖任何外部框架
- **包含**:
  - 实体（Entity）定义
  - 仓储接口（Repository Interface）
  - 领域服务接口

### 2. UseCase Layer (用例层)
- **职责**: 实现业务逻辑
- **特点**: 依赖 Domain Layer，实现具体业务用例
- **包含**:
  - 工具管理用例（打开、关闭、列表）
  - 用户行为用例（使用频率统计）

### 3. Interface/Adapter Layer (接口适配层)
- **职责**: 连接内外层，处理输入输出
- **特点**: 依赖 UseCase Layer
- **包含**:
  - Controller: 处理前端请求
  - Repository Implementation: 实现仓储接口
  - Bridge: Wails 前后端通信桥接

### 4. Infrastructure Layer (基础设施层)
- **职责**: 实现具体技术细节
- **特点**: 最外层，实现所有接口
- **包含**:
  - 文件存储实现
  - 配置管理
  - 具体工具实现

## 🔄 数据流向

```
前端请求 → Bridge → Controller → UseCase → Repository → Infrastructure
                                                              ↓
前端响应 ← Bridge ← Controller ← UseCase ← Repository ← 数据存储
```

## 🧩 工具扩展机制

每个工具都遵循清洁架构，独立实现：

```
tools/[tool_name]/
├── domain/           # 工具领域模型
├── usecase/          # 工具业务逻辑
├── adapter/          # 工具适配器
└── infrastructure/   # 工具具体实现
```

工具通过统一的接口注册到主应用，实现插件化架构。

## 📦 依赖关系规则

1. **Domain** ← 不依赖任何层
2. **UseCase** ← 只依赖 Domain
3. **Adapter** ← 依赖 Domain 和 UseCase
4. **Infrastructure** ← 依赖 Domain（实现 Repository 接口）

## 🎨 前端架构

前端采用 Vue 3 Composition API + Pinia：

- **组件层**: 负责 UI 渲染
- **Store 层**: 管理应用状态
- **Service 层**: 与后端通信
- **Utils 层**: 工具函数

## 🔌 Wails Bridge

通过 Wails 的 Context 机制，前端可以调用后端方法：

```go
// 后端定义
func (a *App) GetTools() []Tool { ... }

// 前端调用
const tools = await window.go.main.App.GetTools()
```

## 📝 开发建议

1. **新增工具**: 在 `internal/infrastructure/tools/` 下创建新目录
2. **遵循层次**: 严格按照架构层次组织代码
3. **接口优先**: 先定义接口，再实现具体逻辑
4. **测试友好**: 每层都可以独立测试


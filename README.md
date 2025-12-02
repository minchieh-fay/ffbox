# FFBox - 工具百宝箱

一个基于 Wails 开发的跨平台桌面应用，集成了多个实用工具。

## 📋 项目信息

- **仓库地址**: https://github.com/minchieh-fay/ffbox
- **技术栈**: 
  - 后端: Go + Wails
  - 前端: Vue 3 + Element Plus
- **运行平台**: Windows / macOS
- **架构**: 清洁架构 (Clean Architecture)

## 🎯 项目特点

1. **模块化设计**: 每个工具独立开发，互不干扰
2. **统一界面**: 所有工具共享主窗口和侧边栏
3. **多实例支持**: 部分工具支持多实例运行（如 SSH 工具）
4. **智能排序**: 工具列表按使用频率自动排序

## 🖥️ 界面设计

### 主界面布局
- **左侧边栏（Bar）**: 
  - 显示当前已打开的工具图标
  - 支持右键菜单关闭工具
  - 支持拖拽调整工具顺序
  - 底部有 `+` 号按钮，用于启动新工具

- **主内容区**:
  - 显示当前激活的工具内容
  - 支持多实例的工具以选项卡（Tab）形式展示
  - 类似浏览器的多标签页体验

- **工具选择器**:
  - 点击 `+` 号弹出工具列表
  - 按用户使用频率排序
  - 支持搜索和分类

## 📁 项目结构

详见 [ARCHITECTURE.md](./ARCHITECTURE.md)

## 🛠️ 开发规范

详见 [.cursorrules](./.cursorrules)

### 命名规范示例

以播放器模块（`player`）为例：

- **Domain 层**: `player_entity.go`、`player_repository.go`
- **UseCase 层**: `player_usecase.go`、`player_open.go`
- **Adapter 层**: `player_controller.go`、`player_repo_impl.go`
- **Infrastructure 层**: `player_storage.go`、`player_impl.go`

所有模块相关文件必须包含模块名称，确保代码清晰可维护。

## 📝 文档说明

- 每个工具/插件都有独立的 README 文档
- 文档位置：
  - 推荐：放在对应工具目录下
  - 备选：项目根目录，使用命名区分（如：`README_播放器.md`）

## 🚀 开发计划

工具将分批实现，每个工具独立开发和维护。

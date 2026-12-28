---
name: godot-decoupled-architecture
description: Enforces decoupled scene architecture and visual-first `.tscn` composition when using `vino-godot-mcp` or building Godot projects. Prevents monolithic `main.tscn` files and purely code-generated UI/nodes so scenes remain editable in the Godot editor.
---

# Godot 解耦场景与架构规范（vino-godot-mcp 专用）

在使用 `vino-godot-mcp` 开发 Godot 项目时，**严禁将所有节点和 UI 塞进单一的 `main.tscn` 或全部通过 GDScript 代码在运行时动态生成**。必须采用模块化、可直接在 Godot 编辑器中可视化调整的解耦场景架构。

## 1. 核心原则

1. **禁止单一大一统场景**：`main.tscn` 仅作为入口/容器（如挂载主流程控制器、切换关卡与 UI 层），不得直接堆砌所有游戏实体与复杂 UI 节点。
2. **场景优先于纯代码生成（Scene-First）**：
   - 凡是可在编辑器中调整位置、大小、样式、层级的结构（HUD、主菜单、设置弹窗、角色、敌人、关卡区块、可复用组件），**必须**保存为独立的 `.tscn` 场景文件。
   - 使用 `vino-godot-mcp` 的场景构建工具（如 `scene_add_node`、`scene_add_visual_node`、`scene_set_ui_layout`、`scene_update_node_property`）搭建节点树与 UI 布局，而非在 `_ready()` 中用 `Label.new()`、`Button.new()`、`add_child()` 硬编码拼装界面。
   - 仅对真正动态的数量不定对象（如子弹、粒子、动态列表项）在运行时通过 `PackedScene.instantiate()` 实例化独立 `.tscn` 预制体。
3. **单一职责与目录分层**：
   - `scenes/main/`：入口场景与全局流程容器（如 `main.tscn`）。
   - `scenes/ui/`：独立 UI 场景（如 `hud.tscn`、`main_menu.tscn`、`pause_menu.tscn`、`dialog_box.tscn`）。
   - `scenes/entities/`：角色、敌人、道具、投射物等独立实体场景。
   - `scenes/levels/`：关卡或地图模块场景。
   - `scripts/`：与场景对应的脚本（或与 `.tscn` 同目录就近存放），保持脚本聚焦自身场景职责。
   - `resources/`：自定义 `Resource`（`.tres`）用于数据配置与状态解耦。

## 2. 场景与代码解耦规范

- **Signal Up, Call Down**：
  - 子场景通过 `signal` 向父场景/外部通知事件（如 `pressed`、`health_changed`、`level_completed`），使用 `scene_connect_signal` 或脚本内安全连接。
  - **禁止**在子场景中硬编码绝对路径或跨多层父节点调用（如 `get_node("/root/Main/UI/HUD")`）。
- **暴露可调参数（`@export`）**：
  - 数值、引用（`PackedScene`、`Resource`）、UI 文本/样式参数通过 `@export` 暴露到 Inspector，方便在编辑器中直接微调，可用 `script_update_export_default` 维护默认值。
- **UI 与业务逻辑分离**：
  - UI 场景只负责展示与发出交互信号，不直接处理游戏核心逻辑。
  - 根节点的 UI 布局、锚点（Anchors）、容器（`VBoxContainer`、`HBoxContainer`、`MarginContainer`）通过 `scene_set_ui_layout` 规范设置，确保在不同分辨率下可正常自适应且可在编辑器中拖拽微调。

## 3. 使用 `vino-godot-mcp` 的标准工作流

在动手修改或创建场景前，按以下步骤执行：

1. **先拆分子场景清单**：明确需要哪些独立 `.tscn`（例如：`hud.tscn`、`player.tscn`、`level_01.tscn`、`main.tscn`）。
2. **逐个构建独立子场景**：
   - 为每个子场景创建并完善其内部节点树、UI 布局与基础属性。
   - 为需要逻辑的子场景绑定独立脚本（`script_create`）。
3. **在父场景中组装**：
   - 使用 `scene_instantiate_scene` 将子场景实例化到 `main.tscn` 或关卡场景中，而不是把子场景的内部节点直接平铺复制进去。
   - 使用 `scene_connect_signal` 建立父子或同级间的信号连接。
4. **验证结构**：
   - 使用 `scene_get_tree` 检查场景树是否保持清晰的层次与引用关系，确认无冗余硬编码动态生成逻辑。

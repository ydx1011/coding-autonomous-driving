# 文档目录规范（Directory Convention）

> **所有工作流在生成 `.md` 文件时，必须遵守本目录规范。**
> 本文件为共享模块，被 `task.md`、`task_splitting.md`、`coding.md`、`integration.md` 等工作流引用。

---

## 目录结构总览

```
<项目根目录>/
├── docs/                                        # 需求文档根目录
│   └── <需求项目名>/                              # 每个需求独立一个目录
│       ├── api/                                  # API 接口任务文档
│       │   ├── <name>-task.md                    # 完整 API 文档（task 工作流产出）
│       │   ├── <name>-<module>-task.md            # 拆分后的子模块文档（task_splitting 产出）
│       │   └── <name>-shared-contract.md          # 跨模块共享契约（task_splitting 产出）
│       ├── plan/                                 # 编码实现方案
│       │   └── plan-<feature>.md                  # 方案文档（coding 工作流产出）
│       └── integration/                          # 集成验证报告
│           └── integration-report.md              # 集成报告（integration 工作流产出）
│
└── <目录名>_analysis.md                           # 项目分析文档（属于工程本身，不归入 docs/）
```

---

## 核心规则

### 1. 需求项目名（`<需求项目名>`）

- 每次开启一个新的需求任务时，**必须在工作流首步确认需求项目名**。
- 命名要求：小写英文 + 连字符，语义清晰。示例：`mall-order`、`user-center`、`payment-refund`。
- 同一需求的所有产出文档（API 文档、方案、契约、集成报告）都归入同一个 `docs/<需求项目名>/` 目录。

### 2. 确认与创建目录

在首次向某个需求目录写入文件时：
1. 检查 `docs/<需求项目名>/` 是否已存在。
2. **不存在** → 自动创建 `docs/<需求项目名>/api/`、`docs/<需求项目名>/plan/`、`docs/<需求项目名>/integration/` 三个子目录。
3. **已存在** → 直接使用，无需重建。

### 3. 各文档类型对应的目录

| 文档类型 | 存放目录 | 产出工作流 | 命名格式 |
|----------|---------|-----------|---------|
| 主 API 任务文档 | `docs/<需求项目名>/api/` | `task.md` | `<功能模块名>-task.md` |
| 子模块 API 文档 | `docs/<需求项目名>/api/` | `task_splitting.md` | `<主task名称>-<模块名称>-task.md` |
| 跨模块共享契约 | `docs/<需求项目名>/api/` | `task_splitting.md` | `<主task名称>-shared-contract.md` |
| 编码实现方案 | `docs/<需求项目名>/plan/` | `coding.md` | `plan-<功能简述>.md` |
| 集成验证报告 | `docs/<需求项目名>/integration/` | `integration.md` | `integration-report.md` |
| 项目分析文档 | 项目根目录 | `shared/project-analysis.md` | `<目录名称>_analysis.md` |

### 4. 项目分析文档不归入 docs/

`<目录名称>_analysis.md` 描述的是代码工程本身的结构和规范，不属于任何特定需求，始终放在 **项目根目录**。

---

## 工作流中的引用方式

各工作流在需要引用目录路径时，统一使用以下变量表示：

| 变量 | 含义 | 示例 |
|------|------|------|
| `{需求项目名}` | 用户确认的当前需求项目名 | `mall-order` |
| `{api_dir}` | `docs/{需求项目名}/api/` | `docs/mall-order/api/` |
| `{plan_dir}` | `docs/{需求项目名}/plan/` | `docs/mall-order/plan/` |
| `{integration_dir}` | `docs/{需求项目名}/integration/` | `docs/mall-order/integration/` |

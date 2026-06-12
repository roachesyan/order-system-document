# ETP AI Base Document — 设计资产仓库

> AI 辅助开发项目的文档模板库，覆盖从业务需求到测试报告的全生命周期文档。

---

## 目录结构

```
etp-ai-base-document/
├── brd/                业务需求文档（BRD）
├── prd/                产品需求文档（PRD）
├── design/             设计文档模板与实际设计文档（概要设计/前后端详细设计/数据库设计）
├── qa/                 质量保障（测试用例 + 测试报告）
├── deployment/         部署文档（预留）
└── README.md           本文件
```

---

## 各目录说明

### brd/ — 业务需求文档

业务流程设计和用户故事，是 PRD 和技术设计的上游输入。

| 文件 | 说明 |
|------|------|
| `BRD模板.md` | 通用 BRD 模板（9 个章节） |
| `xxx_User Story_list_V0.1.xlsx` | 用户故事列表清单 |

详见 [brd/README.md](./brd/README.md)

---

### prd/ — 产品需求文档

产品功能需求定义模板和使用指南。

| 文件 | 说明 |
|------|------|
| `template-guide.md` | PRD 模板使用指南 |

详见 [prd/README.md](./prd/README.md)

---

### design/ — 设计文档模板

设计文档模板与实际设计文档，覆盖系统设计全流程。

| 模板 | 文件路径 |
|------|----------|
| 概要设计 | `templates/概要设计模板.md` |
| 后端详细设计 | `templates/后端详细设计模板.md` |
| 前端详细设计 | `templates/前端详细设计模板.md` |
| 数据库设计 | `templates/数据库设计模板.md` |

详见 [design/README.md](./design/README.md)

---

### qa/ — 质量保障

测试用例和测试报告模板。

| 类别 | 模板 |
|------|------|
| 功能测试用例 | `testCase/template/测试用例模板.md` |
| 压力测试用例 | `testCase/template/压力测试用例模板.md` |
| 功能测试报告 | `testReport/template/测试报告模板.md` |
| 压力测试报告 | `testReport/template/压力测试报告模板.md` |

详见 [qa/README.md](./qa/README.md)

---

### deployment/ — 部署文档

部署方案、环境配置、CI/CD 流程文档（预留目录）。

---

## 文档编写流程

```mermaid
graph TD
    BRD[BRD 业务需求] --> PRD[PRD 产品需求]
    PRD --> Design[设计文档]
    Design --> Code[编码实现]
    Code --> QA[测试]
    QA --> Deploy[部署上线]
```

---

## 与 AI 工具配合使用

这些模板设计为 AI 友好格式（Markdown + Mermaid），可在 AI 开发工具中直接引用：

```
请参考 design/templates/后端详细设计模板.md 的格式，
为"订单管理"模块生成后端详细设计文档。
```

支持的 AI 工具：Kiro、Claude Code、Trae、Cursor 等。

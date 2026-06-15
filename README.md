# UDAF — 通用文档分析框架 (AgentSkill)

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![AgentSkills](https://img.shields.io/badge/AgentSkills-Standard-green.svg)](https://github.com/AgentSkills/spec)

**UDAF (Universal Document Analysis Framework)** 是一个结构化的文档分析框架，通过标准化的识别→拆解→评价→输出流程，将任何类型的文档转化为可操作的分析结果。

## 🎯 适用场景

当你需要以下操作时使用 UDAF：
- 分析、拆解、剖析、评价任何类型的文档
- 识别合同风险、PRD完整性、通知要点
- 提取关键信息、判断文档质量
- 只要用户说"分析这个文档""拆解这份文件""这份合同有什么风险""帮我提炼核心要点"，就应该触发此 Skill

## 📋 支持的文档类型

| 类型 | 本质 | 适用文档 |
|------|------|---------|
| 信息传递型 | 传达信息 | 通知、公告、邮件、通报、备忘录 |
| 规则约束型 | 规范行为 | 制度、规范、合同、法律文书 |
| 执行操作型 | 指导操作 | SOP、手册、指南、部署文档 |
| 方案设计型 | 描述方案 | PRD、设计、架构、商业计划书 |
| 数据证明型 | 证明事实 | 财报、审计报告、票据、证件 |
| 研究决策型 | 产生结论 | 论文、白皮书、研究报告 |
| 认知沉淀型 | 记录认知 | 笔记、日记、博客、复盘 |

**AI 文档专项**：还支持分析 Prompt、Agent Skill、MCP 文档、Workflow 等 AI 相关文档。

## 🚀 安装方式

本项目支持 **全局安装** 和 **项目安装** 两种方式，请根据需求选择：

### 方式一：全局安装

适用于所有项目都可使用 UDAF Skill 的场景。

**Claude Code：**
```bash
# 克隆仓库
git clone https://github.com/yay0128/skill-udaf.git

# 创建全局 Skill 目录并复制
mkdir -p ~/.claude/skills
cp -r skill-udaf ~/.claude/skills/skill-udaf
```

**Codex：**
```bash
# 克隆仓库
git clone https://github.com/yay0128/skill-udaf.git

# 创建全局 Skill 目录并复制
mkdir -p ~/.codex/skills
cp -r skill-udaf ~/.codex/skills/skill-udaf
```

**OpenCode / OpenClaw：**
```bash
skill install udaf
```

**Gemini CLI：**
```bash
activate_skill udaf
```

---

### 方式二：项目安装

适用于只在特定项目中使用 UDAF 的场景，不影响其他项目。

```bash
# 进入你的项目目录
cd your-project

# 克隆仓库作为子模块（可选）或直接复制
git clone https://github.com/yay0128/skill-udaf.git

# 创建项目级 Skill 配置
mkdir -p .claude/skills
ln -s skill-udaf .claude/skills/skill-udaf
```

**Claude Code 项目结构：**
```
your-project/
├── .claude/
│   └── skills/
│       └── skill-udaf → ../../skill-udaf  (符号链接)
├── skill-udaf/        ← Skill 源码
│   ├── SKILL.md
│   └── references/
└── CLAUDE.md           ← 可选：添加项目说明
```

**Codex 项目结构：**
```
your-project/
├── .codex/
│   └── skills/
│       └── skill-udaf → ../../skill-udaf  (符号链接)
├── skill-udaf/        ← Skill 源码
│   ├── SKILL.md
│   └── references/
└── CODEX.md            ← 可选：添加项目说明
```

**两种安装方式对比：**

| | 全局安装 | 项目安装 |
|--|--------|---------|
| 作用域 | 所有项目生效 | 仅当前项目生效 |
| 影响范围 | 修改影响全局 | 不影响其他项目 |
| 卸载方式 | 删除全局目录 | 删除项目符号链接 |
| 适用场景 | 通用工具、所有项目 | 项目定制、团队共享 |

---

### 方式三：从 ClawHub 安装

```bash
# OpenCode / OpenClaw
skill install udaf

# Gemini CLI
activate_skill udaf
```

### 使用方法

安装后，只要触发条件满足，Skill 会自动加载并引导分析流程：

1. **文档识别** — 判断文档类型和目的
2. **文档拆解** — 按类型选择拆解方法
3. **文档评价** — 五维评分 (完整性/清晰度/逻辑性/可执行性/风险度)
4. **标准输出** — 统一五层结构输出

## 📁 项目结构

```
skill-udaf/
├── SKILL.md                          # 主 Skill 文件（含 Frontmatter）
├── references/
│   ├── udaf-framework.md              # UDAF 框架详解
│   ├── type1-info-transfer.md        # 信息传递型文档拆解法
│   ├── type2-rule-constraint.md       # 规则约束型文档拆解法
│   ├── type3-execution-operation.md   # 执行操作型文档拆解法
│   ├── type4-solution-design.md      # 方案设计型文档拆解法
│   ├── type5-data-proof.md           # 数据证明型文档拆解法
│   ├── type6-research-decision.md    # 研究决策型文档拆解法
│   ├── type7-cognition-sediment.md   # 认知沉淀型文档拆解法
│   ├── ai-docs-ctoe.md               # AI 文档 CTOE 模型
│   ├── output-templates.md           # 标准输出模板库
│   └── codex-tools.md                # Codex 工具映射参考
├── assets/                           # 资源文件（预留）
├── README.md                         # 本文件
└── LICENSE                           # MIT 许可证
```

## 📊 五维评分体系

| 维度 | 0分 | 5分 |
|------|-----|-----|
| 完整性 | 关键信息大面积缺失 | 所有必要信息齐全 |
| 清晰度 | 表述混乱、歧义严重 | 表述精准、无歧义 |
| 逻辑性 | 逻辑矛盾、前后冲突 | 逻辑严密、自洽完整 |
| 可执行性 | 无法执行、纯理论 | 可直接执行 |
| 风险度 | 高风险、多处隐患 | 风险可控 |

**评分等级**：21-25=A | 16-20=B | 11-15=C | 6-10=D | 0-5=E

## 🔧 分析方法概览

### 七种专属拆解方法

1. **5W1H法** — 信息传递型：Who/What/When/Where/Why/How
2. **规则边界法** — 规则约束型：权利/义务/禁止/后果
3. **流程节点法** — 执行操作型：前置条件/操作步骤/检查点/异常处理/回滚方案
4. **方案论证法** — 方案设计型：问题定义/方案逻辑/实现路径/验收标准/风险评估/替代方案
5. **证据链法** — 数据证明型：来源验证/数据完整性/内部一致性/外部一致性/异常识别
6. **论证链法** — 研究决策型：论点/论据/论证/反论证/局限性
7. **认知提炼法** — 认知沉淀型：事实/感知/提炼/应用

### AI 文档 CTOE 模型

对 AI 相关文档（Prompt/Agent Skill/MCP/Workflow），额外评估：
- **C** — Context（上下文）：背景信息是否充分
- **T** — Task（任务目标）：任务是否具体明确
- **O** — Output（输出格式）：格式要求是否清晰
- **E** — Evaluation（验收标准）：标准是否可量化

## 📝 标准输出格式

无论什么文档类型，最终输出统一的五层结构：

```markdown
## 一句话总结
[用一句话概括文档的核心内容]

## 核心要点
1. [要点1]
2. [要点2]
...

## 风险提示
1. 🔴 [高风险项]
2. 🟡 [中风险项]
3. 🟢 [低风险项]

## 行动建议
1. [建议1 — 具体可执行]
2. [建议2 — 具体可执行]
...

## 后续跟踪
| 事项 | 时间节点 | 责任人 | 状态 |
|------|---------|--------|------|
```

## 🛠️ 开发说明

本项目遵循 [AgentSkills 开放规范](https://github.com/AgentSkills/spec)：

- **SKILL.md** — 必需的核心说明文档，采用 YAML Frontmatter + Markdown 格式
- **references/** — 可选参考资料目录
- **assets/** — 可选资源文件目录

三层加载机制：
1. **Metadata** — name + description，始终加载
2. **SKILL.md Body** — 触发后加载，建议 <5000 词
3. **Bundled Resources** — 按需加载，无大小限制

## 📜 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！如果你有改进建议或发现了问题，请随时与我们联系。

## 📚 相关资源

- [AgentSkills 规范](https://github.com/AgentSkills/spec)
- [ClawHub - Skill 市场](https://clawhub.dev)
- [Claude Code](https://claude.com/claude-code) - Anthropic 官方 CLI 工具
- [Codex](https://codex.ai) - OpenAI AI 编程助手
- [OpenCode](https://opencode.dev) - SST 出品的开源编码 Agent
- [OpenClaw](https://openclaw.dev) - 多通道 AI 网关
- [Gemini CLI](https://ai.google.dev) - Google 官方 CLI 工具
- [Cursor](https://cursor.sh) - AI 驱动的代码编辑器
- [Junie](https://jetbrains.com/junie) - JetBrains AI 编码助手

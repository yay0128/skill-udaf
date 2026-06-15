# Codex 工具映射

本文档列出 Claude Code 工具在 Codex 中的等效工具，供跨平台开发参考。

## 工具映射表

| Claude Code | Codex | 说明 |
|------------|-------|------|
| `Skill` | `skill` | 加载并执行 Skill |
| `Bash` | `bash` / `shell` | 执行命令 |
| `Read` | `read` | 读取文件 |
| `Edit` | `edit` | 编辑文件 |
| `Write` | `write` | 写入文件 |
| `Grep` | `grep` | 搜索文件内容 |
| `Glob` | `find` / `ls` | 查找文件 |
| `WebFetch` | `web_fetch` | 获取网页内容 |
| `WebSearch` | `web_search` | 搜索网页 |
| `TodoWrite` | `todo_write` | 管理任务列表 |

## Skill 安装路径

### Claude Code
```
~/.claude/skills/
```

### Codex
```
~/.codex/skills/
```

## 安装示例

```bash
# 在 Codex 中安装 skill-udaf
mkdir -p ~/.codex/skills
cp -r skill-udaf ~/.codex/skills/
```

## 触发 Skill

### Claude Code
使用 `Skill` 工具调用

### Codex
使用 `skill` 工具调用，参数相同
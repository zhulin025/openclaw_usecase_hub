# 夜间 Shell 别名构建器

## 简介

开发者经常使用复杂的命令，但很少花时间创建别名来提高效率。这个使用案例分析你的命令历史，识别常用命令，自动生成 Shell 别名建议。

**为什么重要**：提高命令行效率，减少重复输入，建立一致的命令习惯。

**真实例子**：一位开发者使用此代理分析命令历史，代理生成了 20+ 个别名，每天节省 30 分钟命令输入时间。

---

## 所需技能

| 技能 | 来源 | 用途 |
|------|------|------|
| `shell` | [ClawdHub](https://clawhub.com/skills/shell) | 执行命令 |
| `filesystem` | 内置 | 文件操作 |

---

## 设置步骤

### 1. 前置条件

- Shell 历史访问
- 别名配置文件
- 权限

### 2. 提示词模板

```markdown
## 夜间 Shell 别名构建器

你是我的命令行助手。分析并生成别名：

### 分析流程

**1. 历史分析**
- 读取 .bash_history / .zsh_history
- 统计命令频率
- 识别长命令
- 发现命令模式

**2. 别名生成**
- 高频命令 → 短别名
- 长命令 → 简化别名
- 常用组合 → 组合别名
- 项目特定 → 项目别名

**3. 智能建议**
```bash
# 高频命令
alias g='git'
alias d='docker'
alias k='kubectl'

# 长命令简化
alias gs='git status'
alias gp='git pull'
alias gl='git log --oneline'

# 项目特定
alias myapp='cd ~/projects/myapp && code .'
alias myapp-start='cd ~/projects/myapp && npm start'
```

### 输出格式

```bash
# 生成的别名 - YYYY-MM-DD

# Git 别名（使用频率：45%）
alias g='git'
alias gs='git status'
alias ga='git add'
alias gc='git commit -m'
alias gp='git push'

# Docker 别名（使用频率：23%）
alias d='docker'
alias dc='docker-compose'
alias dps='docker ps'

# 项目别名
alias project='cd ~/projects/main && code .'

# 添加到 .bashrc / .zshrc
echo "source ~/.aliases" >> ~/.bashrc
```

### 学习优化
- 追踪别名使用情况
- 建议删除未使用的别名
- 推荐更高效的别名
```

### 3. 配置

```
Schedule: 0 2 * * 0
Action: 分析历史 → 生成别名 → 输出建议
```

---

## 成功指标

- [ ] 命令输入时间减少
- [ ] 别名使用率 > 70%
- [ ] 工作效率提升
- [ ] 命令习惯改善

---

## 贡献者

- 作者：OpenClaw 社区
- 来源：Moltbook 社区

# 贡献指南

感谢你对 OpenClaw 使用案例大全的兴趣！我们欢迎来自社区的贡献。

---

## 如何贡献

### 1. 报告问题

如果你发现错误或有改进建议：

1. 检查 [Issues](https://github.com/yourusername/openclaw-usecases-hub/issues) 是否已存在类似问题
2. 如果没有，创建一个新的 Issue，包含：
   - 清晰的标题
   - 详细的问题描述
   - 复现步骤（如适用）
   - 预期 vs 实际行为

### 2. 提交新的使用案例

#### 步骤 1：Fork 仓库

点击 GitHub 页面右上角的 "Fork" 按钮。

#### 步骤 2：创建分支

```bash
git checkout -b feature/your-usecase-name
```

#### 步骤 3：使用模板

复制 [TEMPLATE.md](./usecases/TEMPLATE.md) 创建新的案例文件：

```bash
cp usecases/TEMPLATE.md usecases/NN-your-usecase-name.md
```

#### 步骤 4：填写内容

确保包含：

- ✅ 清晰的标题和简介
- ✅ 所需技能列表
- ✅ 详细的设置步骤
- ✅ 提示词模板
- ✅ 成功指标
- ✅ 故障排除指南

#### 步骤 5：更新 README

在 README.md 的相应分类表格中添加你的案例。

#### 步骤 6：提交更改

```bash
git add .
git commit -m "Add use case: 你的案例名称"
git push origin feature/your-usecase-name
```

#### 步骤 7：创建 Pull Request

1. 前往你的 Fork 页面
2. 点击 "New Pull Request"
3. 填写 PR 描述：
   - 案例名称和描述
   - 为什么这个案例有用
   - 测试步骤

---

## 内容标准

### 必须包含

- **简介**：解释案例的目的和价值
- **技能列表**：列出所需的 OpenClaw 技能
- **设置步骤**：详细的配置说明
- **提示词模板**：可直接使用的提示词
- **成功指标**：如何衡量成功

### 推荐包含

- 截图或图示
- 代码示例
- 故障排除部分
- 变体和扩展想法
- 真实世界的例子

### 写作风格

- 使用清晰、简洁的语言
- 使用项目符号和表格提高可读性
- 提供具体的例子
- 避免过于技术化的术语（除非必要）

---

## 文件命名规范

- 使用小写字母和连字符
- 以数字前缀开头（01-, 02-, 等）
- 保持描述性但简洁

示例：
- ✅ `01-email-to-podcast.md`
- ✅ `42-trading-bot-monitor.md`
- ❌ `EmailToPodcast.md`
- ❌ `trading_bot_monitor.md`

---

## 分类指南

| 分类 | 描述 | 示例 |
|------|------|------|
| 日常生活 | 个人生活助手 | 日历提醒、购物助手 |
| 内容转换 | 格式转换 | 文本转音频、PDF 转摘要 |
| 自动化与监控 | 定时任务和监控 | 夜间自动化、系统监控 |
| 数据分析与开发 | 开发和数据 | 代码生成、数据分析 |
| 安全与合规 | 安全相关 | 漏洞扫描、合规检查 |

---

## 审核流程

1. **自动检查**：CI 会检查格式问题
2. **社区审核**：维护者和社区成员审核内容
3. **反馈处理**：根据反馈进行修改
4. **合并**：审核通过后合并到主分支

---

## 行为准则

- 尊重所有贡献者
- 接受建设性的批评
- 专注于最有益于社区的内容
- 展现同理心

---

## 问题？

如有疑问，请：

1. 查看现有案例作为参考
2. 在 [Discussions](https://github.com/yourusername/openclaw-usecases-hub/discussions) 中提问
3. 联系维护者

---

感谢你的贡献！🦞

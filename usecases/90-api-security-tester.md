# API 安全测试器

## 简介

API 是系统的关键入口，需要定期安全测试。这个使用案例自动测试 API 安全性，识别漏洞，验证认证授权，并生成安全报告。

**为什么重要**：保护 API 免受攻击，确保数据安全，符合安全标准。

**真实例子**：一家公司使用此代理测试其 API，发现了 SQL 注入和权限绕过漏洞，及时修复避免了数据泄露。

---

## 所需技能

| 技能 | 来源 | 用途 |
|------|------|------|
| `api_testing` | [ClawdHub](https://clawhub.com/skills/api) | API 测试 |
| `security` | [ClawdHub](https://clawhub.com/skills/security) | 安全测试 |
| `vulnerability` | [ClawdHub](https://clawhub.com/skills/vuln) | 漏洞扫描 |

---

## 设置步骤

### 1. 前置条件

- API 文档
- 测试账号
- 测试环境

### 2. 提示词模板

```markdown
## API 安全测试器

你是我的安全测试员。测试 API 安全性：

### 测试项目

**认证测试**
- 弱密码测试
- 暴力破解防护
- Token 过期
- 会话管理

**授权测试**
- 水平越权
- 垂直越权
- IDOR 漏洞
- 权限绕过

**输入验证**
- SQL 注入
- XSS 攻击
- 命令注入
- 路径遍历

**敏感数据**
- 数据泄露
- 加密传输
- 日志脱敏
- 错误信息

### 测试报告

```
🔒 API 安全测试报告 - YYYY-MM-DD

📊 概览
- 测试端点：XX 个
- 发现问题：XX 个
- 高危漏洞：XX 个
- 中危漏洞：XX 个

🚨 高危漏洞
1. [端点] - [漏洞类型]
   描述：[描述]
   影响：[影响]
   修复：[建议]

⚠️ 中危漏洞
1. [端点] - [漏洞类型]
   描述：[描述]
   修复：[建议]

✅ 通过测试
- [端点] - 安全

📋 修复优先级
1. [漏洞] - 立即修复
2. [漏洞] - 本周修复
```

### 修复建议

**SQL 注入**
```python
# 使用参数化查询
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
```

**权限控制**
```python
# 验证用户权限
if not user.has_permission('resource', 'read'):
    return 403
```
```

### 3. 配置

```
Schedule: 0 3 * * 0
Action: 扫描 API → 测试漏洞 → 生成报告 → 发送通知
```

---

## 成功指标

- [ ] 高危漏洞零遗留
- [ ] API 安全评分 > 90
- [ ] 安全事件零发生
- [ ] 合规检查通过

---

## 贡献者

- 作者：OpenClaw 社区
- 来源：Moltbook 社区

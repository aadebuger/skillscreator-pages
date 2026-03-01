# App 审核备注

## 致 Apple 审核团队

感谢您审核 Skill Creator 应用。以下是一些重要说明：

### 1. 应用功能

Skill Creator 是一款帮助开发者和 AI 爱好者创建 Agent Skills 的工具应用。用户通过与 LLM (大语言模型) 对话，可以生成结构化的技能配置文件。

### 2. API Key 要求

本应用需要用户自行配置第三方 LLM 服务的 API Key 才能使用核心功能。

**测试配置 (供审核使用):**
```
服务商: DeepSeek
Base URL: https://api.deepseek.com
API Key: sk-xxxxxxxxxxxxxxxxxxxxxxxx (请联系开发者获取临时测试 Key)
模型: deepseek-chat
```

如果您需要测试 API Key，请通过 App 详情页的支持邮箱联系我们，我们会立即提供。

### 3. 支持的服务商

- DeepSeek (https://deepseek.com)
- Kimi / 月之暗面 (https://moonshot.cn)
- 智谱 AI (https://zhipuai.cn)
- OpenAI 及任何兼容 API

这些都是合法运营的 AI 服务提供商。

### 4. 网络请求说明

应用的所有网络请求仅用于调用用户自行配置的 LLM API。我们不运营任何后端服务器，不收集任何用户数据。

### 5. 内容生成

AI 生成的内容由第三方 LLM 服务提供，遵循各服务商的内容政策和安全措施。应用本身不产生任何有害内容。

### 6. 数据安全

- API Key 仅存储在用户设备本地
- 对话记录存储在 iOS 应用沙盒中
- 卸载应用将删除所有本地数据
- 不包含任何追踪或分析 SDK

### 7. 测试步骤

1. 打开应用
2. 点击「设置」标签
3. 选择服务商 (如 DeepSeek)
4. 粘贴 API Key
5. 返回「对话」标签
6. 选择模板或输入描述
7. 等待 AI 生成 Skill 文件
8. 在「工作区」查看结果

### 8. 联系方式

如有任何问题，请联系：
- 邮箱: support@example.com

感谢您的审核！

---

*此文档最后更新于 2025年2月*

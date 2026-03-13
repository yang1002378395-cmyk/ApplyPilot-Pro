# ApplyPilot Pro 中文文档

> 自动投简历 AI - 让找工作变成全自动

---

## 📖 目录

1. [简介](#简介)
2. [快速开始](#快速开始)
3. [功能特性](#功能特性)
4. [安装指南](#安装指南)
5. [使用教程](#使用教程)
6. [配置说明](#配置说明)
7. [常见问题](#常见问题)

---

## 简介

ApplyPilot Pro 是一个全自动求职助手，可以：

- 🔍 **自动发现工作** - 在 10+ 招聘网站搜索匹配的职位
- 📊 **智能打分** - 用 AI 评估职位匹配度
- 📝 **自动定制简历** - 根据职位要求优化简历
- 📧 **生成求职信** - 个性化求职信
- 🚀 **一键投递** - 自动填写表单、上传简历

**Pro 版增强**：
- 🇨🇳 完整中文支持
- 🏢 国内招聘网站（BOSS直聘、拉勾、猎聘）
- 🎨 Web 管理面板
- 📊 数据看板

---

## 快速开始

### 30 秒快速安装

```bash
pip install applypilot-pro
applypilot init --cn
applypilot run
```

### 5 分钟上手教程

#### 步骤 1：安装

```bash
pip install applypilot-pro
```

#### 步骤 2：初始化

```bash
applypilot init --cn
```

向导会询问：
- 你的姓名、邮箱、电话
- 目标职位（如：软件工程师）
- 工作地点（如：北京、上海、远程）
- 简历路径

#### 步骤 3：配置搜索

编辑 `~/.applypilot/searches.yaml`:

```yaml
queries:
  - query: "Python 工程师"
    tier: 1
  - query: "后端开发"
    tier: 1
  - query: "全栈工程师"
    tier: 2

locations:
  - location: "北京"
    remote: false
  - location: "上海"
    remote: false
  - location: "远程"
    remote: true

boards:
  - boss        # BOSS直聘（Pro 版专属）
  - lagou       # 拉勾网（Pro 版专属）
  - liepin      # 猎聘（Pro 版专属）
  - indeed
  - linkedin
```

#### 步骤 4：运行

```bash
# 自动发现 + 打分 + 投递
applypilot run

# 或分步执行
applypilot discover   # 只发现工作
applypilot score      # 只打分
applypilot apply      # 只投递
```

#### 步骤 5：查看结果

```bash
# 命令行查看
applypilot stats

# Web 看板（Pro 版专属）
applypilot dashboard
```

---

## 功能特性

### 核心功能

| 功能 | 描述 | Pro 版增强 |
|------|------|-----------|
| 工作发现 | 10+ 招聘网站自动搜索 | ✅ 国内网站支持 |
| 智能打分 | AI 评估匹配度 | ✅ 优化打分算法 |
| 简历定制 | 根据职位优化简历 | ✅ 更精准的匹配 |
| 求职信 | 自动生成求职信 | ✅ 中文模板 |
| 一键投递 | 自动填写表单、上传 | ✅ 支持更多 ATS |

### Pro 版专属功能

- 🇨🇳 **中文支持** - 完整中文界面和文档
- 🏢 **国内招聘网站** - BOSS直聘、拉勾、猎聘、智联、前程无忧
- 🎨 **Web UI** - 可视化管理简历和投递
- 📊 **数据看板** - 投递统计、成功率分析
- 🔄 **多账号** - 支持多个招聘网站账号
- 🐛 **Bug 修复** - 修复所有已知问题

---

## 安装指南

### 系统要求

| 组件 | 要求 |
|------|------|
| Python | 3.10+ |
| Chrome | 最新版本 |
| 操作系统 | macOS / Linux / Windows |

### 安装方式

#### 方式一：pip 安装（推荐）

```bash
pip install applypilot-pro
```

#### 方式二：源码安装

```bash
git clone https://github.com/yang1002378395-cmyk/ApplyPilot-Pro.git
cd ApplyPilot-Pro
pip install -e .
```

---

## 使用教程

### 基本用法

```bash
# 初始化配置
applypilot init --cn

# 运行完整流程（发现 → 打分 → 投递）
applypilot run

# 分步执行
applypilot discover   # 发现工作
applypilot score      # 打分
applypilot tailor     # 定制简历
applypilot apply      # 投递

# 查看统计
applypilot stats

# Web 看板
applypilot dashboard
```

### 高级用法

#### 只投递高匹配度职位

```bash
applypilot run --min-score 80
```

#### 限制投递数量

```bash
applypilot run --max-applications 50
```

#### 排除某些公司

```bash
applypilot run --exclude-companies "某公司,另一公司"
```

#### 使用代理

```yaml
# ~/.applypilot/searches.yaml
proxy: "http://127.0.0.1:7890"
```

---

## 配置说明

### 配置文件结构

```
~/.applypilot/
├── profile.json          # 个人信息
├── resume.txt            # 纯文本简历
├── resume.pdf            # PDF 简历
├── searches.yaml         # 搜索配置
└── .env                  # API 密钥
```

### 个人信息（profile.json）

```json
{
  "name": "张三",
  "email": "zhangsan@example.com",
  "phone": "+86 138-0000-0000",
  "linkedin": "https://linkedin.com/in/zhangsan",
  "github": "https://github.com/zhangsan",
  "target_titles": ["软件工程师", "后端开发"],
  "experience_years": 5
}
```

### 搜索配置（searches.yaml）

```yaml
queries:
  - query: "Python 工程师"
    tier: 1
  - query: "后端开发"
    tier: 1
  - query: "全栈工程师"
    tier: 2

locations:
  - location: "北京"
    remote: false
  - location: "上海"
    remote: false
  - location: "远程"
    remote: true

boards:
  - boss        # BOSS直聘
  - lagou       # 拉勾网
  - liepin      # 猎聘
  - indeed
  - linkedin

defaults:
  results_per_site: 100
  hours_old: 72
  min_score: 70
```

### API 密钥（.env）

```bash
# OpenAI API（用于简历定制、求职信生成）
OPENAI_API_KEY=sk-xxx

# 或使用 DeepSeek（更便宜）
DEEPSEEK_API_KEY=sk-xxx
```

---

## 常见问题

### Q: 如何配置 OpenAI API？

A: 创建 `~/.applypilot/.env` 文件：

```bash
OPENAI_API_KEY=sk-xxx
```

或使用 DeepSeek（更便宜）：

```bash
DEEPSEEK_API_KEY=sk-xxx
```

### Q: 为什么投递失败？

A: 检查以下几点：
1. Chrome 是否已安装
2. 网络是否正常
3. 招聘网站是否需要登录

查看日志：

```bash
tail -f ~/.applypilot/logs/applypilot.log
```

### Q: 如何支持更多招聘网站？

A: Pro 版已支持国内主流招聘网站：
- BOSS直聘
- 拉勾网
- 猎聘
- 智联招聘
- 前程无忧

### Q: 可以同时投递多个职位吗？

A: 可以，ApplyPilot 会并行处理多个投递任务。

### Q: 如何避免投递重复职位？

A: ApplyPilot 会自动去重，已投递的职位不会重复投递。

---

## 技术支持

### 📚 文档资源

- **GitHub**: https://github.com/yang1002378395-cmyk/ApplyPilot-Pro
- **Wiki**: https://github.com/yang1002378395-cmyk/ApplyPilot-Pro/wiki
- **Issues**: https://github.com/yang1002378395-cmyk/ApplyPilot-Pro/issues

### 💬 社区支持

- **微信交流群**: [扫描二维码]
- **Discord**: https://discord.gg/openclaw

### 📧 商业支持

- **企业定制**: ¥999-2999
- **技术培训**: ¥499/小时
- **专属支持**: ¥1999/月

---

**更新**: 2026-03-14
**作者**: OpenClaw Pro Team
**许可证**: MIT

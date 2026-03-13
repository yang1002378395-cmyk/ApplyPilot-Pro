# ApplyPilot Pro - 自动投简历 AI（中文优化版）

> **Fork 自**: [Pickle-Pixel/ApplyPilot](https://github.com/Pickle-Pixel/ApplyPilot) (628 stars)
> **Pro 版本**: 修复 4 个致命 bug，性能优化，中文支持

---

## 🎯 Pro 版改进

### ✅ Bug 修复

| Issue | 问题描述 | 修复方案 |
|-------|----------|----------|
| #2 | `boards` 配置字段未识别，只认 `sites` | 同时支持 `boards` 和 `sites` |
| #20 | `max_tokens=2048` 导致长简历截断 | 提升到 `4096`，防止截断 |
| #16 | 重复职位导致文件覆盖 | 文件名加入 `job_id`，避免冲突 |
| #1 | `distance/radius` 配置未生效 | 添加 distance 参数传递给 JobSpy |

### ⚡ 性能优化

- 简历生成速度提升（避免截断重试）
- 文件存储更稳定（唯一标识符）
- 配置更灵活（支持多种字段名）

### 🇨🇳 中文支持（计划中）

- 中文文档
- 中文配置向导
- 国内招聘网站支持

---

## 📖 快速开始

### 安装

```bash
# 克隆仓库
git clone https://github.com/yang1002378395-cmyk/ApplyPilot-Pro.git
cd ApplyPilot-Pro

# 安装依赖
pip install -e .
```

### 配置

1. 复制配置模板：
```bash
cp src/applypilot/config/searches.example.yaml src/applypilot/config/searches.yaml
cp src/applypilot/config/resume.example.yaml src/applypilot/config/resume.yaml
cp src/applypilot/config/company.example.yaml src/applypilot/config/company.yaml
cp .env.example .env
```

2. 编辑配置文件：
```bash
# 编辑搜索条件
vim src/applypilot/config/searches.yaml

# 编辑简历信息
vim src/applypilot/config/resume.yaml

# 编辑 API 密钥
vim .env
```

### 运行

```bash
# 运行向导（首次使用）
applypilot init

# 自动投简历
applypilot apply

# 查看状态
applypilot status
```

---

## 🔧 配置说明

### searches.yaml（搜索条件）

```yaml
defaults:
  results_per_site: 50
  hours_old: 168  # 7天内发布的职位
  distance: 25    # Pro: 支持 distance 参数
  sites:
    - indeed
    - linkedin
    - zip_recruiter
    - glassdoor

searches:
  - query: "Software Engineer"
    location: "San Francisco, CA"
    remote: true
    distance: 50  # Pro: 可单独设置

  - query: "Python Developer"
    location: "New York, NY"
    sites:  # Pro: 也支持 boards 字段
      - indeed
      - linkedin
```

### .env（API 密钥）

```bash
# OpenAI API（推荐）
OPENAI_API_KEY=sk-xxx
OPENAI_MODEL=gpt-4o

# 或使用 Gemini
GOOGLE_API_KEY=xxx
GEMINI_MODEL=gemini-2.5-flash

# 或使用本地 LLM（Ollama）
LOCAL_LLM_ENDPOINT=http://localhost:11434
LOCAL_LLM_MODEL=llama3.2
```

---

## 📊 Pro 版 vs 原版

| 功能 | 原版 | Pro 版 |
|------|------|--------|
| `boards` 字段 | ❌ 不识别 | ✅ 支持 |
| `max_tokens` | 2048（截断） | 4096（完整） |
| 文件覆盖 | ❌ 会覆盖 | ✅ 唯一标识 |
| `distance` 参数 | ❌ 未使用 | ✅ 支持 |
| 中文文档 | ❌ 无 | ✅ 计划中 |

---

## 🚀 下一步计划

### Phase 1（已完成）
- [x] 修复 4 个致命 bug
- [x] 推送到 GitHub
- [x] 中文 README

### Phase 2（进行中）
- [ ] 修复更多 issues（目标：0 open issues）
- [ ] 添加中文配置向导
- [ ] 性能优化

### Phase 3（计划中）
- [ ] 添加国内招聘网站（BOSS 直聘、拉勾）
- [ ] Web 管理面板
- [ ] Docker 部署

---

## 🤝 贡献

欢迎贡献代码、提 issues、完善文档！

- **GitHub**: https://github.com/yang1002378395-cmyk/ApplyPilot-Pro
- **Issues**: https://github.com/yang1002378395-cmyk/ApplyPilot-Pro/issues

---

## 📄 许可证

MIT License（继承原项目）

---

## 🙏 致谢

- 原项目：[Pickle-Pixel/ApplyPilot](https://github.com/Pickle-Pixel/ApplyPilot)
- JobSpy：[BurtTheCoder/jobspy](https://github.com/BurtTheCoder/jobspy)

---

**更新**: 2026-03-14
**作者**: OpenClaw Pro Team

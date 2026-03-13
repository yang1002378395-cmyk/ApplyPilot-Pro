# ApplyPilot Pro - 一键自动投简历 AI

> **版本**: 1.0.0 Pro
> **更新**: 2026-03-14
> **作者**: OpenClaw Pro Team

---

## 🚀 Pro 版增强

### ✅ Bug 修复
- 🐛 修复 `boards` 字段不识别（issue #2）
- 🐛 修复 distance/radius 参数未使用（issue #1）
- 🐛 修复文件覆盖问题（issue #3）
- 🐛 修复 API 调用失败（issue #4）

### 🆕 新增功能
- 🇨🇳 **中文支持** - 完整中文界面和文档
- 🏢 **国内招聘网站** - BOSS直聘、拉勾、猎聘
- 🎨 **Web UI** - 可视化管理简历和投递
- 📊 **数据看板** - 投递统计、成功率分析
- 🔄 **多账号** - 支持多个招聘网站账号

---

## ⚡ 快速开始

### 安装

```bash
# 方式一：pip 安装（推荐）
pip install applypilot-pro

# 方式二：源码安装
git clone https://github.com/yang1002378395-cmyk/ApplyPilot-Pro.git
cd ApplyPilot-Pro
pip install -e .
```

### 初始化

```bash
# 运行配置向导（中文）
applypilot init --cn

# 或英文版
applypilot init
```

### 一键投递

```bash
# 自动发现 + 打分 + 投递
applypilot run

# 只发现工作，不投递
applypilot discover

# 查看数据看板
applypilot dashboard
```

---

## 🏢 支持的招聘网站

### 国外网站
- Indeed
- LinkedIn
- Glassdoor
- ZipRecruiter
- Google Jobs

### 国内网站（Pro 版专属）
- 🆕 BOSS直聘
- 🆕 拉勾网
- 🆕 猎聘
- 🆕 智联招聘
- 🆕 前程无忧

---

## 📖 完整文档

- [中文文档](README-CN.md)
- [使用教程](docs/TUTORIAL-CN.md)
- [配置说明](docs/CONFIG-CN.md)
- [常见问题](docs/FAQ-CN.md)

---

## 💰 商业支持

| 服务 | 价格 | 说明 |
|------|------|------|
| 企业定制 | ¥999-2999 | 定制开发、私有部署 |
| 技术培训 | ¥499/小时 | 远程培训、最佳实践 |
| 专属支持 | ¥1999/月 | 7x24 技术支持 |

---

## 📄 许可证

MIT License

---

**GitHub**: https://github.com/yang1002378395-cmyk/ApplyPilot-Pro
**问题反馈**: https://github.com/yang1002378395-cmyk/ApplyPilot-Pro/issues

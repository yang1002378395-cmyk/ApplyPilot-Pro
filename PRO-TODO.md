# ApplyPilot Pro 优化任务清单

## 项目信息
- 原项目: https://github.com/Pickle-Pixel/ApplyPilot
- Stars: 628 ⭐
- 代码量: 9622 行 Python
- Issues: 29 个未解决

## Pro 版目标
1. 修复所有 bug
2. 添加中文支持
3. 添加国内招聘网站（BOSS 直聘、拉勾）
4. 优化性能和稳定性

## Bug 修复清单（优先级排序）

### P0 - 致命 Bug
1. ✅ issue #2: `boards` 字段未识别，只认 `sites` → 已修复
2. ❌ issue #1: `distance` 配置未使用
3. ❌ issue #14: Gemini API 404 错误，评分总是 0
4. ❌ issue #16: 重复职位导致文件覆盖
5. ❌ issue #20: `max_tokens=2048` 导致长简历截断

### P1 - 功能 Bug
6. ❌ issue #5: Windows UnicodeEncodeError
7. ❌ issue #8: Timeout error
8. ❌ issue #9: Local LLM endpoint 错误
9. ❌ issue #15: Failing on apply
10. ❌ issue #17: Gemini 2.5-flash JSON 输出问题
11. ❌ issue #18: "1 page" 规则与 preserved_companies 冲突
12. ❌ issue #19: Setup wizard 写入错误数据

### P2 - 功能增强
13. ❌ issue #3: 添加法国招聘网站
14. ❌ issue #4: Codex 支持
15. ❌ issue #11: 迁移到 litellm
16. ❌ issue #12: 支持 JSON Resume 格式
17. ❌ issue #13: OpenCode 后端支持

## Pro 版新增功能

### 1. 中文支持
- 中文文档（README_CN.md）
- 中文配置向导
- 中文错误提示

### 2. 国内招聘网站
- BOSS 直聘
- 拉勾网
- 猎聘网
- 智联招聘

### 3. Web 管理面板
- 简历管理
- 投递记录
- 数据统计

### 4. 性能优化
- 并发优化
- 缓存机制
- 错误重试

## 执行计划

### Phase 1: Bug 修复（1-2 天）
- 修复 P0 致命 bug
- 修复 P1 功能 bug
- 测试验证

### Phase 2: 中文支持（1 天）
- 翻译文档
- 添加中文配置

### Phase 3: 功能增强（3-5 天）
- 添加国内招聘网站
- Web 管理面板

### Phase 4: 发布推广（1 天）
- 推送到 GitHub
- 写推广文章
- 发布到掘金/V2EX

---

**更新**: 2026-03-14 01:46

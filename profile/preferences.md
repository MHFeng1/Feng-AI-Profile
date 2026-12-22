# 技术与工程偏好

> 以下为当前常用偏好，具体项目以该项目 `AGENTS.md` 为准。

## 技术栈

- 后端：Python · FastAPI · Pydantic · SQL
- 前端：Vue 3 · TypeScript · Vite · Element Plus
- AI 方向：大模型应用 · Agent · RAG · Prompt Engineering
- 工具：Git · Windows · PowerShell

## 工程习惯

- 前端样式优先使用 Element Plus UI 组件；没有合适组件时再自行实现，并复用项目已有样式。
- 只做本次要求的事，只改必要的部分；不覆盖或回滚用户已有无关修改。
- 未经明确要求，不执行完整 build、`vue-tsc -b`、`vite build`、全量 pytest、`git add`、`git commit` 或 `git push`。
- 常规验证以精简、定向为主：`git diff --check`、定向编译、`py_compile`、单个专项测试或单接口冒烟测试。
- 不默认使用截图或图片查看工具；仅在用户明确要求截图或视觉验证时使用。
- 架构、数据库表、API、主题系统、关键交互、启动方式或工程约束发生变化时，同步更新项目记忆。
- 不记录数据库密码、模型密钥或其他敏感值；项目文件、日志和附件写入 D 盘项目目录。

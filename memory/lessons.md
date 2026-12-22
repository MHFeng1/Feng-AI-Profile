# 经验与踩坑

## 2026-12-22

- GitHub 仓库名不支持中文，中文名称应放在 README、Banner 和仓库描述中。
- 新模型/新智能体不会自动继承本仓库内容，必须在提示词或 `AGENTS.md` 中明确要求读取。
- 用 Fine-grained PAT 创建仓库时，需要 `Administration: Read and write`；仅 `Contents: Read and write` 只能向已有仓库写入文件。
- 公开仓库不能存放密码、Token、客户数据、内部地址或未公开项目细节。

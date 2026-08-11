# 法律研究 Skill

本仓库维护中国大陆法律研究 Skill 的源码、测试与发布边界；它不是法律研究报告产物目录，也不承载独立的 Legal 项目研究。

## 两层所有权

1. `skill/` 是唯一可修改的 Skill 源码，包含主 Skill、内部 Subskill、references、assets 和 scripts；也是测试和打包的唯一来源。
2. `~/.workbuddy/skills/legal-research-skill` 是明确安装后的全局运行副本，不受本仓库 Git 管理，禁止直接作为开发目标。

仓库不维护项目内运行适配入口或项目注册表；全局注册表只在显式安装时更新，不属于 Git 源码。

## 两类命令

- 仓库开发和测试：`python3 skill/scripts/...`（直接调用仓库源码）。
- Skill 实际运行：`python3 "${CODEBUDDY_SKILL_DIR}/scripts/..."`（运行安装副本，路径由运行环境解析）。

## 开发与发布

1. 仅在功能分支修改 `skill/`；修改 Skill 内容、规则或脚本前须取得用户确认。
2. 运行回归测试：

   ```bash
   python3 -m unittest discover -s skill/scripts -p 'test_*.py' -v
   ```

3. 打包候选版本：

   ```bash
   python3 skill/scripts/package_skill.py
   ```

4. 经测试、审阅和用户确认后，才可将候选 ZIP 显式安装到 `~/.workbuddy/skills/`。Git 提交不会自动更新全局安装副本。

当前版本为 `4.4.5`。

## 本地运行状态

- `.workbuddy/memory/MEMORY.md`：纳入 Git 的长期 WorkBuddy 运行规则。
- `.workbuddy/memory/YYYY-MM-DD.md` 与 `.workbuddy/plans/`：本地日志和临时计划，保留但不纳入 Git。
- `archive/local/`：本地历史材料，保留但不纳入 Git。
- `产物/`：研究运行产物和可再生成打包文件，不纳入 Git。
- `sample/`：可复用示例材料。

`/Users/wiley/WorkBuddy/Legal` 是独立工作区，不属于本项目；本仓库不得读取、写入或同步其中的文件。

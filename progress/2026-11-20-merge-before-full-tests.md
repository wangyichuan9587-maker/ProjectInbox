# 2026-11-20 - 验收合并前先跑全量测试

## What was done

起因：TASK-166 用户说「验收通过」后，`done` 一步完成了标完成 + 快进合并进主分支 + 删工作区，
而 newn8nbase 项目规矩要求合进 main 前必须跑一趟全量测试，`done` 把这一步跳过了。

- `server/flow.py`：新增 `_merge_tests`。`accept` / `done` 合并前，若 `config/projects.yaml` 里该项目配了
  `merge_tests: <命令>`，先在任务工作区里跑它（限时 `settings.yaml` 的 `merge_test_timeout_seconds`，默认 3600 秒）。
  - 没过：不合并、不删工作区，卡片留在待验收，notes 追加一笔，输出末尾放进报错里。
  - 过了：照旧合并，「用户验收通过」那条 notes 前加上「合并前全量测试通过（命令，用时）」，结果里多 `merge_tests`。
  - 测试在锁外跑（要几分钟，不能一直占着看板锁），合并时再核一遍任务分支提交没变。
  - 没配、`--no-merge`、工作区已不在、或工作区本来就过不了合并检查（有未提交改动、不在任务分支）时不跑。
- `config/projects.yaml`（本机配置，不进 git）：newn8nbase 加 `merge_tests: scripts/remote_test.sh`（远端全量）。
- `docs/handoff-flow.md`：命令表那行和一段「合并前全量测试」说明。
- `prompts/claim-skill.md` 与已安装的 `~/.claude/skills/claim/SKILL.md` 第 7 步同改一句：`done` 可能跑很久，后台运行等通知；全量没过就转告用户，不手动合并、不改用 `--no-merge`。
  没有重跑 `scripts/install_skills.py`：工作区里它和 `prompts/handoff-skill.md` 有别人未提交的改动，没碰。

## Testing

- `.venv/bin/python -m pytest -q`：112 passed（新增 3 条：配了全量且通过 → 合并并记备注；全量没过 → 不合并、工作区还在、卡片待验收、`--no-merge` 仍可用且不跑测试；没配 → 照旧合并）。
- 没有用真实 newn8nbase 卡走一遍 `done` + `remote_test.sh`；第一次真用时留意时长与远端占用（`remote_test.sh` 退出码 9 = 那台机器上另一趟在跑，此时 `done` 会报没过、不合并）。

## Notes

- Changed files：`server/flow.py`、`tests/test_flow.py`、`docs/handoff-flow.md`、`prompts/claim-skill.md`、`progress/2026-11-20-merge-before-full-tests.md`；仓库外：`config/projects.yaml`（未跟踪）、`~/.claude/skills/claim/SKILL.md`。
- 未提交。
- Rollback：删掉 projects.yaml 里 `merge_tests` 那一行即可整体关掉；代码回退用 `git checkout -- server/flow.py tests/test_flow.py` 等上述文件。

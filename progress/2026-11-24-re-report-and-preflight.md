# 2026-11-24 - 验收被拒：原卡重新汇报、提前预检

## What was done

起因：审核 2026-11-20 流程修订之后的会话记录（到 11-24，12 张卡）。「验收通过」后合并被拒 8 次：
汇报之后任务分支又多了提交 5 次，主分支被别的卡推进或主目录有未提交文件 3 次；只有 4 张一次通过，
5 张最后是手动合并再 `accept --no-merge`。两种被拒还会连环触发：主分支动了被拒 → 会话跟上主分支 →
分支多了提交 → 再被拒；程序认可的出路只有 `reject` 换卡号重来。

程序：

- `server/flow.py`
  - `submit_report`：待验收（review）的卡也能再交汇报，核验通过后更新 `reported_head`，卡号不变；没通过时卡片留在待验收。
    待验收时重新汇报只能是 done。
  - `submit_report`：交汇报时主分支已经往前走（且任务分支不是已整个并入主分支）就拒收，提示先 `git merge` 主分支。
  - 新增 `preflight`：只读，回答现在验收能不能一次合进去。
  - `accept` 两条拒绝提示改为指向「重新汇报」，不再指向 `reject`。
  - `CLAIM_RULES` 加一条：汇报后有新提交要再交；请用户验收前先预检。
- `server/workspace.py`：新增 `already_merged`、`main_dir_conflicts`；快进被拒的提示改写。
- `server/contract.py`：汇报单硬规则加一条（先跟上主分支、文档先提交、之后再提交必须重交）。
- `server/cli.py`：新增 `preflight TASK-N`。

说明文字（`prompts/claim-skill.md` 与已安装的 `~/.claude/skills/claim/SKILL.md`，两份本来就不一样，各打同样的补丁）：

- 和用户说的话一律中文，包括等后台任务时的进度说明。
- 汇报前把进度日志、文档提交完；汇报后任何新提交都要重新汇报。
- 汇报前先跟上主分支；汇报前跑项目的快速检查 / 守卫类检查。
- 请用户验收前先 `preflight`；`done` 被拒时转告原话后自行跟上主分支、重新汇报，不把手动合并和 `--no-merge` 当选项。
- 主会话收活前对每张卡预检。

文档：`docs/handoff-flow.md` 第五步后补两段。

## Testing

- `.venv/bin/python -m pytest -q`：123 passed（新增 5 条流程测试）。
- 没有用真实卡验证；看板后台服务没有重启（命令行每次都读最新代码，MCP 那一路要重启后才生效）。

## Notes

- 和原计划不同的一处：「汇报前跑一次全量」没有写成硬要求。`done` 在合并前本来就会跑全量，没过不会合并；
  每张卡汇报前再各跑一趟会多占测试机。改为要求汇报前跑快速检查 / 守卫类检查。
- 没动：`prompts/handoff-skill.md`、`scripts/install_skills.py` 里别人留下的未提交改动；全局 `~/.claude/CLAUDE.md` 的验收约定。
- Changed files：`server/flow.py`、`server/workspace.py`、`server/contract.py`、`server/cli.py`、`tests/test_flow.py`、
  `prompts/claim-skill.md`、`docs/handoff-flow.md`、本文件；仓库外 `~/.claude/skills/claim/SKILL.md`。
- Rollback：分支 `fix/re-report-and-preflight`，未提交。`git switch main` 即回到旧行为；仓库外那份技能说明需手动删掉新增的 6 条。

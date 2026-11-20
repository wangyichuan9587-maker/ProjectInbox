# 2026-11-20 - 派活流程：验收入口、合并保险、汇报少退回

## What was done

起因：通读近 24 小时两个项目（newn8nbase、EditR_wang）的会话记录，「一个主会话派多张卡」时老串台：
验收通过说在子会话里各自合并；EditR 的会话把 Hub 的两张卡又验收了一遍，白跑一趟全量并占住测试机；
一张纯文档卡先测了约 10 分钟才被告知接不上主分支；13 张卡里 11 张的汇报单被退回过，共 16 次，都不是代码问题
（填写格式 6、工作区缺环境 5、交接单测试命令写错 3、残留文件 1、没看清 1）。

程序（本仓库）：

- `server/flow.py`
  - `_merge_tests`：注定合并不了时不再先跑全量——卡片已验收合并过、汇报后任务分支又多了提交、主分支已前进没法快进。
  - `done`：已验收合并过的卡再跑，直接报「已经是完成状态，这次什么都没做，也没有跑测试」。
  - 新增 `guard_caller_project`：命令行 `done` / `accept` 站在另一个已注册项目的目录里运行时拒绝；不在任何项目目录里、或在收件箱自己的目录里不拦。
  - 领取：按项目配置 `workspace_links` 把主目录里没进版本控制的环境软链进工作区，领取包多 `linked`、`report_rules`，备注记一句。
  - `submit_handoff`：结果多 `warnings`，测试命令里找不到的路径在提交时就提醒（只提醒不退回）。
  - 抽出 `_merge_later`（原来写在 `accept` 里的一长串条件），行为不变。
- `server/workspace.py`：新增 `link_shared`、`can_fast_forward`；`_exclude` 可写任意一行。
- `server/checks.py`：新增 `command_warnings`。
- `server/contract.py`：汇报单空表多 `rules`（四条硬规则，按这张卡的交接单生成）。
- `server/cli.py`：`done` / `accept` 先过 `guard_caller_project`。

说明文字：

- `prompts/claim-skill.md` 与已安装的 `~/.claude/skills/claim/SKILL.md`（两份内容本来就不一样，各自打同样的补丁，没有用安装脚本覆盖）：
  交接单里已拍板的开工前确认事项不再重问；汇报前照 `report_rules` 核一遍；被派出来的子会话交完汇报就停、不接验收；
  新增一节「一个会话接多张卡再派出去（主会话）」：跨仓配对卡一起派、验收只在主会话做、两张以上走批量合并。
- `prompts/handoff-skill.md` 与已安装的 `~/.claude/skills/handoff/SKILL.md`：测试命令照项目现成写法并先确认路径；跨仓确认事项和配对卡号写进 decisions；`warnings` 原样转告用户。
- `~/.claude/skills/batch-merge/SKILL.md`：定为派活模式的默认收尾；全量通过后逐张收工作区（分支保留）；别的项目的卡要到它自己的目录处理。
- `~/.claude/commands/部署.md`：全量改成远端 `scripts/remote_test.sh`；同一提交刚跑过且全绿就不重跑；撞锁不硬重试；跨仓上线先确认顺序。
- `docs/handoff-flow.md`：补四段说明。
- `config/projects.yaml`（本机配置，不进 git）：newn8nbase 加 `workspace_links: [CLAUDE.md, .venv, frontend/node_modules]`，EditR_wang 加 `[frontend/node_modules]`。

没做的：

- 「版本说明在部署前归档」没有改。newn8nbase 的项目规矩明确要求部署成功并验证后才归档，这是有意的，不该由部署说明绕开。
- 交接单测试命令没有做成「提交时真的试跑」：测试可能要跑几分钟，而且这张卡要新建的测试文件此刻本来就不存在，所以只查路径、只提醒。
  「启动方式写错」（TASK-169 用了另一种启动方式）这类问题查不出来，靠交接说明里新加的那句约束。
- 远端测试机「撞锁就失败、不排队」没有改，那是 newn8nbase 的 `scripts/remote_test.sh`，不在这次范围。

## Testing

- `.venv/bin/python -m pytest -q`：118 passed（原 112 条 + 新增 6 条：已完成的卡再 done 不跑测试不写备注；没法快进时不跑全量；
  别的项目目录里 done 被拒、回到本项目目录可以；领取时软链未跟踪的环境且不算脏、已跟踪和越界路径跳过；汇报硬规则出现在空表和领取包里；测试命令路径提醒）。
- 没有用真实卡走一遍：新配置的 `workspace_links` 要到下一次真实认领才第一次生效，届时留意 `frontend/node_modules` 软链后前端测试和构建是否正常。
- 几份说明文字只做了替换成功与否的核对，没有实际派一轮卡验证会话是否照做。

## Notes

- Changed files：`server/flow.py`、`server/workspace.py`、`server/checks.py`、`server/contract.py`、`server/cli.py`、`tests/test_flow.py`、
  `docs/handoff-flow.md`、`prompts/claim-skill.md`、`prompts/handoff-skill.md`、`progress/2026-11-20-dispatch-flow-guards.md`；
  仓库外：`config/projects.yaml`（未跟踪）、`~/.claude/skills/{claim,handoff,batch-merge}/SKILL.md`、`~/.claude/commands/部署.md`。
- 分支 `fix/dispatch-flow-guards`，未提交。`prompts/handoff-skill.md` 和 `scripts/install_skills.py` 里原本就有别人未提交的改动：
  前者这次又加了两句，后者没碰。
- Rollback：删掉 projects.yaml 里两处 `workspace_links` 即可关掉自动软链；代码回退 `git checkout main -- server tests docs prompts`（注意 `prompts/handoff-skill.md` 会连别人那份未提交改动一起丢，先另存）；
  仓库外四份说明没有版本管理，按本日志列的改动点手工改回。

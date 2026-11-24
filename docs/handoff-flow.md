# 交接单流程：程序管规矩

2026-11 起，ProjectInbox 不再只靠一大段提示词约束 agent。交接单、工作区、状态推进都由程序检查，任何 agent（Claude Code、Codex、Hermes、pi……）都只能从同一扇门进出。

```mermaid
flowchart LR
    A[讨论会话<br>/handoff] -->|submit_handoff<br>缺字段就退回| B[待办 To Do]
    A -->|有待确认问题| I[收件箱<br>标「待确认」]
    B -->|claim_tasks<br>程序建 .worktrees/task-N| C[进行中]
    C -->|submit_report<br>程序重跑测试、查截图、查提交| D[待验收 Review]
    C -->|汇报 blocked| X[受阻]
    C -->|release_task| B
    D -->|accept 只有你<br>快进合并 + 删工作区| E[完成]
    D -->|reject 只有你<br>原卡归档，生成返工卡| B
```

## 交接单 handoff/v1

讨论结束时，agent 调用 `get_handoff_template` 拿空表，填好后调用 `submit_handoff`。程序检查这些格子，少一个就退回并说明怎么补：

| 格子 | 写什么 | 检查 |
|---|---|---|
| project | 哪个项目 | 必须已注册；写错会列出候选 |
| title / why / goal | 标题、为什么做、做完能看到什么 | 不能空，标题一行 |
| scope.do / scope.dont | 这次做 / 这次不做 | 各至少 1 条 |
| current_state | `{investigated: true, notes: ...}` 或 `{investigated: false}` | 必须明确选 |
| acceptance | 3–6 条 `{id: A1, kind: 参照物/必须看到/不能破坏, text}` | 少于 3 退回；多于 6 要求拆卡；至少 1 条必须看到、1 条不能破坏 |
| verify | `{tests: 测试命令, screenshots: true/false}` | 测试命令必填，真没有写 `none`；只能写能直接运行的命令，引号外出现中文或全角标点（把说明文字写进了命令）当场退回 |
| open_questions | 没定的问题 | 不为空时卡片留在收件箱、标「待确认」，不能领取 |
| decisions / needs_approval / task_id | 可选 | `task_id` 表示补到已有卡片上 |

合格后：卡片进待办，验收清单变成看板上的勾选框（`[A1][必须看到] ……`），交接单全文写进卡片的「实施计划」，原件存在 `work/handoffs/TASK-N.yaml`。问题确认后，带上 `task_id` 重新提交一次就会进待办。

## 领取：程序建工作区

`claim_tasks` 只领待办里带合格交接单的卡。程序在项目里建 `.worktrees/task-N`（分支 `task-N`，从项目主目录当前分支的最新提交开出），并把 `/.worktrees/` 写进该项目的 `.git/info/exclude`：只在本机生效，不改项目文件。同一张卡不能被两个会话同时领。领取包里有交接单、工作区路径、截图目录和空汇报单。

**会话自带 worktree 时用 `--here`。** Claude Code 桌面版会给每个会话单独建一个 worktree（`.claude/worktrees/…`），如果程序再在 `.worktrees/` 建一个，会话的编辑保护会拦下对后者的修改。这时领取加 `--here <会话目录>`（MCP 传 `here`，一次只领一张）：程序检查它是同一仓库里、干净的附属 worktree（项目主目录不行），在里面开出任务分支 `task-N`，之后的汇报核验完全一样。验收合并后程序不删这个文件夹，它归会话所在的工具管。已有工作区的卡（放回、受阻、返工后再领）照旧沿用原工作区，`--here` 不生效，领取包的 `note` 会说明。

做不了用 `release_task` 放回并写原因，工作区保留，下次领取沿用。工作区文件夹被手动删掉时，再次领取会按任务分支重建（已提交的改动都还在分支上），不会领到一个不存在的路径。

## 汇报单 report/v1：程序当场核验

`submit_report` 先查格子（每条验收 A1、A2……都要有结果，「未测」必须写原因，要有 Mermaid 流程图），再查事实：

1. 截图文件真的在 `work/evidence/TASK-N/` 里，而且不是空文件；
2. 工作区停在任务分支 `task-N` 上（切到别的分支提交会被拒收），任务分支上有新提交，工作区没有没提交的改动（返工时必须比上次汇报多出新提交）。主分支上已有的提交不算新提交：只把任务分支快进或变基到最新主分支，不等于提交了改动。例外是任务分支已经整个并进主分支（例如你先让会话合并、部署了）：这时按任务分支自己的 reflog 认，在这个分支上 commit / cherry-pick / revert 出来的提交照样算新提交，汇报能正常交；
3. 程序自己在工作区重跑交接单的测试命令（默认限时 900 秒，可在 `config/settings.yaml` 设 `verify_timeout_seconds`；超时就停掉整个进程组。测试输出写进临时文件，程序只等测试命令自己退出：它留下的后台进程即使一直占着输出，也不会把已经跑完的测试判成超时，更不会卡住汇报）。

全部通过才进待验收，汇报内容和核验结果写进卡片的「最终总结」，验收勾选框按结果打勾。不过就拒收，卡片停在进行中，原因写进 notes。

汇报 `blocked` 时卡片标为受阻，领取随之结束（工作区保留）。你答复后带上 `task_id` 重新提交交接单，卡片回到待办，下次领取沿用同一个工作区。

## 只有你能做的三件事（命令行，不进 MCP）

```bash
project-inbox done TASK-N                # 验收通过（会话听到「验收通过」时跑的就是它）：同 accept，一次完成标完成 + 快进合并 + 删工作区；项目配了 merge_tests 时先跑全量，不过不合并
project-inbox accept TASK-N              # 同上
project-inbox accept TASK-N --no-merge   # 只标完成，不动 git；之后仍可用 accept 补做合并
project-inbox reject TASK-N --comment "橙色太刺眼"   # 原卡归档并标「已退回」，生成返工卡，沿用同一个工作区
project-inbox cancel TASK-N --reason "不做了"        # 删干净的工作区，分支保留，卡片归档
```

主分支在这期间动过、没法快进时，`accept` 不会硬合，会提示让会话先跟上主分支再重新汇报（见下一段）。工作区有没提交的改动、或不在任务分支上时，`accept` 会拒绝；汇报之后任务分支上又多了提交时也会拒绝，因为程序核验的是汇报那一刻的提交：让会话重新汇报（见下一段），或确认无误后自己合并、再运行 `accept TASK-N --no-merge`；有没提交的改动时 `cancel` 也会拒绝，不会丢东西。合并已完成但工作区删不掉时，卡片照常标完成，原因写进结果和 notes，工作区留着手动处理。

**被拒后不用退回：原卡重新汇报（2026-11-24 起）。** 待验收的卡可以再交一次 `submit-report`。两种常见情况都走这条路：汇报之后任务分支又多了提交（验收前的小修改、补记的文档）；主分支被别的卡推进，会话在工作区 `git merge` 主分支之后。程序重新核验（查提交、重跑测试），通过后把「汇报时的版本」更新成新的，卡号不变、仍在待验收；没通过时卡片也留在待验收，旧的核验结果不变。`reject` 只用于你对结果不满意、要返工的情况。

**提前预检。** 交汇报时主分支已经往前走，程序当场拒收，提示先 `git merge` 主分支。另有只读命令 `project-inbox preflight TASK-N`，回答「现在说验收通过能不能一次合进去」：卡片是否待验收、工作区是否干净、汇报后有没有新提交、能不能接上主分支、项目主目录里有没有会挡住合并的未提交文件。会话在请你验收之前先跑它。

**合并前全量测试。** 在 `config/projects.yaml` 里给项目加一行 `merge_tests: <命令>`（例如 newn8nbase 配的是 `scripts/remote_test.sh`），`accept` / `done` 合并前会先在任务工作区里跑它（限时 `settings.yaml` 的 `merge_test_timeout_seconds`，默认 3600 秒）。没过就不合并、不删工作区，卡片留在待验收，notes 记一笔，输出末尾原样报给你；过了才合并，notes 里写上用时。测试跑的是锁外，合并时再核一遍任务分支没变。`--no-merge` 不跑。没配这一行的项目照旧直接合并。

**不白跑全量的三种情况。** 注定合并不了时，`accept` / `done` 不会先去跑 `merge_tests`，直接把原因告诉你：卡片已经验收合并过（再跑 `done` 只会得到「已经是完成状态，这次什么都没做」）；汇报之后任务分支又多了提交；主分支已经往前走、没法快进。

**只在卡片自己的项目里验收。** 命令行 `done` / `accept` 站在另一个已注册项目的目录（含它的工作区）里运行时会被拒绝，什么都不做。几张卡由一个主会话派出去时，验收统一在主会话做；要代办别的项目的配对卡，先 `cd` 到那个项目的目录。不在任何已注册项目目录里运行时不拦。

**领取时自动补环境。** 在 `config/projects.yaml` 里给项目加 `workspace_links`（相对项目主目录的路径列表，例如 `.venv`、`frontend/node_modules`、不进版本控制的 `CLAUDE.md`），领取时程序把主目录里这些没被 git 跟踪的文件或文件夹软链进任务工作区，并写进 `.git/info/exclude`；领取包的 `linked` 列出这次链了哪些。只做软链，不拷贝、不覆盖；主目录里没有、或已被 git 跟踪的跳过。没有它，新工作区里缺运行环境，汇报时程序重跑测试命令必然失败。

**提交和汇报时的提前提醒。** 交接单提交时，程序会粗查 `verify.tests` 里像路径的词，在项目主目录里找不到就在结果的 `warnings` 里提醒（只提醒不退回，因为可能是这张卡要新建的文件）。汇报单空表和领取包里的 `rules` / `report_rules` 写明了会被当场退回的硬规则：验收结果只能填哪三个词、截图只写文件名、工作区要干净、程序会原样重跑哪条命令。

agent 那边：MCP 的 `update_task` 不能再改状态，notes 只能往后追加；带交接单的卡不能改项目，「交接单 / 待确认 / 已退回 / 已取消」这几个标签不能增删；MCP 的 `archive_task` 不能归档带交接单且未完成的卡；命令行 `update` 不能标完成，也不能改正在领取中的卡的状态。

## 清理旧文件夹

```bash
project-inbox workspace scan            # 列出项目旁边的 worktree、复制品，对应任务和状态
project-inbox workspace clean           # 预演：只说会处理哪些，不动文件
project-inbox workspace clean --apply   # 真正执行
```

只处理「干净、对应任务已完成或归档」的：worktree 用 git 正常移除（分支保留）；完整复制出来的仓库挪进 `work/trash/`，不永久删除。没有 git 的文件夹、有未提交改动的、有主仓库里没有的提交的、看不出对应哪个任务的，一律不动，并在表里写明原因。

文件夹对应哪个任务先看领取记录，再看名字：返工卡沿用原卡的工作区，文件夹名还是原卡的编号，只要返工卡还没完成就不会被清理。子任务的文件夹（`task-5.2`）对应子任务 TASK-5.2，不会算到 TASK-5 头上。

## 往备注里补一句

```bash
project-inbox note TASK-N --text "要补的话"   # 只往后追加，自动带时间，不改原有内容
```

## /handoff 与 /claim 技能

```bash
uv run python -m scripts.install_skills                  # 两个都装到 Claude Code：~/.claude/skills/{handoff,claim}/SKILL.md
uv run python -m scripts.install_skills --skill claim    # 只装 /claim
uv run python -m scripts.install_skills --target codex   # 装成 Codex 自定义提示
```

已有同名文件且内容不同时不覆盖（加 `--force` 才覆盖）。没有技能目录的 agent，把 `prompts/handoff-skill.md` 或 `prompts/claim-skill.md` 的文字贴进对话即可，它会改用命令行。

## 看板上的「复制给 Agent」

带交接单的卡，复制出来的是几行领取指令（领取 → 只在工作区改 → 交汇报单）。没有交接单的旧卡仍是原来的长指令，行为不变。

## 还没做

- 看板上的「验收通过」「退回」按钮（需要改看板补丁并重新编译，目前用命令行）。运行时 `1.53.0-project-inbox.9` 起，待验收、受阻、待确认的卡在详情顶部直接给出该运行的命令，可一键复制，见 [Backlog 接入说明](backlog-integration.md)。
- 第 6 步交叉审查、按风格派给不同 agent。

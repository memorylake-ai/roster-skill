# 自动任务

自动任务让员工按时间、在盯着的东西有变化时、或在群里收到某类消息时，自己运行一段提示词并汇报结果。这是你最能帮上用户的地方：
表单里最难填的是时间规则、触发条件和汇报对象，而 `schedule validate` 会逐字段告诉你哪里不对。

## 写任务的循环

1. **找起点**，不要从空白写：
   - `rosterctl schedule presets --employee <员工> --json` 列出预设（日报、周复盘、告警分析……），`rosterctl schedule preset <员工> <预设 key> --json` 取出内容来改；
   - 或者 `rosterctl schedule show <员工> <任务 id> --json` 拿一个已有任务当样子。
2. 按用户的话改好，存成 JSON 文件。
3. **校验**：`rosterctl schedule validate <员工> --file task.json --json`。返回逐字段的错误、警告、只能人定的项，以及**接下来几次的运行时刻**。
   有错误就按提示改、再校验，直到没有错误。
4. **给用户确认**：用人话说清楚 —— 做什么、接下来几次分别在什么时候、汇报给谁、有哪些需要人在界面里定的项。
5. 用户同意后 `rosterctl schedule create <员工> --file task.json --json`（创建前会再自动校验一次）。
6. 想马上看效果：`rosterctl schedule run <员工> <任务 id> --json`（员工要在运行中），再用 `schedule show` 看这次运行的结果。不满意就改提示词，`schedule update` 只写要改的项。

## 规则（校验会报，但先知道能少走弯路）

- **最短间隔 10 分钟**：每次运行都会调用一次大脑，太频繁的规则会被拒。
- **时间规则**：支持重复规则（每天 / 工作日 / 每周几 …）、cron 表达式、一次性的时刻，以及「收到消息时运行」。以预设里的写法为准。
- **收到消息时运行**：只有部分 IM 平台支持（能读群里所有消息的那些）；不支持时校验会直接说。
- **汇报对象**：你建的任务只能汇报给主管。要发到群或别的人，告诉用户在界面里改。
- **权限**：任务的「可修改」「按主管交代运行」与指定工作文件夹只能人在界面里开 —— **除非员工开了「全部放行」**：那时 AI 建的任务没写 `access` 就按主管交代运行，`access` 与 `folder` 也可以自己写：`folder` 写路径（如 `/Users/me/repo`）或 id 都行，路径要先登记成这名员工的工作文件夹 —— `rosterctl folder list <员工> --json` 看已有的，没有就 `rosterctl folder add <员工> <路径> --json`（同样只在全部放行开着时能做；移除、换默认文件夹只能人做）。收到消息时、有变化时触发的任务仍只能只读。
- **运行时长**：一次运行有上限（默认 6 小时，可以按任务设）。

## 盯着：有变化时再运行

用户说「盯着这个仓库的 main，有新提交就看一眼」「这个目录里来了新合同就整理」时，建的是「有变化时」运行的任务：
Roster 按间隔在大脑之外检查，**没有变化不运行、不花用量**；有变化才把这一批变化交给任务。全部用 `schedule` 这一组命令，没有另外的命令。

```json
{
  "title": "盯 main 的新提交",
  "prompt": "逐个看这批新提交，有风险的改动（删除校验、改权限、动数据库结构）列出来并说明原因；没有就不用汇报。",
  "trigger_key": "change",
  "watch": { "check": "git", "branch": "main", "every": 300 },
  "folder": "/Users/me/code/app",
  "deliver_to": "supervisor"
}
```

- **盯的是任务的工作目录**（`folder`，必填）：写路径或 id。目录要已经登记成这名员工的工作文件夹（`rosterctl folder list <员工> --json`）；
  这一种任务你可以自己选已登记的目录，不需要全部放行。还没登记的目录：员工开了全部放行就 `folder add`，否则请用户在员工设置里添加。
- **`watch.check`** 只有两种：`git` = 某个分支的新提交（`branch` 不写 = 仓库当前分支；有远端会先拉取）；
  `folder` = 目录里新出现的文件（`pattern` 可选，如 `*.pdf`，几个用逗号分隔；不看子目录）。别的东西（网页、接口、数据库）目前盯不了，改用定时任务。
- **`watch.every`**：多久检查一次，秒，默认 300，最短 60。检查不调用大脑，所以不受「最短 10 分钟」限制。
- 不写时间规则（`repeat` / `cron` / `at`）；一律只读运行（`access` 不用写），不能带对外动作。
- 建好后第一次检查只记下当前状态，**之后**出现的变化才会触发。一分钟内的多个变化合并成一次运行，一个任务每小时最多运行 6 次，多出来的攒到下一次，不会丢。
- **看状态**：`schedule list` / `schedule show` 的任务里有 `watch`：`state`（`starting` 准备中 / `watching` 正常 / `failing` 检查失败，原因在 `error`）、
  `backlog`（还没处理的变化）、`runs` / `events`（累计处理了几次、多少个变化）、`last_check`。
- **暂停 / 恢复**：`schedule disable` / `schedule enable`。暂停期间不检查，恢复后把这段时间的变化补上（一次或几次运行）。
- **不再盯了**：`schedule delete`。**马上检查一次**：`schedule run`（没有新变化时这次运行记为「没有新的变化」，不调用大脑）。
- 改盯的对象：`schedule update` 写新的 `watch`（整项替换）；要换目录时把 `"trigger_key": "change"` 和 `folder` 一起写上。换了之后重新记当前状态，不会把旧的当成变化。

## 其他命令

- `rosterctl schedule list [<员工>] --json`：全部任务与最近一次运行
- `rosterctl schedule week --json`：一周的计划与实际运行
- `rosterctl schedule enable / disable / delete / cancel <员工> <任务 id> --json`

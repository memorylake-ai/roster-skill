# 现成的做法

下面的员工、群、公司都是示例。每一步的命令都加 `--json`。

## 一名「运营助理」：在群里被 @ 时回答问题

1. 照 SKILL.md「新建员工」建好并启动。
2. `rosterctl group list <员工> --refresh --json` 找到目标群，确认规则是「被 @ 时回复」（默认就是）。
3. 给它开通记忆：`rosterctl memory enable <员工> --json`，让它记得以前聊过的事。
4. 告诉用户：去群里 @ 它问一句试试。

## 工作日日报

1. `rosterctl schedule presets --employee <员工> --json`，找 `jobs/daily-report`。
2. `rosterctl schedule preset <员工> jobs/daily-report --json` 取出内容，按用户要求改时间（比如工作日 18:00）和要写的内容。
3. 按 [schedules.md](schedules.md) 的循环校验、确认、创建；`schedule run` 试跑一次给用户看。

## 每周复盘

同上，预设是 `jobs/weekly-review`。复盘要对照的目标（OKR 等）写进提示词里；校验会提示周复盘对时间规则的要求。

## 群里收到告警时分析原因

1. 确认员工的平台支持「收到消息时运行」（`schedule validate` 会说）。
2. 预设 `jobs/alert-analysis`：触发条件写清楚是哪个群、什么样的消息（比如包含「告警」）。
3. 它要在业务代码里分析，需要指定工作文件夹 —— 员工开了「全部放行」时先 `rosterctl folder add <员工> <路径>` 登记、再在任务里写 `folder`（写路径即可），否则只能人在界面里选，告诉用户。

## 给员工加一项技能（员工开了全部放行）

1. `rosterctl skill library --json` 看推荐里有没有合适的；有就用 `catalog:<id>`，没有就用用户给的 .zip / 文件夹 / SKILL.md。
2. `rosterctl skill import <来源> --json` 暂存，看 `review.summary`（`host` 为真 = 在本机运行、`replaces` 为真 = 替换同名技能）。
3. 员工开着「全部放行」就直接 `rosterctl skill import <来源> --for <员工> --json` 装上，不用再等用户点头（审核摘要照样写进你的汇报）；`next` 里有凭据要接的，交给用户；要重启就 `employee restart`。
4. 技能依赖外部服务（`review.services`）时，`rosterctl service add <服务 id> --for <员工> --json`（工具档位会按建议确认）；要 key 或登录授权的服务先请用户在「技能与服务」里接好，再 `service add` 给员工打开。

## 盯着一个仓库或目录，有变化再处理

1. `rosterctl folder list <员工> --json` 确认要盯的目录已登记（没有的话见 [schedules.md](schedules.md)「盯着」）。
2. 写任务：`"trigger_key": "change"`，`watch` 选 `git`（新提交）或 `folder`（新文件），`folder` 指到那个目录；提示词写清楚拿到一批变化后做什么、什么情况才汇报。
3. 校验、给用户确认、创建。之后用 `schedule list` 看 `watch.state`；用户说「先别提醒」就 `schedule disable`，「继续」就 `schedule enable`。

## 定时巡检（例如每天看一遍未合并的 PR）

1. 从一个已有任务或日报预设起步，把提示词改成巡检要做的事、写清楚要汇报的格式。
2. 时间规则别太密：最短能到 1 分钟，但每次运行都调用一次大脑，巡检一般每天一两次就够。
3. 校验、确认、创建、试跑。

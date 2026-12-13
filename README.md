> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# dsh-bili-interactor

Let AI actually do the interacting on Bilibili for you — scroll videos, like, throw coins, send danmaku, post comments, reply to comments, and keep the conversation going when someone replies to you.

A [DSH](https://github.com/deepseek-ai) (DeepSeek Harness) plugin. Everything happens in **Settings → B站互动** — no separate web page needed.

> **It uses your own account.** Likes will show, coins will be deducted, comments will sit under the videos, follows will be visible.
> The defaults are deliberately conservative — keep the volume in your own hands. A lot of repetitive actions will very likely get flagged by Bilibili as abnormal and lead to your stuff being collapsed, rate-limited, or banned.
> See [Risks and disclaimer](#风险与免责) at the end.

---

## What it does

- **Browse videos**: search by keyword, coarse-filter out ads and lottery-style content, and cap how many videos come from the same creator per round
- **Interact**: like / coin / favorite / send danmaku / follow — each one succeeds or fails on its own, no knock-on effects
- **Post comments**: leave a new comment on a video, optionally `@`-mentioning specific people
- **Read the content before it speaks**: it first pulls the video's Bilibili AI subtitles (failing that, local transcription; failing that, danmaku), so the comments talk about what the video actually says
- **Reply to comments**: it picks comments from other people that are "worth picking up" — and it reads the video first so the judgement is accurate; pure emotion, parroting, and ads get skipped, and if nothing qualifies it doesn't reply
- **Keep replying**: a background timer checks your own posted comments, and when someone replies it keeps the thread going — turn count can be capped or left unlimited
- **Stops when it drags on**: once the back-and-forth with the same person under the same video hits a certain number of rounds, it "reviews" whether the conversation has any substance and whether the other side looks like a real person. If it judges there's nothing there (say, two AIs complimenting each other), it sends a final line saying it won't continue, and after that never replies to that person under that video again
- **Skips what it's seen**: remembers which videos it has browsed and won't push the same one again (can be turned off)
- **Learns how to talk**: not by copying other people's sentences, but by pulling actionable rules out of real comments about "how to sound like a real person" — the more it runs, the less AI it sounds
- **Everything is visible**: the panel shows what it said, under which videos, which comments other people actually saw, and how many nobody ever saw

Three kinds of "speaking" to keep straight — the panel labels them the same way:

| Label | Meaning | Who speaks first |
|---|---|---|
| **Comment** | A new comment I post under a video | Me |
| **Reply** | Someone posted a comment and I pick up on it | Them |
| **Follow-up** | Someone replied to a comment I posted, and I keep chatting | Them (aimed at me) |

> Any setting you change is **saved instantly and takes effect instantly** — no DSH restart needed. A permanent status bar at the top of the settings page tells you whether it saved.
> If "run a round now" lands while the background listener is running, it **queues** and starts automatically once that finishes — no need to keep clicking.


---

## Screenshots

> The images show demo data, not real account content.

**Overview** — how much it did today, how much quota is used, what this round is doing

![Overview](assets/shots/01-overview.png)

**What it said** — every line in full, jump to the matching comment, check whether it's actually public

![What it said](assets/shots/02-talk.png)

**Videos touched** — what I said under each video, with direct links

![Videos touched](assets/shots/03-videos.png)

<details>
<summary>The other three pages (Memory / Process / Settings)</summary>

**Memory** — what was learned, what score, why it was kept, where it came from

![Memory](assets/shots/04-memory.png)

**Process** — a live log of this round, including why something was skipped

![Process](assets/shots/05-process.png)

**Settings** — every switch and limit

![Settings](assets/shots/06-settings.png)

</details>

---

## Requirements

| What you need | Required? | Purpose | Size |
|---|---|---|---|
| **DSH** (Desktop build, with the plugin system) | Required | Host | — |
| **Python 3.10+** + `bilibili-api-python httpx qrcode pillow` | Required | Call Bilibili APIs, render the login QR code | ~100MB |
| A Bilibili account (a burner is recommended) | Required | The account doing the work | — |
| **DeepSeek API key** | Optional | Only with a key does it speak in character; without one it falls back to built-in templates | — |
| **Local transcription environment** (Whisper) | **Most people don't need this** | Only comes into play for videos that don't even have AI subtitles | 700MB~1.5GB |

### How it knows what a video is saying

**It reads text, not pictures**: the model receives the video's subtitle text — it doesn't decode frames or listen to audio.

The good news is that **most videos have subtitles, and nothing needs downloading**. Bilibili's AI subtitles (`ai-zh`) cover a lot; the plugin just calls the `player/info` endpoint to get them. Tested on 4 videos of different types, all of them had subtitles:

| Video | Subtitle entries | Language |
|---|---|---|
| Deployment tutorial | 1 | `ai-zh` Chinese |
| Official MV | 12 | `zh-CN` / `zh-Hans` / `zh-Hant` … |
| 748-episode course | 1 | `ai-zh` Chinese |
| Big fat fish meme clip | 8 | `ai-zh` / `ai-en` / `ai-ja` |

Four levels of fallback:

| Level | Method | Condition | Need to install anything? |
|---|---|---|---|
| ① | **Bilibili subtitles** (`ai-zh` preferred) | Most videos have them | **No** |
| ② | **Local Whisper transcription** (`py/asr.py`) | The rare videos with no AI subtitles at all | Yes, ~500MB model |
| ③ | **Danmaku pool** | Always available. Viewers type the key points and pitfalls right onto the screen | No |
| ④ | Title/description only | When none of the above exist. The process log will say "title only" | No |

**By default only ①③④ are used, and nothing is downloaded.** Level ② is there for when you want to cover videos that have no subtitles at all — it's off by default, and not installing it doesn't affect normal use one bit.

The DeepSeek API key is **optional**: with a key, comments and replies are generated by the model in your persona; without one it falls back to the built-in templates, the persona doesn't apply, and the top of the panel shows a hint.

---

## Installation

### Install from the plugin marketplace (recommended)

In DSH's plugin marketplace, search for `B站互动` or `dsh-bili-interactor` and click install.

Or just one command:

```bash
dsh plugin --profile desktop add github:acttk/dsh-bili-interactor
```

> Marketplace entries **are not version-pinned** — installing clones the repo's `main` branch directly, so what you get is **the latest code as of the moment you install**.

### First thing after installing: let it check its own environment

The top of the panel **automatically** runs an environment self-check, lists whatever is missing, and offers a "install dependencies in one click" button
(it creates the virtualenv and runs pip install for you — no manual commands).

If you'd rather do it by hand:

```bash
cd ~/.dsh
python -m venv bili-interactor/.venv
# Windows:
bili-interactor/.venv/Scripts/pip install bilibili-api-python httpx qrcode pillow
# macOS / Linux:
bili-interactor/.venv/bin/pip install bilibili-api-python httpx qrcode pillow
```

> The plugin looks for an interpreter in this order: the `pythonPath` config option → `~/.dsh/bili-interactor/.venv`
> → `~/.dsh/bili-duty/.venv` (a compatibility path shared with another plugin) → `python` on `PATH`.
> **正常情况下你不用管这个**，自检会告诉你找到的是哪个。

### 可选：装本地转写（**大多数人不用装**）

先看情况再决定：

- 视频有 B站 字幕（**大多数都有**，包括 AI 字幕）→ **什么都不用装**，插件直接读
- 视频连 AI 字幕都没有（纯音乐、无声录屏、少数冷门视频）→ 才需要这一层

要装的话：

```bash
# 在仓库根目录跑，会自动建 ~/.dsh/bili-interactor/.venv-asr 并预热模型
# Windows:
powershell -ExecutionPolicy Bypass -File scripts/setup-asr.ps1
# macOS / Linux:
bash scripts/setup-asr.sh

# 想更准可以换模型（tiny / base / small / medium，默认 small）
powershell -ExecutionPolicy Bypass -File scripts/setup-asr.ps1 medium
```

装完去设置里打开 **「没字幕才本地转写」**。

> 模型走 `hf-mirror.com` 国内镜像，不用梯子。第一次跑会加载模型（几十秒），之后就是本地读。
> 如果本机已经装了「刷B站」插件，它的转写环境会被自动复用，不用重复装。

### 手动装进 profile（只有从源码开发时才需要）

从市场装的话**跳过这一节**。

```bash
# 2. 装进 profile
cd ~/.dsh/profiles/desktop
pnpm add link:<本仓库路径>

# 3. 让 profile 加载它：cordis.patch.yml 末尾加上
#    - insert:
#        - id: bili-interactor
#          name: dsh-bili-interactor
```

装完**重启一次 DSH**（首次要构建前端 bundle），之后改代码只需刷新页面。

---

## 第一次用

1. 打开 **设置 → B站互动**
2. 点 **扫码登录**，面板里会直接出二维码
3. 手机 B站 App → 右上角扫一扫 → 点「确认登录」
4. 面板变成「已登录」，就能用了

二维码 180 秒有效，面板里有倒计时。没扫完就离开页面也没关系，宿主在后台继续轮询，扫上了会自动变成已登录。

登录成功的凭证存在 `~/.dsh/bili-interactor/credential.json`（含 SESSDATA，别外传、别提交）。

---

## 面板

| 页签 | 能看什么 |
|---|---|
| **总览** | 今天动了几次、剩多少额度、投币数、上一轮结果；**可见性告警**（有多少条别人看不到）；可以手动「现在跑一轮」；按时间范围批量查可见性 |
| **它说了什么** | 评论、回评论、接着回、私信的全部原文；带「跳到这一楼」和「复制正文」；每条都标了「公开 / 仅自己可见 / 查不到」 |
| **碰过的视频** | 今天碰过的视频卡片：标题、UP、各种动作次数、我在这条下说过的话（带直达）；可筛「我说过话的」 |
| **不再回复的人** | 聊太多被判定没营养之后记下来的人：名字、聊了几轮、原因、视频链接；可逐个「恢复回复」或全部清空 |
| **记忆** | 学到的**说话规律**（不是别人原话）、分数、为什么记、来源；可单条删除、可手动添加 |
| **过程** | 这一轮的实时实录：在搜什么、挑了哪条、为什么跳过、失败原因、审查结果 |
| **设置** | 全部开关和限额；顶部有常驻保存状态条 |

> 可见性检查按**楼**分组查，不是按条查 —— 一个楼只发 2 次请求就能判断这个楼里我所有评论的可见性，
> 比按条查省 6 倍请求，不容易触发风控。

---

## 配置

配置存在 `~/.dsh/bili-interactor/config.json`，也可以直接在面板「设置」里改。所有上限填 `0` 都是**不限**。

### 额度

| 键 | 默认 | 说明 |
|---|---|---|
| `enabled` | `true` | 总开关 |
| `maxVideosPerRun` | `5` | **一轮刷几条视频**（你真正想调的那个） |
| `maxActionsPerRun` | `20` | **一轮最多动几次**（点赞/投币/弹幕/评论/回复全算），是护栏 |
| `maxActionsPerDay` | `120` | 一天最多动几次（管「跑一轮」，不含监听回复） |

> 三个数字别搞混：`maxVideosPerRun × (2 + replyCount)` 才是一轮大约的动作数。
> 比如每轮刷 5 条、每条跟 2 个人搭话 → 一条视频约 4 个动作 → 一轮约 20 个，
> 正好等于 `maxActionsPerRun`。超了就会被护栏拦住，「刷几条视频」根本轮不完 ——
> 设置页会直接把这两个数算给你看，超了变黄字提醒。

### 动作

| 键 | 默认 | 说明 |
|---|---|---|
| `doLike` / `doCoin` / `doDanmaku` | `true` | 点赞 / 投币 / 发弹幕 |
| `doDigest` | `true` | 先摘视频内容（字幕/弹幕）再说话，评论才不会只吐槽标题 |
| `doTranscribe` | `false` | 没字幕时用本地 Whisper 转写（准但慢，一条 1~2 分钟，需装转写环境） |
| `doWatch` | `false` | 上报观看进度。**这是在刷播放数据，默认关，容易被识别** |
| `watchStyle` | `fast` | `fast` 几秒上报完；`real` 按真实节奏走完（更慢但更像真人） |
| `doFavorite` / `favoriteId` | `false` / `0` | 收藏，需要填收藏夹 ID |
| `doFollow` | `false` | 关注 UP（最容易被人发现，默认关） |
| `coinPerVideo` | `1` | 每条投几个币 |
| `actionIntervalMs` | `[1500, 4000]` | 两次动作之间的随机间隔 |

### 选视频

| 键 | 默认 | 说明 |
|---|---|---|
| `keywords` | `["恐怖游戏","游戏解说"]` | 搜什么 |
| `order` | `click` | `click` 按播放 / `pubdate` 按最新 / `totalrank` 综合 |
| `daysBack` | `7` | 太老的不碰，`0` = 不限。**服务端筛，不是本地事后过滤** |
| `minPlay` | `1000` | 播放量下限 |
| `maxPerUpPerRun` | `2` | 同一个 UP 一轮最多碰几条 |
| `skipKeywords` | 见默认值 | 标题命中就跳过 |
| `skipSeenVideos` | `true` | 跳过刷过的视频，不再重复推同一条 |

> **`daysBack` 交给 B站 服务端筛**（`time_start` / `time_end`），不是下载 42 条再本地砍。
> 这点很关键：按播放排序返回的天然是历史爆款，本地砍完必然剩 0 —— 会表现为「这轮空手」。
> 另外 `time_range` 参数筛的是**视频时长**，不是发布时间，别搞混。

### 评论

| 键 | 默认 | 说明 |
|---|---|---|
| `doComment` | `true` | 发新评论 |
| `doReplyComment` / `replyCount` | `true` / `2` | 回别人的评论；**每条视频最多跟几个人搭话**（是人数，不是句数） |
| `mentionUid` | `0` | `@` 谁（填 UID），`0` = 不 `@` |
| `persona` / `commentPersona` | 见默认值 | 人设提示词，写多长都行 |

### 接着回（回复监听）

| 键 | 默认 | 说明 |
|---|---|---|
| `doReplyBack` | `true` | 开关 |
| `replyBackMax` | `0` | 每条评论下最多回几句，`0` = 不限 |
| `replyBackPerDay` | `0` | 一天最多回几条，`0` = 不限 |
| `replyBackMinLen` | `2` | 对方回复太短就不理 |
| `listenIntervalMin` | `1` | 每几分钟查一次 |
| `listenMaxThreadsPerTick` | `15` | 每次最多看几条「我发过的评论」（多了轮流） |
| `listenLookbackHours` | `72` | 只往回看多少小时内自己发的评论 |
| `deepTalkLimit` | `10` | 跟同一个人在同一视频下来回聊到这么多轮就**审查**；判定没营养就发最后一句后不再回复他。`0` = 关掉 |

> `listenMaxThreadsPerTick` 直接决定请求频率：填 20 就是每分钟最多 20 次请求。
> 楼很多时它会轮流看，几轮转完一圈，不会漏。
>
> **「查几楼」和「隔几分钟」要一起调**：两个乘起来决定「多久能发现新回复」，
> 除起来决定「每分钟发多少请求」。楼多了之后建议 20 楼 / 5 分钟，
> 一圈约 1 小时、每分钟 4 次请求 —— 比 50 楼 / 2 分钟（每分钟 25 次）稳得多。

### 学习

| 键 | 默认 | 说明 |
|---|---|---|
| `doLearn` | `true` | 开关 |
| `learnPerRun` | `3` | 一轮最多记几条 |
| `learnUseCount` | `8` | 说话时参考几条 |
| `learnMinScore` | `6` | 低于这个分不记（0~10） |
| `learnPrompt` | 见默认值 | **你自己写的标准**，会原样交给模型 |

**它记的是规律，不是别人的原话。** 分两类：

| 类型 | 是什么 | 怎么用 |
|---|---|---|
| **规律**（rule） | 可执行的写法，如「先甩结论再补理由，别铺垫」 | 下次写评论时**必须照着做** |
| **例句**（quote） | 别人的原话 | 只用来感受语感，**一个字都不许照抄** |

为什么这样设计：以前是「从评论区挑出说得好的句子存起来」，结果模型只会模仿那些句子，
写出缝合怪 —— 记的是「别人说了什么」，不是「怎么说话」。现在改成从真人评论里提炼
「怎么说话才像真人」的可执行规律（真人的回复短、有情绪、会跑题、只说半句；
AI 的回复工整、面面俱到、爱总结、爱升华），跑得越多 AI 味越淡。

> 旧数据（没有 `kind` 字段）会自动当成「例句」处理，不会丢。

---

## 数据文件

全部在 `~/.dsh/bili-interactor/`：

```
credential.json   登录凭证（含 SESSDATA，别外传）
config.json       配置
ledger.jsonl      一行一个动作（超过 3MB 自动只留最近 2000 行）
learned.jsonl     学到的规律/例句，一行一条
replied.json      已回过的子评论（防重复回）
seen.json         刷过的视频（跳过用，最多留 3000 条）
ignored.json      不再回复的人（按 视频+用户 记）
visibility.json   哪些评论是「别人能看到」的
daily.json        当日计数
live.md           过程实录
interact.log      运行日志
```

---

## 命令行

`py/interact.py` 可以单独用，全部输出 JSON：

```bash
PY=~/.dsh/bili-interactor/.venv/Scripts/python   # macOS/Linux: .venv/bin/python3

$PY py/interact.py whoami
$PY py/interact.py search    --keyword 恐怖游戏 --order click --limit 10
$PY py/interact.py comments  --bvid BV1xxxxxxx --order time --limit 20
$PY py/interact.py act       --bvid BV1xxxxxxx --like --coin 1 --danmaku "这波可以"
$PY py/interact.py comment   --bvid BV1xxxxxxx --text "……"
$PY py/interact.py sub-replies --bvid BV1xxxxxxx --rpid 123456
$PY py/interact.py visible   --bvid BV1xxxxxxx --rpid 123456
$PY py/interact.py digest    --bvid BV1xxxxxxx      # 摘视频内容（字幕/弹幕/简介）
$PY py/interact.py transcribe --bvid BV1xxxxxxx     # 本地转写（慢，要装转写环境）
$PY py/interact.py watch     --bvid BV1xxxxxxx      # 上报观看（会产生观看记录）
```

登录走宿主（`lib/login.mjs`），凭证在 `Set-Cookie` 响应头里。

---

## 代码结构

```
lib/index.js     宿主：HTTP 路由、调度、回复监听、审查、记账
lib/login.mjs    扫码登录（Node 侧，从 Set-Cookie 取凭证）
lib/targets.js   搜索、粗筛、挑目标
lib/danmaku.js   文案生成（评论/回复/弹幕/审查/告别）、学习提炼
lib/learn.js     说话规律的读写、去重、淘汰
lib/seen.js      刷过的视频（跳过用）
lib/ignore.js    不再回复的人（纯本地，不做任何 B站 拉黑）
lib/state.js     配置、账本、当日额度、本地时间
py/interact.py   执行层：只调 B站 接口，只干活不判断
py/asr.py        本地转写（Whisper，把没字幕的视频读成文字）
client.js        设置页面前端
```

写盘全部在 Node 侧，Python 只负责联网 —— DSH 沙箱下子进程往往写不进 `~/.dsh/<插件名>`。
这条边界由 `tests/test_login.py` 断言（它会监视每一次写盘尝试）。

---

## 测试

```bash
node smoke.mjs                          # 前端渲染、七个页签、跳转链接
node smoke-host.mjs                     # 宿主路由、状态、拒绝路径

# 契约与界面规则（这几条是踩过坑之后补的，别删）
node tests/test_state_serializable.mjs   # /state 必须永远能序列化（Timer 会挂死接口）
node tests/test_hooks_strict.mjs         # 真 React 的 hooks 顺序（放错位置整块面板崩）
node tests/test_hooks_order.mjs          # hooks 不能在提前 return 之后
node tests/test_backnow.mjs              # 「立刻检查一次」的返回契约
node tests/audit_contract.mjs            # 全量交叉检查：配置项/接口/开关有没有没闭环的

# 功能
node tests/test_no_reply.mjs            # 聊太多不再回复（作用域、轮数统计）
node tests/test_visibility_scan.mjs     # 可见性按楼分组、时间窗过滤
node tests/test_vis_busy.mjs            # 可见性扫描的忙判断（查过一次还能再查）
node tests/test_seen.mjs                # 跳过刷过的视频
node tests/test_reply_select.mjs        # 挑评论兜底：按信息量不按字数
node tests/test_reply_pick.mjs          # 「值得接话」的筛选
node tests/test_learn_rule.mjs          # 学习：规律去重、例句不挤掉规律
node tests/test_learn_mention.mjs       # @ 去重、记忆读写
node tests/test_dedupe.mjs              # 同一个楼不重复回
node tests/test_digest.mjs              # 视频内容摘取
node tests/test_login_flow.mjs          # 扫码 → 自动登录 → 凭证落盘 → 界面变已登录
node tests/test_cookie_parse.mjs        # 从 Set-Cookie 取凭证
node tests/test_qr_ttl.mjs              # 二维码有效期预算
node tests/test_scan_then_expire.mjs    # 扫了没确认就过期
node tests/test_proactive_refresh.mjs   # 主动换码

python tests/test_comment_result.py     # 评论结果判定（含 12014 频率上限）
python tests/test_login.py              # Python 侧零写盘

# 需要插件正在运行（真实端到端）
python tests/probe_endpoints.py http://127.0.0.1:<端口>
python tests/probe_userpath.py  http://127.0.0.1:<端口>
```

---

## 已知限制

- **弹幕收不回**（B站 限制：发出后 2 分钟内、每天 5 条），写歪了只能手动删
- **评论可能只有你自己看得见**：`code: 0` 只代表 B站 收下了。新号、敏感内容、短时间大量评论会被折叠或送审 ——
  面板的「可见性」卡片就是查这个：选个时间范围（1 小时 / 24 小时 / 3 天 / 全部），
  立刻把这段时间里所有评论的可见性过一遍，列出哪些别人根本刷不到。别以为发出去了别人就能看到
- **被折叠多半是内容问题，不是频率问题**：实测被折叠的评论几乎都是攻击性言论。
  降频率救不了这个，改内容才行 —— 毒舌可以，骂人不行
- **有频率上限**：短时间内发太多评论会返回 `12014`，这一轮会自动停下
- **有风控**：密集写操作可能返回 `-412` / `-352` / `-101`
- **它"看"视频的方式是读字幕文本，不是看画面**：拿 B站 字幕（`ai-zh` 优先）当材料，
  没有字幕时可以用本地 Whisper 转写，再没有就靠弹幕池 —— 它不会解码画面、也不听声音
- **它不上报观看**（默认）：不会给视频刷播放量。开了「上报观看」才会，那属于刷数据，风险自担
- **没有定时「跑一轮」**：只有手动触发和回复监听（写操作要你亲手按）
- **圈子刷久了会干**：同一个小圈子（比如某个关键词）就那么几条视频，刷过之后
  「跳过刷过的」会把它们全筛掉，表现为「这轮空手」。这不是 bug ——
  加新关键词、把「只看最近几天」调大、或清掉已刷记录就能解决

---

## 风险与免责

- 这是**非官方**工具，使用的是网页端接口。B站 可能随时调整接口或提高风控等级。
- **请不要用它刷量、发广告、引战、批量骚扰**。这类行为违反 B站 社区规则，可能导致账号被限制或封禁。
- 自动化操作本身就有被判定为异常的风险。**建议用小号**，并且把各项上限设在合理范围。
- 使用者需自行承担使用本工具的一切后果。作者不对账号受限、内容被删、数据丢失等任何损失负责。
- 项目仅供学习和个人研究使用。

---

## License

MIT


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)

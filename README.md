# usage-lens

**中文** | [English](README.en.md)

一个读取 cc-switch 本地数据库的零依赖用量分析工具。

## 为什么做这个工具

部分模型服务或中转不会提供缓存读写用量。于是，同样的长上下文请求：

- 经过会报告缓存的渠道，重复命中的上下文会计入 `cache_read`；
- 经过这个中转，缓存字段是 0，上下文则看起来都像普通 `input`。

cc-switch 默认把 input、output、缓存读和缓存写相加显示。缓存字段缺失时，这个总量会显得更少；
而本地费用估算也可能把本可按缓存价计算的上下文按普通输入价估算，显得更贵。只看单一总量，
就很难分辨是工作量变化，还是中转的缓存上报方式不同。

Usage Lens 并列展示多个 token 口径、排除缓存未上报记录后的命中率，并标出缓存数据缺失的行，
帮助区分实际输入/输出、缓存复用和上报差异。它不会补造中转没有返回的缓存数据，也不替代上游账单。

## 背景：为什么要多口径

cc-switch 的默认 token 统计 = 输入 + 输出 + 缓存读 + 缓存写。能报告缓存的渠道会把缓存读计入总量；
不报告缓存的渠道则可能把这些 token 记作普通输入。因此跨渠道直接比较默认总量，会受到缓存上报差异影响。

## 安装

```bash
npm link        # 可选：注册 ulens 全局命令
# 或直接 node bin/cli.js
```

要求 Node >= 22.5（使用内置 node:sqlite，无第三方依赖）。

## HTML 报告

```bash
ulens html                    # 最近 30 天，写入 ./cc-usage-report.html
ulens html --out ~/usage.html
ulens html --all              # 覆盖数据库里所有可读历史
```

生成单个自包含 HTML（数据内嵌，无外部请求），双击即可打开。页面内可切换近 7 / 14 / 30 / 60 天、
当天或全部（从数据库能读到的最早一天开始），也可自选起止日期、切换统计口径；
当前视图会写进 URL hash，可收藏。选择“当天”时，走势按 30 分钟一格显示（48 个时段）；选择更长范围时按天显示。
跨天视图里点击任意一天的柱子即可下钻到当天的 30 分钟视角，点“返回每日视图”回到原范围；
只有天级汇总、没有请求级明细的日期会提示无法查看分时。
“时段趋势”区域可以选择任意一个 30 分钟时段，查看该时段在每天的用量变化趋势；
cc-switch 默认只保留约最近 30 天的请求级明细，更早日期仅有天级汇总，会在时段趋势中按原日期留空并提示分时覆盖天数。
“每日走势”和“时段趋势”两个图表也可以点击标题折叠或展开，默认展开。
“历史记录”同样支持折叠；所有可折叠分区的展开状态保存在浏览器 localStorage，刷新页面后保持。
在当天分时视图中点击任意柱子，会把下方“时段趋势”同步切换到该 30 分钟时段。
“历史记录”分区列出每种口径的单日最高值和首次出现日期，统计范围是页面已加载的数据；
并列最高时显示最早日期。静态报告需要覆盖全部历史时使用 `ulens html --all`。

### 实时本地页面

```bash
npm run serve                 # 前台启动，打开 http://127.0.0.1:4782
npm run serve -- --port 4783  # 自定义端口
npm run serve:background     # 后台启动
npm run serve:stop           # 停止后台服务
ulens serve                 # 打开 http://127.0.0.1:4782，每 5 分钟自动刷新，也可手动刷新
ulens serve --db /path/to/cc-switch.db
```

服务以前台方式运行，终端会显示日志，按 Ctrl+C 停止。
后台模式的 PID 文件和日志分别位于 `~/.usage-lens/serve.pid` 和 `~/.usage-lens/serve.log`；
可用 `npm run serve:background -- --port 4783` 指定端口。停止命令会向服务发送 SIGTERM。

项目中的 HTML 是不含用量数据的模板，数据仅由同源的本机后端读取并返回给本机浏览器。
服务只监听回环地址 `127.0.0.1`；不会将数据库或用量数据上传到 GitHub 或其他服务器。
每次手动刷新或每 5 分钟自动刷新时，后端都会重新读取 cc-switch 数据库。
页面默认范围是最近 30 天，含“当天 / 近 7 天 / 近 14 天 / 近 30 天 / 近 60 天 / 全部”快捷选项，
“全部”从数据库能读到的最早一天开始；后端每次刷新都会重读全量历史，因此页面内可随时切换任意档位。
“按模型”“按会话”“按应用”排行默认折叠；两个图表支持点击标题折叠，默认展开。选择“当天”时走势按 30 分钟一格；更长范围仍按天统计。
跨天视图同样支持点击某一天的柱子进入当天分时视角，只有天级汇总的日期会提示无法查看。
“时段趋势”区域可以选择一个 30 分钟时段，按当前日期范围对比它每天在同一时段的用量变化；没有分时明细的日期留空并提示。

### cc-switch 数据库位置

默认自动查找 `~/.cc-switch/cc-switch.db`，并探测常见配置目录。Windows 会检查 `%USERPROFILE%\.cc-switch\cc-switch.db`；macOS 和 Linux 使用各自的 home 目录。cc-switch 自定义了数据目录时，请用环境变量显式指定。数据库路径优先级为：`--db` > `CC_SWITCH_DB` > `CC_SWITCH_HOME` > 自动探测。可这样指定：

```bash
ulens serve --db /完整路径/cc-switch.db   # 单次指定，优先级最高
export CC_SWITCH_DB=/完整路径/cc-switch.db
export CC_SWITCH_HOME=/完整路径/.cc-switch # 目录，程序会追加 cc-switch.db
```

环境变量对 CLI 和本地后端都生效；启动后端时会打印实际使用的数据库路径。“按模型”“按会话”“按应用”排行均可折叠，默认折叠。

## 用法

```bash
ulens [dimension] [options]

# 最近 8 天按天
ulens day --from 2026-10-08

# 按模型，按「去缓存 token」排序
ulens model --from 2026-10-13 --metric fresh

# 按 opencode 会话（带标题），看钱花在哪
ulens session --from 2026-10-13 --metric cost --limit 10
```

### 维度

| 维度 | 含义 |
|---|---|
| `day` | 按天（默认） |
| `model` | 按模型 |
| `app` | 按应用（claude / opencode / codex ...） |
| `session` | 按 opencode 会话，自动关联会话标题 |
| `day+model` | 天 × 模型 |
| `day+app` | 天 × 应用 |

### 列（口径）

| 列 | 公式 | 回答的问题 |
|---|---|---|
| `real` | in + out + cacheRead + cacheCreate | cc-switch UI 的口径 |
| `fresh` | in + out | 真正进出模型的新 token（去缓存幻影） |
| `context` | in + cacheRead | 上下文搬运量（背了多少上下文跑） |
| `output` | out | 生成量（工作量代理指标） |
| `cost` | 估算美元 | 本地定价折算，非上游账单 |

`extra` 列显示 cache 占比，便于一眼识别「缓存驱动」的日子。

## 数据来源

只读访问 `~/.cc-switch/cc-switch.db`，自动合并两个存储时代：

- `proxy_request_logs`（2026-09-16 起，请求级明细，含 session_id）
- `usage_daily_rollups`（2026-09-15 及以前，天级汇总）

仅大小写不同的模型 ID 会合并为同一个模型，显示最近日期使用的写法。
session 维度额外只读访问 `~/.local/share/opencode/opencode.db` 关联标题，
失败时静默降级。数据库被 cc-switch 写锁占用时自动快照到临时目录再读。

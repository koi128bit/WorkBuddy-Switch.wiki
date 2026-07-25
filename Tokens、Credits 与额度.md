用量页统一展示 WorkBuddy、Trae CN 与 TRAE Work，但保留各自的数据口径：WorkBuddy
解析本地记录并单独查询周期额度，Trae 则展示对应官方 API 返回的用量与额度。

<p align="center">
  <img
    src="https://raw.githubusercontent.com/koi128bit/WorkBuddy-Switch/main/.github/assets/usage-dashboard.png"
    width="1120"
    alt="WorkBuddy Switch 用量分析页"
  />
</p>

## 数据来源

| 提供方与数据 | 来源 | 特点 |
|:---|:---|:---|
| WorkBuddy Tokens、请求数、本地 Credits | `~/.workbuddy/projects/**/*.jsonl` | 在 Mac 本机解析，兼容 `providerData.rawUsage` 与 `providerData.usage` |
| WorkBuddy 会话所属账号 | `~/.workbuddy/workbuddy.db` 的 `sessions.user_id` | 每次聚合按会话当前 owner 归属 |
| WorkBuddy 周期额度 | WorkBuddy 官方资源接口 | 只提供当前登录账号的周期总额，不提供模型级账单 |
| Trae Tokens、请求与 Credits | Trae CN / TRAE Work 官方用量 API | 按所选日期拉取完整分页后在本机聚合 |
| Trae 套餐额度 | 对应 Trae 官方额度 API | 可能以 Credits 或请求次数表示，也可能是无限额度 |

WorkBuddy 无法映射到会话 owner 的日志仍计入“全部账号”，但不会进入任何具体账号的
筛选结果。Trae 已保存账号可使用其 Keychain 快照查询；凭据过期时需先打开对应 Trae
客户端完成登录刷新。

## 时间范围

默认范围是 **今天**：

- 今天：按 Mac 当前时区，从今天 00:00 到现在；趋势按小时。
- 7 天：今天及前 6 天；趋势按天。
- 30 天：今天及前 29 天；趋势按天。
- 全部：扫描到的全部本地记录。
- 自定义：开始日和结束日都包含在统计内，按 Mac 当前时区划分。

账号、模型和日期筛选同时生效。页面顶部总量和下方明细都遵循当前筛选。Trae 会把日期
边界传给官方 API，再对返回记录按本机时区聚合。

## WorkBuddy Token 统计公式

每条 assistant 消息按 WorkBuddy 记录的原始字段计算：

```text
净输入 = prompt - 缓存读取 - 缓存写入
输出   = completion
缓存读 = prompt_cache_hit_tokens 等兼容字段
缓存写 = cache_creation_input_tokens、prompt_cache_write_tokens 等兼容字段
思考   = completion_thinking_tokens 等兼容字段（输出的子集）

总量   = 净输入 + 缓存读取 + 缓存写入 + 输出
       = prompt + completion
```

思考 Token 已包含在输出中，不会再次加入总量。缓存读取和缓存写入都会从净输入扣除，
再作为独立分项展示，因此总量不会重复计算。

图表坐标使用 K、M、B 单位，例如 `2.4M`，不会显示科学计数法。

## Trae Token 与额度如何统计？

Trae 用量记录由官方接口按请求返回。每条记录读取：

```text
总量 = 输入 + 输出 + 缓存读取 + 缓存写入
Credits = 官方记录中的 amount
请求数 = 有效用量记录条数
```

如果接口没有独立提供思考 Token，界面不会猜测。套餐额度根据官方响应显示为 Credits
或请求次数；无限套餐显示无限，不会用一个人为的大数字代替。按量付费消耗与套餐名也
以接口实际返回为准。

应用会分页读取所选区间的完整记录。如果响应含有无法识别的行、声明总数和收到总数
不一致，或分页在完成前停止，应用会报错而不是展示可能不完整的合计。

## WorkBuddy 去重与归属

- 优先使用消息 ID 去重；
- 缺少消息 ID 时使用稳定内容指纹；
- 会话 owner 在聚合时读取最新 `sessions.user_id`；
- 跨账号迁移后，该会话全部历史本地 Tokens/Credits 会归到目标账号；
- 原始 JSONL 不会因查看用量而被修改。

## WorkBuddy Credits 为什么分两种？

### 本地可归因 Credits

模型和会话的 Credits 只累加本地日志中明确存在的 `rawUsage.credit` 数值。记录没有该字段
时显示为 0，应用不会根据 Token 数量或模型名称猜测。

### 服务端周期额度

WorkBuddy 的资源接口返回当前登录账号整个计费周期的已用、剩余和重置时间。它不提供
Kimi K3 或其他模型各自的官方账单。

因此页面会并列展示：

- 当前筛选的本地 Credits；
- 当前账号服务端周期已用；
- 当前账号在该周期内的本地可归因 Credits；
- “未归因” = 服务端周期已用 - 当前账号本地可归因值。

“未归因”不代表某个具体模型。选择非当前账号时，不显示当前账号的服务端额度，避免
造成错误归属。

## Kimi K3 已消费很多，但模型 Credits 偏低

这是数据口径差异，不是把 Token 换算成 Credits 的问题。即使 WorkBuddy 显示周期消费
超过 2000 Credits，如果部分 Kimi K3 日志没有 `rawUsage.credit`，本地模型值也会更低。

请以“当前账号服务端周期已用”作为账号总额；模型本地值只表示能够从本机记录明确归因
的部分。详见 [常见问题](常见问题#为什么-kimi-k3-的-credits-低于-workbuddy-周期已用)。

## 刷新频率

| 数据 | 自动刷新 | 立即刷新 |
|:---|:---|:---|
| WorkBuddy 会话与本地用量 | 每 15 秒增量刷新 | 用量页、概览或菜单栏刷新按钮，或 `⌘R` |
| Trae 官方用量 | 以 15 秒为刷新目标 | 用量页、概览或菜单栏刷新按钮，或 `⌘R` |
| 当前提供方完整用量与额度 | 默认 10 分钟，可设 5/10/30/60 分钟 | 概览或菜单栏刷新按钮，或 `⌘R` |

首次启动会自动加载，不需要先进入用量页。短暂读不到本地文件时会进行退避重试。

## 为什么结果可能与客户端不同？

- 当前筛选默认是“今天”，而客户端可能显示整个周期；
- 选中了某个账号或模型；
- WorkBuddy 部分记录没有官方 usage 或 credit 字段；
- WorkBuddy 日志尚未落盘，等待 15 秒或按 `⌘R`；
- WorkBuddy 会话已迁移，历史用量按新的 owner 归属；
- Trae API 的字段、账期或数据更新时间与客户端界面不同；
- 客户端升级后修改了本地格式或远程响应。

逐项排查见 [故障排查](故障排查)。

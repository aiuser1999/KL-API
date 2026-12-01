# 接口报 401 和 429，先别改代码：按原文分三类的排查表

> 本文首发于 KL API 国际站（kl-api.info），原文：https://kl-api.info/guides/kl-api-401-429-timeout
> 报错原文与状态码来自对 agent.kl-api.info 的真实请求，采集时间 2026-11-21 与 2026-12-02。
> 文中报错原文来自 KL API 国际站（kl-api.info）网关的真实请求，采集时间 2026-11-21 与 2026-12-01。

## 先说答案

报错了先别改代码，按下面三类对号入座：

- **401**：身份没过。Key 没带、带错、被禁用、账户欠费，都落在这一类。
- **429**：请求太快，或者钱用完了。两种完全不同，处理方式也相反。
- **超时 / 没有响应**：要么请求没走到，要么模型算得慢。要分两个数看。

分类看的不是状态码，是**报错正文里那串英文**。状态码一样，英文不一样，该做的事可能正好相反。下面每一类都贴了真实原文和该怎么做。

## 一、先看这一张表

| 状态码 | 本质 | 先查什么 | 典型原文 |
|---|---|---|---|
| 401 | 没证明你是谁 | Key 是否带对、是否被禁用、是否欠费 | `lab token denied`、`Invalid token` |
| 429 | 请求太快或额度用完 | 频率、并发、余额 | `Throttling.RateQuota`、`insufficient_quota` |
| 超时 | 请求没走到或算得慢 | 网络连通、首字节耗时 | 无，属于客户端异常 |
| 5xx | 上游服务自己出问题 | 是否可重试 | `InternalError`、`ServiceUnavailable` |

状态码是报错开头那个三位数。错误码是正文里那串英文，它比状态码说得更细。

顺序就一句：**先看状态码，再看错误码原文，最后才动代码。**

## 二、第一步：先用 curl 绕开代码试一次

在终端里发一个最简单的请求，不经过你的代码。curl 也报同样的错，问题就不在代码里，改参数是白忙。

不带 Key 请求模型列表：

```bash
curl -sS https://agent.kl-api.info/v1/models
```

Windows PowerShell 把 `curl` 换成 `curl.exe`，其余一样。

返回下面这样，说明网关是通的，问题在身份：

```json
{"error":{"message":"lab token denied (request id: 20261201232619372078820OFdbzkoz)","type":"new_api_error"}}
```

带上 Key 再发一次（先把环境变量 `KL_API_KEY` 设成你的 Key）：

```bash
curl -sS https://agent.kl-api.info/v1/models -H "Authorization: Bearer $KL_API_KEY"
```

返回模型列表，说明地址、Key 都对，问题在你自己的代码里。还报 401，看下一节。

## 三、401 的几种原文，处理方式不一样

| 情形 | 你会看到的原文 | 怎么确认 |
|---|---|---|
| 完全没带 `Authorization` 头 | `lab token denied (request id: ...)` | 看请求头有没有真的发出去 |
| 带了 Key，但少了 `Bearer` 前缀或前缀拼错 | `Invalid token (request id: ...)` | 前缀要正好是 `Bearer `，大小写也别错 |
| Key 写错或已失效 | `Invalid token (request id: ...)` | 到控制台复制一遍，别手打 |
| Key 被禁用或删除 | 同样是 `Invalid token` | 控制台里看这条 Key 还在不在 |
| 账户欠费 | `Access denied, please make sure your account is in good standing.` | 看余额，不是看 Key |

有一点容易搞反：**没带请求头和前缀写错，原文不是同一句。** 空手不发头，网关判你没给凭证，回 `lab token denied`；带了 Key 却漏了 `Bearer `，网关收到了凭证但认不出来，回 `Invalid token`。前两行是 2026-12-02 对同一个接口分别实测的：

```
不带 Authorization 头：401 {"error":{"message":"lab token denied (request id: ...)","type":"new_api_error"}}
带 Authorization 但缺 Bearer 前缀：401 {"error":{"message":"Invalid token (request id: ...)","type":"new_api_error"}}
带了错 Key：401 {"error":{"message":"Invalid token (request id: ...)","type":"new_api_error"}}
```

**第四种最容易被误判成 Key 错。** 原文里出现 `account`、`billing`、`good standing` 这类词，直接去查余额，别在 Key 上耗时间。

报错里的 `request id` 顺手复制下来。提工单时带上它，对方能直接定位到那一次请求，比说一句「我调不通」有用得多。

## 四、429 有两种，混着查永远查不出来

| 类型 | 典型原文 | 本质 | 处理 |
|---|---|---|---|
| 频率超限 | `Requests rate limit exceeded, please try again later.`（`Throttling.RateQuota`） | 单位时间的请求数或 token 数超了 | 降频、退避重试、把请求拆小 |
| 额度耗尽 | `insufficient_quota`（`Throttling.AllocationQuota`） | 钱或配额用完了 | 充值，重试无用 |

怎么分：原文里有 `rate` 是频率，有 `quota`、`insufficient`、`balance` 是额度。前者等一等能过，后者等多久都过不去。

退避重试要越等越久，比如 1 秒、2 秒、4 秒，并且给重试次数和总时长都设上限。无限重试只会让限流拖得更久。

### 一个反直觉的坑：Key 填错，返回的却是 429

```text
You have used invalid tokens multiple times, please wait 120 seconds before trying again
```

看到这句，**不要去查额度，也不要去查频率**。这是被临时封了，只能等。

网关按出口 IP 计数，同一个出口 IP 在窗口内累计 6 次用无效 Key 请求，就被封 120 秒。出口 IP 是你网络对外显示的那个地址，办公室共用一条网的同事填错 Key，也会连累你。封禁按 IP 算，不按 Key 算，所以封禁期内换成正确的 Key 一样被拒。

更麻烦的是，**封禁期内每再发一次请求，120 秒就重新计时**，越试等得越久。

这时只做一件事：停手，确认 Key 本身对不对，冷却结束再试。第一次看到 401 `lab token denied` 时就该停下来核对，而不是反复重试。

## 五、超时：两个数分开看

超时先分清「连不上」和「连上了但算得慢」。这两个数 curl 能直接打出来：

```bash
curl -o /dev/null -s -w "connect=%{time_connect}s  ttfb=%{time_starttransfer}s\n" \
  https://agent.kl-api.info/v1/models \
  -H "Authorization: Bearer $KL_API_KEY"
```

Windows PowerShell 没有 `/dev/null`，把输出丢掉改成 `-o NUL`：

```powershell
curl.exe -o NUL -s -w "connect=%{time_connect}s  ttfb=%{time_starttransfer}s\n" https://agent.kl-api.info/v1/models -H "Authorization: Bearer $env:KL_API_KEY"
```

看到一行 `connect=...s  ttfb=...s` 就是跑通了：

- `connect` 是连上服务器花的时间。这个数大，是网络或线路问题。
- `ttfb` 是等到第一个字返回花的时间。这个数大，是模型在算或在排队。

前者换线路，后者换模型或少塞点内容。

## 六、Key 和地址都没错还报错，看是不是上游

报错里出现厂商自己的错误码，说明请求已经穿过网关，问题在模型厂商那边：

| 情形 | 典型原文 | 怎么确认 |
|---|---|---|
| Key 无效（上游判） | `invalid_api_key`（`InvalidApiKey`） | 出现厂商错误码说明请求已到上游 |
| 账户欠费 | `Access denied, please make sure your account is in good standing.`（`Arrearage`） | 看余额 |
| 频率超限 | `Requests rate limit exceeded, please try again later.`（`Throttling.RateQuota`） | 降频加退避 |
| 额度耗尽 | `insufficient_quota`（`Throttling.AllocationQuota`） | 充值，重试无用 |
| 断连 | `Client disconnected before task finished!`（`ClientDisconnect`） | 检查中间层超时 |
| 上游故障 | `InternalError`、`ServiceUnavailable` | 可重试，配合退避 |

简单分法：报错里出现 `new_api_error`，是网关层，问题在你的请求或账户；出现上游厂商的错误码，问题在模型侧。

## 七、三步走完，不用改一行代码

1. 用 curl 发一个最简单请求，把问题和代码切开。
2. 读错误码原文，不要只读状态码。
3. 换一个模型再试一次。换模型好了是模型或路由问题，一样坏是身份或网络问题。

这三步都不涉及改代码，五分钟能走完。走完再决定是改 Key、改频率，还是改超时。

完整的排查顺序，连同每类报错的原文和出处，整理在这里：[API 报 401、429、超时怎么排查](https://kl-api.info/guides/kl-api-401-429-timeout)。

---

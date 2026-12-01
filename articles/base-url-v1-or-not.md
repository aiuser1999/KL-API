# base_url 到底带不带 /v1：一张表说清 OpenAI、Anthropic 和各家客户端

> 本文首发于 KL API 国际站（kl-api.info），原文：https://kl-api.info/guides/openai-compatible-api
> 网关返回的原文来自真实请求，采集时间 2026-11-21 与 2026-12-01。
> 文中网关返回的原文，来自 KL API 国际站（kl-api.info）的真实请求，采集时间 2026-11-21 与 2026-12-01。

## 先说答案

**带不带 `/v1`，看你调用的那个库会不会自己拼路径。**

- **OpenAI 系**（OpenAI 官方 SDK、绝大多数第三方库、Cursor）：地址带 `/v1`，写成 `https://agent.kl-api.info/v1`。
- **Anthropic 系**（Anthropic 官方 SDK、Claude Code）：地址**不带** `/v1`，写成 `https://agent.kl-api.info`，因为这个 SDK 自己会拼 `/v1/messages`。

一句话：**库帮你拼了，你就少写一层；库不拼，你就得写全。**

写错的后果也不一样：多写一层会直接报 404，少写一层却返回一段**看起来没报错的 HTML**，更难发现。实测结果在第三节。

## 一、要填的其实只有两个值

不管用什么客户端，要填的就是地址和模型名：

| 要填的 | 值 | 说明 |
|---|---|---|
| base_url（OpenAI 协议） | `https://agent.kl-api.info/v1` | 停在这一层，后面由 SDK 拼 `/chat/completions` |
| base_url（Anthropic 协议） | `https://agent.kl-api.info` | 停在这一层，后面由 SDK 拼 `/v1/messages` |
| 模型名 | 照模型清单抄 | 一字不差，别猜 |

模型名和地址无关，但它是另一个最常见的 404 来源。

## 二、一条命令，三分钟确认地址对不对

别猜，用 curl 请求一次模型列表就知道：**地址对和地址错，返回的东西完全不一样。**

用一个故意写错的 Key 请求（免得把真 Key 贴进命令行）：

```bash
curl -sS https://agent.kl-api.info/v1/models -H "Authorization: Bearer sk-invalid-test"
```

Windows PowerShell 把 `curl` 换成 `curl.exe`，其余一样。

**返回下面这样，说明地址是对的**，问题只可能在 Key 或模型名：

```json
{"error":{"message":"Invalid token (request id: ...)","type":"new_api_error"}}
```

注意这是一个 401，但它证明了三件事：域名通、路径存在、网关在正常应答。这三点成立，地址就是对的。

**返回一段 HTML**（开头是 `<!DOCTYPE html>`，内容是控制台首页），说明地址写错了，通常是少了 `/v1`。这种最坑：状态码是 200，看着不像报错。很多客户端会当成正常响应，接着在解析 JSON 时报一句看不懂的语法错误，你就跑去查解析库，方向从一开始就错了。

不带 Key 请求同一个地址，返回的是另一句原文，可以顺便对照：

```
401 无 Key：{"error":{"message":"lab token denied (request id: ...)","type":"new_api_error"}}
```

记住这两句原文比记住状态码有用：`lab token denied` 是没带 Key，`Invalid token` 是 Key 不对。

## 三、四种写法，实测结果

同一个网关，同一个模型，只改地址，结果如下：

| 写法 | 实际请求到的路径 | 返回 |
|---|---|---|
| OpenAI SDK，地址带 `/v1`（正确） | `POST /v1/chat/completions` | 正常返回 |
| OpenAI SDK，地址少 `/v1` | `POST /chat/completions` | **200 加一段 HTML**，前端报 JSON 解析错误 |
| Anthropic SDK，地址不带 `/v1`（正确） | `POST /v1/messages` | 正常返回 |
| Anthropic SDK，地址多带 `/v1` | `POST /v1/v1/messages` | 404，原文 `Invalid URL (POST /v1/v1/messages)` |

第二行和第四行是两种典型的错，但表现完全不同：

- **多写一层**会拼出重复路径 `/v1/v1/messages`，网关直接告诉你 `Invalid URL`，一看就知道错在哪。
- **少写一层**请求落到根路径下的 `/chat/completions`，这里没有接口，网关返回的是控制台首页 HTML，状态码 200，看起来像成功。

所以第一眼先看：**返回的是 JSON 还是 HTML。** 是 HTML 就别查代码了，先把地址补齐。

## 四、SDK 对照表

| SDK / 库 | 地址填到 | 依据 |
|---|---|---|
| OpenAI 官方 SDK（Python / Node） | `https://agent.kl-api.info/v1` | 官方文档写的是地址后直接接 `/chat/completions` |
| Anthropic 官方 SDK | `https://agent.kl-api.info` | 官方默认地址是 `https://api.anthropic.com`，不带 `/v1`，SDK 自己拼 `/v1/messages` |
| `@ai-sdk/anthropic` | `https://agent.kl-api.info/v1` | 这个包把 baseURL 直接拼 `/messages`，只有地址恰好是 `https://api.anthropic.com` 时才自己补 `/v1` |
| `@ai-sdk/openai-compatible` | `https://agent.kl-api.info/v1` | 官方示例的写法就是带 `/v1` 的形式 |

第三行是最容易踩的例外：同样是 Anthropic 协议，官方 SDK 不带 `/v1`，但这个第三方包必须带。**协议一样，拼法可以不一样，所以判据永远是「这个库怎么拼」，不是「这是哪家的协议」。**

## 五、客户端对照表

各客户端的配置项名字不一样，判断方法还是那一个：看它会不会自己补 `/v1`。

| 客户端 | 那一栏填到 | 依据 |
|---|---|---|
| Cursor | `https://agent.kl-api.info/v1` | Override OpenAI Base URL 填的是 API 端点，必须带 `/v1` |
| Claude Code | `https://agent.kl-api.info` | `ANTHROPIC_BASE_URL` 不带 `/v1`，程序自己拼 |
| Open WebUI | `https://agent.kl-api.info/v1` | 官方写明只去掉末尾一个斜杠，再拼 `/models` 和 `/chat/completions` |
| Cherry Studio | 根地址 `https://agent.kl-api.info`，或 `https://agent.kl-api.info/v1#` | 官方写明会自己补 `/v1/chat/completions`；地址以 `#` 结尾时不再拼接 |
| TRAE | 关掉「完整 URL」填根地址；打开就填到 `/v1/chat/completions` | 按界面上的「完整 URL」开关决定 |
| FastGPT | `https://agent.kl-api.info/v1` | 它的 OpenAI 渠道默认地址是 `https://api.openai.com/v1`，请求时在后面拼 `/chat/completions` |
| Roo Code | `https://agent.kl-api.info/v1` | 官方写明这一栏是提供商的 API 端点 |

看起来矛盾的两行（Cherry Studio 填根地址、Open WebUI 填 `/v1`）其实是同一件事：**Cherry Studio 替你补 `/v1`，Open WebUI 只补后半段。** 谁补哪一段，决定你停在哪一层。

## 六、两个最常见的「以为接上了，其实没接上」

### 第一个：Node SDK 的参数名写错，不会报错

Python 的选项名是 `base_url`，Node 的是 `baseURL`（URL 三个字母大写）。在 Node 里写成 `base_url`，SDK **不会报错**，这个选项被忽略，请求照样发到 OpenAI 官方地址。

表现是：能正常返回，但用的是 OpenAI 官方的额度，你还在奇怪为什么 KL API 控制台里没有这条记录。

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.KL_API_KEY,
  baseURL: "https://agent.kl-api.info/v1", // Node 是大写的 baseURL
});

const resp = await client.chat.completions.create({
  model: "gpt-6.2-sol",
  messages: [{ role: "user", content: "你好" }],
});
console.log(resp.choices[0].message.content);
```

### 第二个：环境变量设了，但代码里又写死了官方地址

代码里传的参数会盖过环境变量。很多人 `OPENAI_BASE_URL` 设对了，客户端初始化时又传了一个 `https://api.openai.com/v1`，结果白忙一场。检查一遍初始化那一行，删掉多余的参数。

## 七、记住三句话

1. 地址带不带 `/v1`，看那个库会不会自己拼路径，不看它是哪家协议。
2. 判断地址对不对，看返回的是 JSON 还是 HTML：JSON 的 401 说明地址对，HTML 说明地址少了一段。
3. 多写一层是响亮的 404，少写一层是安静的 200 加 HTML，后者更难查。

三种协议的路径、参数和完整示例，以及每个客户端该填哪一栏，这里有一份整理好的：[OpenAI 兼容接口接入：base_url、key、model 三个参数](https://kl-api.info/guides/openai-compatible-api)。

---

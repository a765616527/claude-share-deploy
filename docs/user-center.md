# 对接用户中心

[返回目录](../README.md#文档目录)

> **看不懂这篇？** 强烈建议使用 AI agent 来配置，[把这段话发给它](../README.md#看不懂让-agent-帮你装)就行。

网关自己不管注册、付费和套餐，这些由你的业务系统（用户中心）负责。你需要提供三个接口：

| 接口 | 在「设置 → 外部服务」里的名称 | 什么时候调用 | 必须 |
| --- | --- | --- | --- |
| [登录](#一登录接口) | OAuth 验证 URL | 用户进入时 | 是 |
| [限速](#二限速接口) | 审计限速 URL | 每次发消息之前 | 否，不填就用[本地限速](admin.md#本地限速) |
| [计次](#三计次接口) | 审计计次 URL | 每次回复完成之后 | 否 |

Web 车和 API 专线车共用这三个地址。填写限速或计次地址前，必须先填登录地址。

整个流程：

1. 用户在你的网站登录，你给他生成一个 token；
2. 用户点击[一键登录链接](#一键登录链接)进入网关；
3. 网关把 token 发给你的**登录接口**，得到用户 ID；
4. 用户每次发消息前，网关询问你的**限速接口**，允许才发送；
5. 回复完成后，网关通知你的**计次接口**，由你扣次数或扣费。

接口要求：

- 网关能访问到，建议使用 HTTPS；
- 返回 JSON；
- **15 秒**内响应，超时按失败处理。限速接口的耗时会直接算进用户的等待时间，应尽量快。

> 接口和网关在同一台服务器时，地址不能写 `127.0.0.1`，那是容器自己。请写域名或服务器的内网 IP。

## 一键登录链接

```
https://你的域名/userlogin?user_token=<token>
```

| 参数 | 说明 |
| --- | --- |
| `user_token` | 用户的 token，也可以写成 `userToken`。含特殊字符时要做 URL 编码 |
| `car` | 可选。填账号的名称或 ID，直接进入这个账号；填 `api`，直接进入 API 专线车。不填则进入选车页 |

- 指定的车不可用时，会进入选车页让用户自己选；
- token 验证失败时，显示「无法进入」，几秒后回到登录页；
- 登录状态保持 24 小时，期间访问会自动续期。

token 出现在网址里，相当于用户的登录凭证。建议使用随机的长字符串，设置有效期。但要注意：网关会**一直用登录时的 token** 调用限速和计次接口，token 过期后用户就不能发消息了，需要重新从你的网站进入。

### 返回首页

用户点聊天页快捷菜单里的「返回首页」，会回到你的网站。带 `car` 参数直接进入聊天页时，一般能自动记住来源网站；从选车页进入时不会自动记住。

也可以在聊天页网址后面加 `shareUrl` 指定，例如 `https://你的域名/new?shareUrl=https://www.example.com`。加在 `/userlogin` 后面不会生效。

## 一、登录接口

网关发送：

```http
POST <OAuth 验证 URL>
Content-Type: application/x-www-form-urlencoded

userToken=<token>
```

验证成功时返回：

```json
{"code": 1, "user_id": "10001", "email": "user@example.com"}
```

| 字段 | 说明 |
| --- | --- |
| `code` | 必须是数字 `1`，其他值都算失败 |
| `user_id` | 必须是**字符串**，不能为空，建议不超过 64 个字符 |
| `email` | 可选 |

失败时返回其他 `code` 即可。用户看到的是统一的提示，不会显示你返回的错误信息。

> **`user_id` 必须长期不变。** 用户的对话和文件都归在它名下，变了以后，用户就看不到以前的对话。请使用数据库里的用户 ID，不要用昵称、邮箱或 token。

## 二、限速接口

网关发送：

```http
POST <审计限速 URL>
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "action": "next",
  "model": "claude-sonnet-5-6",
  "messages": [{"content": {"parts": ["用户这次发的内容"]}}]
}
```

API 专线车会多带三个字段，Web 车没有：

| 字段 | 说明 |
| --- | --- |
| `car_type` | 固定为 `"api"` |
| `conversation_id` | 对话 ID |
| `estimated_input_tokens` | 本次内容的 Token 粗略估算，**不含历史对话**，实际用量通常更大 |

允许发送时返回：

```json
{"status": "approved"}
```

拒绝时返回原因，会直接显示给用户：

```json
{"status": "rejected", "error": "今日次数已用完，升级套餐可继续使用"}
```

**只有 `status` 为 `approved` 才放行。** 你的接口报错、超时或返回其他内容，用户都不能发消息，所以要保证它稳定。

`model` 的取值见管理台「模型列表」。不想区分模型时，在「设置」里打开「发给外部限速和计次接口时，模型名一律写成 claude-default」。

## 三、计次接口

回复完成后，网关在后台通知你。请求方式与限速接口相同，也用 `Authorization: Bearer <token>` 识别用户。

**Web 车**只在回复成功后通知，内容与限速接口一样，没有 Token 用量。

**API 专线车**会带上用量：

```json
{
  "action": "next",
  "model": "claude-sonnet-5-6",
  "upstream_model": "claude-sonnet-5-6",
  "car_type": "api",
  "conversation_id": "0f8c…",
  "status": "ok",
  "agent_steps": 1,
  "tool_calls": 0,
  "search_calls": 0,
  "duration_ms": 1200,
  "ttft_ms": 300,
  "usage": {
    "input_tokens": 100,
    "cache_creation_input_tokens": 400,
    "cache_read_input_tokens": 1500,
    "total_input_tokens": 2000,
    "output_tokens": 250,
    "total_tokens": 2250,
    "cache_hit_rate": 0.75
  },
  "messages": [{"content": {"parts": ["用户这次发的内容"]}}]
}
```

| 字段 | 说明 |
| --- | --- |
| `status` | `ok` 成功，`error` 失败，`canceled` 用户中途停止 |
| `usage.input_tokens` | 没有用到缓存的输入 |
| `usage.cache_creation_input_tokens` | 写入缓存的输入 |
| `usage.cache_read_input_tokens` | 从缓存读取的输入，单价通常低很多 |
| `usage.total_input_tokens` | 以上三项之和 |
| `usage.output_tokens` | 输出，包含思考 |
| `agent_steps` | 这一轮调用了几次模型 |
| `search_calls` | 联网搜索次数，搜索会消耗 Tavily 额度 |
| `duration_ms` / `ttft_ms` | 总耗时 / 首字耗时（毫秒） |

失败或中途停止，但已经消耗了 Token 的，也会通知：

- **按 Token 计费**：全部计入；
- **按次计费**：只计 `status` 为 `ok` 的，Web 车没有 `status` 字段，直接计一次。

处理成功后返回：

```json
{"status": "ok"}
```

**通知失败不会重试**，也不影响用户已经看到的回复。最近一次通知的结果在「设置」里显示，API 专线车每次的结果在「调用日志」里显示。

## 示例代码

下面是一个完整的例子，只需要 Python 3.9 以上，不用安装依赖。数据存在内存里，只用来理解流程和联调，正式使用时换成你自己的数据库。

```python
import json
import threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs

# 演示数据：token -> 用户。正式使用时从数据库查询
USERS = {
    "demo-token-alice": {"id": "10001", "email": "alice@example.com", "remaining": 50},
    "demo-token-bob": {"id": "10002", "email": "bob@example.com", "remaining": 0},
}
LOCK = threading.Lock()


class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        size = int(self.headers.get("Content-Length") or 0)
        body = self.rfile.read(size).decode("utf-8")

        if self.path == "/oauth":
            token = parse_qs(body).get("userToken", [""])[0]
            user = USERS.get(token)
            if not user:
                return self.reply({"code": 0, "msg": "token 无效"})
            return self.reply({"code": 1, "user_id": user["id"], "email": user["email"]})

        if self.path not in ("/limit", "/notify"):
            return self.reply({"error": "not found"}, 404)

        user = USERS.get(self.headers.get("Authorization", "").removeprefix("Bearer "))
        if not user:
            return self.reply({"status": "rejected", "error": "登录已过期，请重新进入"})
        data = json.loads(body)

        if self.path == "/limit":
            if user["remaining"] <= 0:
                return self.reply({"status": "rejected", "error": "次数已用完"})
            return self.reply({"status": "approved"})

        # /notify：按次计费，只计成功的。Web 车没有 status 字段，收到就是成功
        if data.get("status", "ok") == "ok":
            with LOCK:
                user["remaining"] -= 1
        tokens = data.get("usage", {}).get("total_tokens", 0)
        print(f"用户 {user['id']} 模型 {data['model']} Token {tokens} 剩余 {user['remaining']} 次", flush=True)
        self.reply({"status": "ok"})

    def reply(self, data, status=200):
        raw = json.dumps(data, ensure_ascii=False).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(raw)))
        self.end_headers()
        self.wfile.write(raw)


ThreadingHTTPServer(("0.0.0.0", 9000), Handler).serve_forever()
```

保存为 `user_center.py`，运行：

```bash
python3 user_center.py
```

然后在「设置 → 外部服务」填写：

| 名称 | 地址 |
| --- | --- |
| OAuth 验证 URL | `http://服务器内网IP:9000/oauth` |
| 审计限速 URL | `http://服务器内网IP:9000/limit` |
| 审计计次 URL | `http://服务器内网IP:9000/notify` |

用 `https://你的域名/userlogin?user_token=demo-token-alice` 登录，发几条消息，终端里会打印每次的计次结果。

## 上线前检查

先用命令模拟网关，确认三个接口的返回正确。把地址和 token 换成你的：

```bash
curl -d 'userToken=demo-token-alice' http://127.0.0.1:9000/oauth

curl -H 'Authorization: Bearer demo-token-alice' -H 'Content-Type: application/json' \
  -d '{"action":"next","model":"claude-sonnet-5-6","messages":[{"content":{"parts":["你好"]}}]}' \
  http://127.0.0.1:9000/limit

curl -H 'Authorization: Bearer demo-token-alice' -H 'Content-Type: application/json' \
  -d '{"action":"next","model":"claude-sonnet-5-6","car_type":"api","status":"ok","usage":{"total_tokens":2250},"messages":[{"content":{"parts":["你好"]}}]}' \
  http://127.0.0.1:9000/notify
```

管理台里的「测试」按钮只检查网络连通，**不能代替这一步**。

再逐项确认：

- [ ] 用错误的 token 登录会失败；
- [ ] 两个不同的用户登录后，互相看不到对话；
- [ ] 额度用完后不能发消息，并且能看到你写的提示；
- [ ] Web 车和 API 专线车各发一条，计次都正确；
- [ ] 登录接口通过后，**停用或删除管理台里的测试用户**，他们仍然可以登录。

## 用脚本管理账号和代理

管理台的功能都有对应的接口，可以在自己的系统里调用。全部是 POST + JSON：

```bash
# 登录，返回的 data.token 默认 12 小时有效
curl -H 'Content-Type: application/json' -d '{"password":"后台密码"}' \
  https://你的域名/admin/api/login

# 之后的请求带上 token
curl -H 'Authorization: Bearer <data.token>' -H 'Content-Type: application/json' -d '{}' \
  https://你的域名/admin/api/accounts/list
```

| 接口 | 用途 |
| --- | --- |
| `/admin/api/accounts/list`、`create`、`update`、`delete` | 账号 |
| `/admin/api/accounts/refresh-models` | 刷新账号的套餐和模型 |
| `/admin/api/proxies/list`、`create`、`update`、`delete`、`check` | 代理 |
| `/admin/api/local-users/list`、`create`、`update`、`delete` | 测试用户 |

返回格式是 `{"code": …, "data": …, "msg": "…"}`。具体参数可以在浏览器开发者工具的「网络」里，照着管理台的请求来写。

这些接口拥有全部管理权限，账号列表里还包含完整的 sessionKey。只能在你的后端调用，不要放到网页前端。

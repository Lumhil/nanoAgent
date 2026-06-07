- 之前那个实现是简化版的（只读了配置文件中的工具 schema，没有真正的 server 通信）
- 今天我们用 107 行代码（server 62 行 + agent 45 行），基于 MCP 规范推荐的 Streamable HTTP 传输方式，实现一个完整的、能跑的 MCP。Agent 端就是第一篇的 run_agent，没有任何新概念。

## 真正的 MCP：两个进程通过 HTTP 对话
```bash
┌─────────────────┐       HTTP POST / JSON       ┌─────────────────┐
│   Agent          │  ──── JSON-RPC 请求 ────▶   │   MCP Server     │
│  (第一篇的循环)   │  ◀──── JSON-RPC 响应 ────   │  (工具提供方)     │
└─────────────────┘                               └─────────────────┘
    任何机器                                         任何机器
```
MCP Server 是一个独立的 HTTP 服务，暴露一组工具（比如 add、multiply、weather）。它不知道 LLM 的存在，只知道"有人会通过 HTTP 发 JSON-RPC 来问我有哪些工具、来调用我的工具"。

Agent 端就是第一篇的 run_agent，没有任何新概念。唯一的变化是：工具不再硬编码在代码里，而是通过 HTTP 从 MCP Server 动态获取和调用。

它们之间的通信用 JSON-RPC 2.0 协议，传输方式是 HTTP POST——client 发一个 POST 请求，server 返回一个 JSON 响应。就是最普通的 HTTP 接口调用。

## MCP Server：62 行代码
```python
import json
from http.server import HTTPServer, BaseHTTPRequestHandler

# ===== 工具注册 =====
TOOLS = {
    "add": {
        "desc": "Add two numbers",
        "schema": {
            "type": "object",
            "properties": {"a": {"type": "number"}, "b": {"type": "number"}},
            "required": ["a", "b"],
        },
        "fn": lambda a, b: a + b,
    },
    "multiply": {
        "desc": "Multiply two numbers",
        "schema": {
            "type": "object",
            "properties": {"a": {"type": "number"}, "b": {"type": "number"}},
            "required": ["a", "b"],
        },
        "fn": lambda a, b: a * b,
    },
    "weather": {
        "desc": "Get weather for a city",
        "schema": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
        "fn": lambda city: f"{city}: Sunny 25°C",
    },
}

# ===== 处理三种 MCP 请求 =====
def handle(method, params):
    if method == "initialize":
        return {"protocolVersion": "2024-11-05", "capabilities": {"tools": {}}}
    if method == "tools/list":
        return {"tools": [
            {"name": n, "description": t["desc"], "inputSchema": t["schema"]}
            for n, t in TOOLS.items()
        ]}
    if method == "tools/call":
        result = TOOLS[params["name"]]["fn"](**params.get("arguments", {}))
        return {"content": [{"type": "text", "text": str(result)}]}

# ===== HTTP 端点：收 POST 请求，返 JSON 响应 =====
class MCPHandler(BaseHTTPRequestHandler):
    def do_POST(self):
        msg = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        result = handle(msg["method"], msg.get("params", {}))
        body = json.dumps({"jsonrpc": "2.0", "id": msg["id"], "result": result}).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(body)
    def log_message(self, *a):pass

if __name__ == "__main__":
    print("MCP Server running on http://127.0.0.1:8766/mcp")
    HTTPServer(("127.0.0.1", 8766), MCPHandler).serve_forever()
```

- (a)[https://mp.weixin.qq.com/s?__biz=MzIzNzU5NTYzMA==&mid=2247550293&idx=2&sn=2d5cd892c1829612399ec835783df022&chksm=e8c47bd4dfb3f2c2bd907bf0acb10fd943954bd48aaae2333569e4560bac31e2c6938b15e341&scene=178&cur_album_id=4426877872644997123&search_click_id=#rd]
# MCP 协议详解

## 简介

MCP (Model Context Protocol) 是 Anthropic 提出的标准化协议，用于连接 AI 模型与外部数据源和工具。

## 核心架构

```
┌─────────────┐     MCP      ┌─────────────┐
│   Client    │◄────────────►│   Server    │
│  (LLM App)  │              │ (Data/Tools)│
└─────────────┘              └─────────────┘
```

## 协议结构

### 1. Handshake

建立连接时的初始化过程：

```json
{
  "jsonrpc": "2.0",
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {}
  }
}
```

### 2. Resources

提供外部数据访问：

```json
{
  "method": "resources/list",
  "params": {}
}
```

### 3. Tools

调用外部工具：

```json
{
  "method": "tools/call",
  "params": {
    "name": "search_database",
    "arguments": {"query": "users"}
  }
}
```

## MCP Server 实现

```python
from mcp.server import MCPServer

server = MCPServer(name="my-server")

@server.list_tools()
def list_tools():
    return [
        {
            "name": "get_weather",
            "description": "获取天气信息",
            "inputSchema": {
                "type": "object",
                "properties": {
                    "city": {"type": "string"}
                }
            }
        }
    ]

@server.call_tool()
def get_weather(city: str):
    return f"{city} 天气晴朗，25°C"
```

## 应用场景

- **数据库查询**：自然语言查询 SQL
- **文件操作**：读写本地文件
- **API 调用**：集成第三方服务
- **代码执行**：沙盒环境运行代码

## 优势

> MCP 提供了标准化的接口定义，使得不同来源的工具和数据可以被同一个 LLM 应用复用。

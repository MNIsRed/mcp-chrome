# mcp-chrome-bridge SSE Connection Fix

## 问题描述

使用 `mcp-chrome-bridge` 的 HTTP Streamable Transport（端口 12306）时，第一次调用成功，但后续调用全部失败，报错：

```json
{
  "statusCode": 500,
  "error": "Internal Server Error",
  "message": "Already connected to a transport. Call close() before connecting to a new transport, or use a separate Protocol instance per connection."
}
```

**触发条件：**
- 使用 `mcporter`、`curl` 或任何 MCP 客户端连接 mcp-chrome-bridge
- 第一次调用（initialize + tools/call）成功
- 第二次调用立即失败
- 只能通过 `taskkill /F /IM node.exe` 重启 bridge 才能恢复

## 根本原因

### 架构分析

```
┌─────────────┐    HTTP/SSE     ┌──────────────────────────┐    Native Messaging    ┌─────────┐
│  mcporter   │ ───────────────►│  mcp-chrome-bridge       │ ◄───────────────────── │ Chrome  │
│  (MCP客户端) │                 │  Fastify HTTP Server     │                        │ Extension│
│             │                 │  :12306                  │                        │         │
│             │                 │  ┌────────────────────┐  │                        │         │
│             │                 │  │ StreamableHTTP     │  │                        │         │
│             │                 │  │ ServerTransport    │  │                        │         │
│             │                 │  └────────┬───────────┘  │                        │         │
│             │                 │           │              │                        │         │
│             │                 │  ┌────────▼───────────┐  │                        │         │
│             │                 │  │ MCP Server         │  │                        │         │
│             │                 │  │ (只能连接1个transport)│  │                        │         │
│             │                 │  └────────────────────┘  │                        │         │
│             │                 └──────────────────────────┘                        └─────────┘
```

### 关键代码流程（src/server/index.ts）

```typescript
// POST /mcp handler
this.fastify.post('/mcp', async (request, reply) => {
  const sessionId = request.headers['mcp-session-id'];
  let transport = this.transportsMap.get(sessionId);

  if (transport) {
    // 已有 session，直接用
  } else if (!sessionId && isInitializeRequest(request.body)) {
    // 创建新 transport
    transport = new StreamableHTTPServerTransport({...});
    
    // ⚠️ 这里是问题所在！
    await getMcpServer().connect(transport);  // MCP SDK 只允许一个 transport
  }
});
```

### 问题链条

1. mcporter 第一次调用 → POST /mcp → 创建 `transport_A` → `MCP Server.connect(transport_A)` ✅
2. mcporter 完成调用，进程退出
3. `transport_A` 的 SSE 连接没有被正确关闭（TCP 半开状态）
4. `transport_A.onclose` 回调没有触发
5. `transport_A` 留在 `transportsMap` 中，MCP Server 仍然认为 `transport_A` 是活跃的
6. mcporter 第二次调用 → POST /mcp → 创建 `transport_B` → `MCP Server.connect(transport_B)` ❌
7. MCP SDK 抛出 "Already connected to a transport"

### 为什么 PR #312 不能解决这个问题

PR #312 修复的是 **STDIO 传输层**（`mcp-server-stdio.ts`），处理的是：
- Chrome 扩展重载后 STDIO 客户端重连
- ping 失败后自动重建 MCP 客户端
- handleToolCall 的自动重试

但问题是 **HTTP/SSE 传输层**（`server/index.ts`），两者是不同的代码路径。

## 修复方案

在创建新的 `StreamableHTTPServerTransport` 之前，遍历 `transportsMap` 并显式关闭所有旧的 transport：

```typescript
// 修复前
} else if (!sessionId && isInitializeRequest(request.body)) {
  const newSessionId = randomUUID();
  transport = new StreamableHTTPServerTransport({...});
  await getMcpServer().connect(transport);  // 如果有旧 transport 就会失败
}

// 修复后
} else if (!sessionId && isInitializeRequest(request.body)) {
  // 关闭所有旧 transport，确保 MCP Server 状态干净
  for (const [sid, oldTransport] of this.transportsMap) {
    try {
      oldTransport.close();
    } catch (e) {
      // 忽略已损坏 transport 的关闭错误
    }
    this.transportsMap.delete(sid);
  }

  const newSessionId = randomUUID();
  transport = new StreamableHTTPServerTransport({...});
  await getMcpServer().connect(transport);  // 现在可以安全连接
}
```

## 测试验证

### 修复前
```
Call 1 OK: 47 tabs
Call 2 FAIL: SSE error: Non-200 status code (400)
Call 3 FAIL: SSE error: Non-200 status code (400)
```

### 修复后
```
Call 1 OK: 47 tabs
Call 2 OK: 47 tabs
Call 3 OK: 47 tabs
Call 4 OK: 47 tabs
Call 5 OK: 47 tabs
```

### 复杂操作测试
```
Navigate + Get Content: ✅ 成功
Navigate + JavaScript:  ✅ 成功
Close tabs + Navigate:  ✅ 成功
19x Navigate in loop:   ✅ 成功
```

## 安装步骤（Windows）

```powershell
# 1. 克隆仓库
git clone https://github.com/hangwin/mcp-chrome.git D:\workspace\mcp-chrome
cd D:\workspace\mcp-chrome

# 2. 获取修复
git fetch origin pull/312/head:pr-312-fix
git checkout master
git merge pr-312-fix --no-edit  # PR #312 (STDIO 修复)
# 手动应用 HTTP 修复 (见下方 diff)

# 3. 安装依赖 & 构建
pnpm install --ignore-scripts
pnpm --filter chrome-mcp-shared build
pnpm --filter mcp-chrome-bridge build

# 4. 替换全局安装的 bridge
Get-Process node -ErrorAction SilentlyContinue | Stop-Process -Force
Start-Sleep 5
Remove-Item "D:\software\nvm\v20.18.0\node_modules\mcp-chrome-bridge\dist" -Recurse -Force
Copy-Item "D:\workspace\mcp-chrome\app\native-server\dist" "D:\software\nvm\v20.18.0\node_modules\mcp-chrome-bridge\dist" -Recurse -Force

# 5. 重启 Chrome 扩展（Disconnect → Connect）
```

## 文件变更

```
 app/native-server/src/server/index.ts | 11 +++++++++++
 1 file changed, 11 insertions(+)
```

## 相关 Issue/PR

- PR #312: fix: handle stale MCP client reconnection to prevent persistent EOF errors
- 本修复与 PR #312 互补，分别修复 STDIO 和 HTTP 两个传输层

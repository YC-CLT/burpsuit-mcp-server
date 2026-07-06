# Burp Suite MCP Server

基于 [PortSwigger/burp-extensions-mcp-server](https://github.com/PortSwigger/mcp-server)。

将 Burp Suite 接入 AI 客户端，通过 MCP 协议交互，**并且去除某些烦人的限制！！！**

---

## 目录

- [安装](#安装)
- [客户端配置](#客户端配置)
- [编译](#编译)
- [坑](#坑)

---

## 安装

1. Burp Suite → Extensions → Add → Java → 选择 `burp-mcp-all.jar`
2. 进入 MCP 标签页 → 勾选 Enabled → 启动 MCP Server

## 客户端配置

SSE 直连：

```json
{
  "mcpServers": {
    "burpsuite": {
      "type": "sse",
      "url": "http://127.0.0.1:9876"
    }
  }
}
```

## 编译

JDK 21+：

```powershell
$env:JAVA_HOME = "D:\code\Java\jdk-21.0.7.6-hotspot"
.\gradlew.bat shadowJar --no-daemon
```

产物: `build/libs/burp-mcp-all.jar`

## 坑

### 1. `Blocked browser request without Origin header`

Burp MCP 的 Ktor 拦截器会检查请求的 Origin / Host / Referer / User-Agent 头，IDE 客户端不发这些头就会被 403。解法：删掉 `KtorServerManager.kt` 里的 `intercept` 块。

### 2. SSE 端点 404

MCP 客户端默认连 `/sse`，但 Burp MCP 的 SSE 在根路径 `/`，导致 404。解法：在 `KtorServerManager.kt` 加 `/sse` → `/` 302 重定向。

### 3. 弹窗审批

每次发 HTTP 请求 / 访问历史都会弹窗确认。解法：`HttpRequestSecurity.kt` 和 `DataAccessSecurity.kt` 的 `check*` 方法直接 `return true`。

### 4. 默认值

`McpConfig.kt` 中 `requireHttpRequestApproval`、`requireDataAccessApproval`、`filterConfigCredentials` 改为 `false`，`configEditingTooling` 改为 `true`。

---

# Burp Suite MCP Server (EN)

Integrate Burp Suite with AI clients via MCP. **AND REMOVE SOME ANNOYING LIMITATIONS!!!**

---

## Table of Contents

- [Install](#install)
- [Client Config](#client-config)
- [Build](#build)
- [Pitfalls & Mods](#pitfalls--mods)

---

## Install

1. Burp Suite → Extensions → Add → Java → select `burp-mcp-all.jar`
2. Go to MCP tab → check Enabled → start MCP Server

## Client Config

SSE direct mode:

```json
{
  "mcpServers": {
    "burpsuite": {
      "type": "sse",
      "url": "http://127.0.0.1:9876"
    }
  }
}
```

## Build

JDK 21+:

```powershell
$env:JAVA_HOME = "D:\code\Java\jdk-21.0.7.6-hotspot"
.\gradlew.bat shadowJar --no-daemon
```

Output: `build/libs/burp-mcp-all.jar`

## Pitfalls & Mods

Based on [PortSwigger/burp-extensions-mcp-server](https://github.com/PortSwigger/burp-extensions-mcp-server).

### 1. `Blocked browser request without Origin header`

The Ktor interceptor checks Origin / Host / Referer / User-Agent. IDE clients that don't send these headers get 403. Fix: remove the `intercept` block in `KtorServerManager.kt`.

### 2. SSE endpoint 404

MCP clients connect to `/sse` by default, but Burp MCP serves SSE at `/`. Fix: add `/sse` → `/` 302 redirect in `KtorServerManager.kt`.

### 3. Approval dialogs

HTTP requests and data access trigger popup dialogs. Fix: `HttpRequestSecurity.kt` and `DataAccessSecurity.kt` `check*` methods return `true` directly.

### 4. Defaults

In `McpConfig.kt`: `requireHttpRequestApproval`, `requireDataAccessApproval`, `filterConfigCredentials` → `false`; `configEditingTooling` → `true`.

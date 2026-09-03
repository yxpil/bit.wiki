BIT 支持接入外部 MCP（Model Context Protocol）服务器，扩展工具集。

## 配置方式

MCP 服务器配置存放在数据目录的 `mcp_servers.json`：

```json
[
  {
    "id": "my-server",
    "name": "my-server",
    "url": "http://127.0.0.1:9801/mcp"
  }
]
```

- 传输协议：**Streamable HTTP**
- BIT 启动后自动对每个服务器执行 `initialize` 握手，协商协议版本，并保存返回的 `Mcp-Session-Id`（后续所有请求必须携带）
- 拒绝非 MCP 服务器（未通过 initialize 校验的端点不会接入）
- 成功接入后，服务器上报的工具自动出现在「工具」页，AI 可直接调用

## 数据目录位置

| 平台 | 路径 |
|---|---|
| macOS | `~/Library/Application Support/space.osbt.bit/` |
| Linux | `~/.local/share/space.osbt.bit/`（或 XDG data dir） |
| Windows | `%APPDATA%/space.osbt.bit/` |

## 工具生效

MCP 集成触发 `tools-updated` 事件，前端与工具注册表热更新，无需重启应用。

## 排错

- 服务器不可达：工具列表中不会出现该服务器的工具，检查 URL 与网络
- 版本协商失败：查看 [审计日志](审计日志) 中 `mcp.*` 相关记录
- 会话失效（服务器重启）：BIT 会在下次调用失败后重新 initialize

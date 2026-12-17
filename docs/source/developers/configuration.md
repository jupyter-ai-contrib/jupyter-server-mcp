# Configuration

The MCP server listens on its own port, outside the token and XSRF checks of
Jupyter Server. The `MCPServer` options on this page control which requests it
accepts. The second half of the page describes what the extension does when a
tool or the port is not available at startup.

## Host and Origin checks

By default, the MCP server checks the `Host` and `Origin` headers of each
request before a tool runs. These checks protect it against DNS rebinding and
cross-origin requests from a web page.

| Option | Default | Description |
|---|---|---|
| `c.MCPServer.host` | `"localhost"` | The address that the MCP server listens on. |
| `c.MCPServer.host_origin_protection` | `True` | `True` checks every request. `"auto"` checks only when the server listens on a loopback address. `False` turns off the checks. |
| `c.MCPServer.allowed_hosts` | `[]` | More `Host` values to accept. |
| `c.MCPServer.allowed_origins` | `[]` | More `Origin` values to accept. |

The server always accepts the loopback hosts (`127.0.0.1`, `localhost` and
`::1`) and the address in `host`. It rejects a foreign `Origin` with
`403 Forbidden` and a foreign `Host` with `421 Misdirected Request`.

### Use the server behind a proxy

If clients reach the MCP server through a reverse proxy or another host name,
add that name to the allowed values:

```python
# jupyter_server_config.py
c.MCPServer.allowed_hosts = ["proxy.example"]
c.MCPServer.allowed_origins = ["https://proxy.example"]
```

The table shows the response to an MCP `initialize` request with each
configuration.

| Configuration | Local request | Foreign `Host` | Foreign `Origin` | `Host: proxy.example` | `Origin: https://proxy.example` |
|---|---|---|---|---|---|
| Default | 200 | 421 | 403 | 421 | 403 |
| Proxy example above | 200 | 421 | 403 | 200 | 200 |
| `host_origin_protection = "auto"` on `localhost` | 200 | 421 | 403 | 421 | 403 |
| `host_origin_protection = False` | 200 | 200 | 200 | 200 | 200 |

Do not set `host_origin_protection = False` unless something else, such as a
proxy, checks these headers. Without the checks, a web page that you open in
your browser can send requests to the MCP server.

## Startup

When Jupyter Server starts, the extension adds the middleware and tools in this
order:

1. Middleware from entry points.
2. Middleware from `c.MCPExtensionApp.mcp_middleware`.
3. Tools from entry points.
4. Tools from `c.MCPExtensionApp.mcp_tools`.

### A tool does not load

If the extension cannot import a tool, it logs an error and continues with the
other tools. For example, with this configuration:

```python
c.MCPExtensionApp.mcp_tools = ["mytools:hello", "mytools:missing"]
```

the MCP server starts with only `hello`, and the log shows:

```text
Failed to register tool 'mytools:missing' from configuration: Function 'missing' not found in module 'mytools': module 'mytools' has no attribute 'missing'
```

Middleware that does not load is also logged and skipped.

### The port is in use

If another process uses the MCP port, the MCP server does not start. Jupyter
Server continues to run without it, and the log shows:

```text
Failed to start MCP server: Cannot start MCP server on localhost:3001: Address already in use.
```

To run more than one Jupyter Server, give each one a different
`c.MCPExtensionApp.mcp_port`. You can also set it to `0`. Then the operating
system picks a free port, and the extension writes a `jpserver-mcp-<pid>.json`
file in the Jupyter runtime directory. The stdio proxy reads this file to find
the server, so MCP clients can use the proxy instead of a fixed URL.

The MCP server must start within 10 seconds. If it does not, the extension logs
the error and Jupyter Server continues to run without it.

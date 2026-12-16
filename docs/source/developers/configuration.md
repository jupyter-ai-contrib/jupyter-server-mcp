# Configuration

The MCP server listens on its own port, outside the token and XSRF checks of
Jupyter Server. The `MCPServer` options on this page control which requests it
accepts.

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

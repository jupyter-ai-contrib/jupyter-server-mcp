# Configuration

The [README](https://github.com/jupyter-ai-contrib/jupyter-server-mcp#configuration-examples)
covers the main settings, such as the port and the tools to load. This page
covers the ones that control which requests the MCP server accepts, and what to
check when a tool or the server itself is missing.

## Choose which requests to accept

The MCP server runs on its own port, outside the token authentication of the
Jupyter server, so any program that can reach the port can use every tool. To
keep websites from reaching it through your browser, it checks where each
request comes from and only accepts local ones by default.

You can change this with the `c.MCPServer` options in your Jupyter
configuration:

| Option | Default | What it does |
| --- | --- | --- |
| `host` | `"localhost"` | The address the server listens on. |
| `allowed_hosts` | `[]` | Other host names to accept. |
| `allowed_origins` | `[]` | Other websites to accept requests from. |
| `host_origin_protection` | `True` | Turns the checks on or off. With `"auto"`, they only run when the server listens on a local address. |

### Behind a proxy

If you reach the MCP server through a reverse proxy or another host name, add
that name to both lists:

```python
# jupyter_server_config.py
c.MCPServer.allowed_hosts = ["proxy.example"]
c.MCPServer.allowed_origins = ["https://proxy.example"]
```

Until you do, the server answers with a 421 error for an unknown host, and a
403 error for an unknown website.

:::{warning}
Do not turn the checks off to get past these errors. Any website open in your
browser could then send requests to the MCP server.

The MCP server does not authenticate requests, so anyone who can reach the
proxy can use every tool, including the ones that run code. Make sure that the
proxy authenticates requests before it forwards them.
:::

## Troubleshooting

The Jupyter server keeps running when a tool or the MCP server fails to start,
so the log is the place to look.

### A tool is missing

If a tool cannot be imported, the MCP server skips it and loads the others.
The log shows which one failed and why:

```text
Failed to register tool 'mytools:missing' from configuration: Function 'missing' not found in module 'mytools'
```

### The MCP server did not start

If another process is already using the port, the Jupyter server starts
without the MCP server:

```text
Failed to start MCP server: Cannot start MCP server on localhost:3001: Address already in use.
```

Set another port with `c.MCPExtensionApp.mcp_port`, or set it to `0` to get a
free one each time. With `0`, connect your agent
[through `jupyter-server-mcp-proxy`](https://jupyter-ai.readthedocs.io/en/latest/users/terminal-agents/connect.html#several-jupyter-servers),
which finds the port for you.

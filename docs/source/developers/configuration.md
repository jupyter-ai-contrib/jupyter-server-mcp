# Configuration

The [README](https://github.com/jupyter-ai-contrib/jupyter-server-mcp#readme)
covers the main settings, such as the port and the tools to load. This page
covers the ones that control which requests the MCP server accepts.

## Choose which requests to accept

The MCP server runs on its own port, outside the token authentication of the
Jupyter server. To keep websites from reaching it through your browser, it
checks where each request comes from and only accepts local ones by default.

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
:::

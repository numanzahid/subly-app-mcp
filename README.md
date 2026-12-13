# Subly MCP

Connect [Subly](https://subly.app/) to ChatGPT, Claude, and other AI clients through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/). Run it on your own server with an API key for one Subly workspace.

When renewals and subscription costs are scattered across a busy month, you can ask an assistant to review your Subly expenses or update a record while you are working in chat. The connector also covers projects, revenue, and transactions.

## Start the server

You need Docker Compose, OpenSSL, and a workspace API key from the [Subly dashboard](https://web.subly.app/). See [Subly API authentication](https://docs.subly.app/).

1. Clone this repository and enter the directory. Run `umask 077` and `cp .env.example .env`.
2. Set `SUBLY_API_KEY` in `.env`. Run `openssl rand -hex 32` and set `MCP_PATH` to `/YOUR_GENERATED_SECRET/mcp`, using the generated value in place of `YOUR_GENERATED_SECRET`.
3. Run `docker compose up -d --build --wait`. The default host port is 3000 on loopback. Check `curl -fsS http://127.0.0.1:3000/health` for `{"status":"ok"}`.

To run directly with Node.js 22 or newer, use the same `.env` file, then run `npm ci`, `npm run build`, and `node --env-file=.env dist/index.js`.

## Deploy over HTTPS

Use a reverse proxy that preserves the capability path. For a Caddy process on the same host, use this configuration with your hostname.

```caddyfile
subly-mcp.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

With a containerized proxy, connect both services to a shared Docker network and target `subly-mcp:3000`. Keep the application port private. If you enable access logs or tracing on the proxy, redact the capability URL and referrer before recording them.

## Connect an AI client

Use the full URL, such as `https://subly-mcp.example.com/YOUR_GENERATED_SECRET/mcp`. The random path is a credential. Anyone who obtains the URL can use the workspace tools, including delete operations. Keep it in connector settings and private storage. Generate a new `MCP_PATH`, recreate the container, and reconnect clients if you need to rotate the URL.

- **ChatGPT**. Add a custom MCP server and select **No authentication**. [ChatGPT setup](https://developers.openai.com/api/docs/guides/custom-mcp-server)
- **Claude**. Add a custom remote connector and select **No sign-in**. [Claude setup](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- **Other MCP clients**. Configure a remote Streamable HTTP connection with the same URL.

Try asking, "List my Subly projects" or "Show my active subscriptions." The Subly API key stays on the server. The connector authenticates using the URL you give it.

## Tools

The server exposes list, get, create, update, and delete tools for projects, expenses, revenue, and transactions. Delete tools are marked destructive so clients can surface the consequences before running them. Treat the URL as granting access to the complete tool set for that workspace.

## Configuration

| Variable | Purpose |
|----------|---------|
| `SUBLY_API_KEY` | Required. Workspace API key. |
| `MCP_PATH` | Required. The capability path generated during setup. |
| `PORT` | Host port or direct Node.js listen port. Defaults to `3000`. |
| `HOST` | Direct Node.js listen address. Defaults to `127.0.0.1`. |
| `APP_LOG_ENABLED` | Set to `true` to record HTTP requests and tool calls. Defaults to `false`. |
| `APP_LOG_DIR` | App log directory, mounted from the host when using Compose. Defaults to `./logs`. |

## Application audit log

Set `APP_LOG_ENABLED=true` to write `app.jsonl`. A request ID links each HTTP entry to its tool calls. Entries include the route, status, duration, and available client and IP hints. A shared capability URL provides workspace access. Credentials, the URL secret, query strings, tool arguments, and results stay out of the app log. The previous `TOOL_LOG_ENABLED` and `TOOL_LOG_DIR` settings still work.

For Compose, create the host log directory with mode `0700` and make it writable by container UID 1000. To rotate the logs on Linux, replace the example path with the absolute host path and add this rule to `/etc/logrotate.d/`.

```text
/path/to/logs/app.jsonl {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    create 0600
}
```

## License

[MIT](LICENSE). Subly MCP is an independent integration.

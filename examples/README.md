# Примеры подключения к Нюракс MCP

Сервер: `https://nurax.ai/nurax-mcp/mcp`, транспорт Streamable HTTP, авторизация — OAuth 2.1 (PKCE S256).

| Файл | Для чего |
|---|---|
| `cursor-mcp.json` | конфиг Cursor: положить как `.cursor/mcp.json` или `~/.cursor/mcp.json` |
| `vscode-mcp.json` | конфиг VS Code: положить как `.vscode/mcp.json` |
| `claude-code.md` | команда добавления сервера в Claude Code |
| `claude-desktop.md` | подключение через Settings → Connectors в Claude Desktop |

## Claude Code

```bash
claude mcp add --transport http nurax https://nurax.ai/nurax-mcp/mcp
```

Затем в сессии выполните `/mcp` и пройдите вход по ссылке.

## Проверка

```bash
curl -s https://nurax.ai/nurax-mcp/health
```

Ожидаемый ответ: `"status":"ok"`, `"toolsCount":23`, `"version":"1.1.0"`.

Без токена `POST https://nurax.ai/nurax-mcp/mcp` возвращает `401` и заголовок `WWW-Authenticate` с адресом метаданных OAuth.

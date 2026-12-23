# Claude Code

Добавьте MCP-сервер одной командой:

```bash
claude mcp add --transport http nurax https://nurax.ai/nurax-mcp/mcp
```

Проверить список серверов:

```bash
claude mcp list
```

В сессии выполните `/mcp`, выберите `nurax` и пройдите вход по ссылке ОС. После входа запрос `tools/list` вернёт 23 инструмента.

Удалить сервер:

```bash
claude mcp remove nurax
```

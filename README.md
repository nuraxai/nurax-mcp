# Нюракс MCP

Удалённый MCP-сервер (Model Context Protocol) с 23 инструментами: облачный компьютер, задачи, файлы, презентации, документы, сайты и браузер — для Claude, Cursor, VS Code и других MCP-клиентов. Подключение по OAuth 2.1 за пару минут, без установки и своей инфраструктуры.

- **MCP-сервер:** `https://nurax.ai/nurax-mcp/mcp` (транспорт Streamable HTTP)
- **Лендинг:** https://nurax.ai/nurax-mcp-app/
- **Проверка доступности:** https://nurax.ai/nurax-mcp/health
- **Официальный реестр MCP:** `ai.nurax/nurax-mcp` (версия 1.1.0, статус active)
- **Yandex Cloud Marketplace:** карточка продукта `nurax/nurax-mcp` на модерации

[English](#english)

---

## Что умеет

| Группа | Инструменты | Что даёт агенту |
|---|---|---|
| Облачный компьютер | `create_cloud_computer`, `list_cloud_computers`, `get_cloud_computer_status` | создать изолированную рабочую среду, проверить статус и тариф |
| Задачи и файлы | `run_task`, `get_task_result`, `read_file`, `write_file`, `run_agent_task`, `get_agent_task_result` | выполнить shell-команду, прочитать и записать файл, запустить встроенного ИИ-агента и забрать результат |
| Документы | `find_presentation_template`, `create_presentation`, `create_document`, `create_website` | подобрать шаблон из 149 в 14 категориях, собрать презентацию, документ или отчёт (веб-страница и .docx), адаптивный одностраничный сайт |
| Браузер | `browser_open`, `browser_snapshot`, `browser_click`, `browser_fill`, `browser_press_key`, `browser_evaluate`, `browser_screenshot`, `browser_pages`, `browser_content`, `browser_wait` | открыть страницу, найти элементы, нажать, заполнить поле, выполнить JavaScript, снять скриншот, прочитать текст, подождать элемент |

Полное описание каждого инструмента и параметров — в [docs/tools.md](docs/tools.md), машинно-читаемая схема — в [docs/tools.json](docs/tools.json).

## Быстрый старт

Сервер работает по транспорту Streamable HTTP и протоколу JSON-RPC 2.0. Авторизация — OAuth 2.1 с PKCE (S256): пользователь входит в свою учётную запись Нюракса и разрешает доступ, пароль клиенту не передаётся.

### Claude Code

```bash
claude mcp add --transport http nurax https://nurax.ai/nurax-mcp/mcp
```

Затем в сессии выполните `/mcp` и пройдите вход по ссылке.

### Cursor

Файл `.cursor/mcp.json` (или глобальный `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "nurax": {
      "url": "https://nurax.ai/nurax-mcp/mcp"
    }
  }
}
```

### VS Code

Файл `.vscode/mcp.json`:

```json
{
  "servers": {
    "nurax": {
      "type": "http",
      "url": "https://nurax.ai/nurax-mcp/mcp"
    }
  }
}
```

### Claude Desktop

Settings → Connectors → Add custom connector: название «Нюракс», URL `https://nurax.ai/nurax-mcp/mcp`.

### Cline

MCP Servers → Remote Servers → Add Server: название `nurax`, URL `https://nurax.ai/nurax-mcp/mcp`. При первом обращении Cline откроет браузер для OAuth-входа.

### Другие MCP-клиенты

Укажите транспорт Streamable HTTP и URL `https://nurax.ai/nurax-mcp/mcp`. Клиент сам найдёт параметры авторизации по заголовку `WWW-Authenticate` и метаданным:

- `https://nurax.ai/nurax-mcp/.well-known/oauth-protected-resource`
- `https://nurax.ai/nurax-mcp/.well-known/oauth-authorization-server`

Готовые примеры — в каталоге [examples](examples/).

### Ручная проверка

```bash
# без токена сервер отвечает 401 и подсказывает, где авторизоваться
curl -i -X POST https://nurax.ai/nurax-mcp/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# состояние сервера
curl -s https://nurax.ai/nurax-mcp/health
```

После OAuth-входа запрос `tools/list` возвращает 23 инструмента.

## Сценарии

- **Презентация по теме.** «Собери презентацию о рынке ИИ-агентов на 12 слайдов» → `find_presentation_template`, `create_presentation`. Агент подбирает шаблон и возвращает ссылку на просмотр.
- **Документ или отчёт.** «Сделай отчёт по итогам квартала в Word» → `create_document`. Результат: веб-страница и файл `.docx`.
- **Лендинг.** «Сверстай лендинг для нового курса» → `create_website`.
- **Сбор данных.** «Открой сайт конкурента, собери цены и сделай скриншот» → `browser_open`, `browser_content`, `browser_screenshot`.
- **Скрипт на компьютере.** «Запусти скрипт и покажи логи» → `create_cloud_computer`, `run_task`, `get_task_result`.
- **Задача встроенному агенту.** «Проверь каталог и собери таблицу» → `run_agent_task`, `get_agent_task_result`.

## Авторизация

- **OAuth 2.1** с PKCE (S256), `response_type=code`, `grant_types` — `authorization_code` и `refresh_token`.
- **Scopes:** `machines:read`, `machines:write`, `files:read`, `files:write`, `processes:execute`.
- **Метаданные:** `https://nurax.ai/nurax-mcp/.well-known/oauth-authorization-server` и `https://nurax.ai/nurax-mcp/.well-known/oauth-protected-resource`.
- Токены доступа хранятся на сервере в виде SHA-256-хэшей; токен доступа действует 1 час, refresh-токен — 30 дней.
- Инструменты работают только с данными учётной записи Нюракса, от имени которой выполнен вход.

## Ограничения

- Нужна учётная запись Нюракса (она создаётся при первом входе).
- Облачный компьютер создаётся по тарифу активной подписки Нюракса; без подписки доступен один пробный компьютер на 3 дня.
- Презентации, документы и сайты генерируются на русском языке.
- Ссылки на созданные артефакты действуют 30 дней.
- Сервис не предназначен для ввода паролей, кодов подтверждения и платёжных данных через инструменты.
- Изменяющие операции (создание компьютера, запись файла, запуск задачи, создание документа или сайта) выполняются по явной просьбе пользователя.

## Безопасность

- Доступ только к аккаунту авторизованного пользователя; чужие компьютеры, файлы и задачи недоступны.
- OAuth 2.1 с PKCE: пароль Нюракса не передаётся MCP-клиенту.
- Ошибки не раскрывают внутренние данные; размер JSON-тела запроса ограничен.
- Условия использования: https://nurax.ai/legal/eula · Политика конфиденциальности: https://nurax.ai/legal/privacy/

## Поддержка

- Почта: support@nurax.ai, nikita@nurax.ai
- Telegram: https://t.me/nuraxai
- Часы работы: Пн–Пт, 10:00–19:00 МСК; ответ в течение одного рабочего дня.
- В обращении укажите MCP-клиент, время запроса и идентификатор аккаунта Нюракса (не присылайте API-ключи и токены).

## О репозитории

Здесь публикуются документация и примеры подключения к Нюракс MCP. Исходный код сервера не публикуется: сервис предоставляется по подписке как облачный. Тексты инструментов в `docs/tools.json` получены из ответа `tools/list`.

Файл `server.json` — метаданные для Official MCP Registry (имя `ai.nurax/nurax-mcp`, подтверждение домена `nurax.ai` через `/.well-known/mcp-registry-auth`).

---

## English

**Nurax MCP** is a remote Model Context Protocol server with 23 tools for AI agents: a cloud computer, shell tasks, files, presentations, documents, websites and browser automation.

- **Server URL:** `https://nurax.ai/nurax-mcp/mcp` (Streamable HTTP transport)
- **Landing page:** https://nurax.ai/nurax-mcp-app/
- **Health check:** https://nurax.ai/nurax-mcp/health
- **Official MCP Registry:** `ai.nurax/nurax-mcp` (version 1.1.0, active)
- **Yandex Cloud Marketplace:** product `nurax/nurax-mcp`, under review

### Connect

Claude Code:

```bash
claude mcp add --transport http nurax https://nurax.ai/nurax-mcp/mcp
```

Cursor (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "nurax": {
      "url": "https://nurax.ai/nurax-mcp/mcp"
    }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "nurax": {
      "type": "http",
      "url": "https://nurax.ai/nurax-mcp/mcp"
    }
  }
}
```

Claude Desktop: Settings → Connectors → Add custom connector, URL `https://nurax.ai/nurax-mcp/mcp`.

Authorization is OAuth 2.1 with PKCE (S256). The client discovers endpoints via `WWW-Authenticate` and `https://nurax.ai/nurax-mcp/.well-known/oauth-protected-resource`. Scopes: `machines:read`, `machines:write`, `files:read`, `files:write`, `processes:execute`.

### Tools

- **Cloud computer:** `create_cloud_computer`, `list_cloud_computers`, `get_cloud_computer_status`
- **Tasks and files:** `run_task`, `get_task_result`, `read_file`, `write_file`, `run_agent_task`, `get_agent_task_result`
- **Documents:** `find_presentation_template`, `create_presentation`, `create_document`, `create_website`
- **Browser:** `browser_open`, `browser_snapshot`, `browser_click`, `browser_fill`, `browser_press_key`, `browser_evaluate`, `browser_screenshot`, `browser_pages`, `browser_content`, `browser_wait`

Full argument schemas: [docs/tools.md](docs/tools.md) and [docs/tools.json](docs/tools.json).

### Limitations

- A Nurax account is required.
- A cloud computer is created according to the active Nurax subscription; without a subscription, one trial computer is available for 3 days.
- Presentation, document and website generation produces Russian-language content.
- Links to created artifacts are valid for 30 days.
- Not intended for entering passwords, verification codes or payment data through tools.

### Support

support@nurax.ai · nikita@nurax.ai · Telegram https://t.me/nuraxai · Mon–Fri, 10:00–19:00 Moscow time.

Terms: https://nurax.ai/legal/eula · Privacy: https://nurax.ai/legal/privacy/

This repository contains documentation and connection examples only; the server source code is not published.

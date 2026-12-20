# Отчет по ДЗ 5

Я нарешала на 10.

## 4. Готовый инструмент на localhost

Я скачала готовый сервер и установила необходимые библиотеки. Дальше запустила сервер и согласовала версию протокола MCP. Затем отправила уведомление о готовности клиента к работе. Получила список доступных инструментов и посмотрела, что для функции `ping` дополнительные аргументы не нужны, так как поле `properties` в `inputSchema` пустое. Вызвала функцию `ping` и убедилась, что она работает, поскольку она вернула `pong` без ошибки.

### initialize

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "masha-client",
      "version": "1.0"
    }
  }
}'
```

```http
HTTP/1.1 200 OK

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### notifications/initialized

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}'
```

```http
HTTP/1.1 202 Accepted
content-length: 0
```

### tools/list

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": {}
}'
```

```http
HTTP/1.1 200 OK

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

### tools/call

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "ping",
    "arguments": {}
  }
}'
```

```http
HTTP/1.1 200 OK

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

## 6. Поиск аудитории на localhost

В файле `tools.py` я написала функцию, которая ищет аудиторию клуба по его идентификатору. Если такого клуба нет, функция возвращает строку «Клуб не найден». Далее импортировала функцию в `server.py` и зарегистрировала её на сервере. Это нужно для того, чтобы функция стала MCP-инструментом.

Проверила работоспособность функций с помощью тестов.

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

Затем проверила, что новая функция доступна через MCP. При вызове `tools/list` появилось два инструмента: рядом с `ping` появился `lookup_club_room`.

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": {}
}'
```

```http
HTTP/1.1 200 OK

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Также дважды вызвала новую функцию через MCP. Для `orbit` получила номер аудитории Б-204, а для `ORBIT` — «Клуб не найден». В обоих случаях функция отработала без ошибки.

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    }
  }
}'
```

```http
HTTP/1.1 200 OK

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "ORBIT"
    }
  }
}'
```

```http
HTTP/1.1 200 OK

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

Использовала Docker Desktop на ноутбуке.

Сначала создала Dockerfile на основе данной заготовки. Указала, какую версию Python использовать, какие библиотеки установить, какие файлы скопировать и как запустить сервер. Также по условию указала адрес `0.0.0.0`, чтобы сервер принимал запросы извне контейнера.

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY server.py tools.py schedule.json .
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

Далее собрала Docker-образ и запустила из него контейнер, связав порт контейнера с портом моего ноутбука. С помощью команды `docker ps` проверила, что контейнер работает.

```bash
docker build -t club-mcp .
docker run -d --name club-server -p 127.0.0.1:8000:8000 club-mcp
docker ps
```

Вывод `docker ps`:

```text
CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS         PORTS                      NAMES
3a8683e46875   club-mcp   "python server.py --…"   6 seconds ago   Up 5 seconds   127.0.0.1:8000->8000/tcp   club-server
```

После этого повторила команды из предыдущих пунктов. Убедилась, что при вызове `tools/list` по-прежнему выводятся два инструмента, а при вызове `lookup_club_room` с аргументом `orbit` получаю нужную аудиторию без ошибки. Таким образом, сервер внутри контейнера работает так же, как при обычном запуске.

Результат `tools/list`:

```http
HTTP/1.1 200 OK

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Вызов `lookup_club_room` с аргументом `orbit`:

```http
HTTP/1.1 200 OK

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

Клиент: GitHub Copilot в VS Code (Agent). Подключение через MCP: Add Server, HTTP, `http://127.0.0.1:8000/mcp` (локальный Docker-контейнер).

Мой вопрос: Где встречается клуб с идентификатором orbit?

Вызванный инструмент: `lookup_club_room` — `club-mcp (MCP Server)`.

Input:

```json
{
  "club_id": "orbit"
}
```

Output:

```text
Б-204
```

Ответ Copilot: Клуб orbit находится в аудитории Б-204.


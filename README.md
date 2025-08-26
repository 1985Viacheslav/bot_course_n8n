## Бот подбора онлайн‑курсов (n8n)

Бот на базе n8n помогает подобрать онлайн‑курсы: задаёт 2 вопроса (имя и тема интереса), формирует `search_query`, обращается к Google Custom Search и возвращает пользователю топ‑3 релевантных ссылок.

### Как это работает
- Чат‑триггер принимает сообщение пользователя.
- AI‑агент (OpenAI) ведёт короткий диалог и возвращает строгий JSON с `message` и `search_query`.
- Если `search_query` заполнен, выполняется запрос к Google Custom Search.
- Результаты форматируются в человекочитаемый текст и отправляются пользователю.

### Состав воркфлоу (узлы)
- `When chat message received` — входящий чат‑триггер.
- `AI Agent` — система диалога и формат ответа.
- `OpenAI Chat Model` — языковая модель.
- `Simple Memory` — окно памяти 8 сообщений.
- `Edit Fields3` — извлекает `search_query` из JSON.
- `If1` — проверка заполненности `search_query`.
- `HTTP Request` — вызов Google Custom Search API.
- `Edit Fields` — сборка итогового сообщения пользователю.

## Быстрый старт (локально/сервер)

### Требования
- Docker и Docker Compose
- Домен (для HTTPS) — рекомендуется
- Доступы:
  - OpenAI API key
  - Google API key и CSE `cx`

### Развёртывание n8n (Docker Compose)
Создайте `docker-compose.yml`:
```yaml
version: "3.8"
services:
  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=${N8N_HOST}
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://${N8N_HOST}/
      - GENERIC_TIMEZONE=Europe/Moscow
    volumes:
      - ./n8n_data:/home/node/.n8n
```
Создайте `.env` рядом:
```bash
N8N_HOST=your-domain.com
```
Запуск:
```bash
docker compose up -d
```

### HTTPS (рекомендуется)
Настройте обратный прокси (nginx/traefik) и выпустите сертификат Let's Encrypt. Пример nginx (HTTP → локальный порт 5678):
```nginx
server {
  listen 80;
  server_name your-domain.com;
  location / {
    proxy_pass http://127.0.0.1:5678/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```
Далее настройте HTTPS (443) с certbot или аналогом.

## Импорт и настройка воркфлоу

1) Откройте UI n8n → Workflows → Import from File → выберите `подбор курсов (1).json`.
2) Замените плейсхолдеры секретов на свои значения:
   - `When chat message received.webhookId` → `REPLACE_WITH_YOUR_WEBHOOK_ID`
   - `OpenAI Chat Model.credentials.openAiApi.id` → `REPLACE_WITH_YOUR_N8N_CREDENTIAL_ID`
   - `OpenAI Chat Model.credentials.openAiApi.name` → `REPLACE_WITH_YOUR_OPENAI_CREDENTIAL_NAME`
   - В узле `HTTP Request` параметры запроса:
     - `key` → `REPLACE_WITH_YOUR_GOOGLE_API_KEY`
     - `=cx` → `REPLACE_WITH_YOUR_CSE_CX`
   - `meta.instanceId` заполняется n8n автоматически, оставьте плейсхолдер.
3) В разделе Credentials создайте/привяжите OpenAI API ключ и примените его в узле `OpenAI Chat Model`.
4) Сохраните воркфлоу и при необходимости включите его (Active).

## Проверка работы
- Внутри воркфлоу запустите тест и используйте чат‑панель: бот спросит имя и тему, затем вернёт результаты.
- Либо используйте публичный вебхук, если у вас настроен `webhookId` и внешний URL.

## Кастомизация
- Измените `systemMessage` в узле `AI Agent` для иной логики диалога.
- Отредактируйте узел `Edit Fields`, чтобы изменить формат ответа или количество ссылок.
- Правила в `If1` регулируют, когда отправлять запрос к Google.

## Частые проблемы
- 403/429 в `HTTP Request` — проверьте ключ/`cx`, квоты и статус CSE.
- Ошибки модели — проверьте корректность OpenAI Credentials и доступность выбранной модели.
- Смотрите Execution Log запуска в n8n для отладки.

## Безопасность
В репозитории используются плейсхолдеры вместо секретов:
- `REPLACE_WITH_YOUR_WEBHOOK_ID`
- `REPLACE_WITH_YOUR_N8N_CREDENTIAL_ID`
- `REPLACE_WITH_YOUR_OPENAI_CREDENTIAL_NAME`
- `REPLACE_WITH_YOUR_GOOGLE_API_KEY`
- `REPLACE_WITH_YOUR_CSE_CX`
- `REPLACE_WITH_YOUR_N8N_INSTANCE_ID`

Храните секреты в Credentials n8n и переменных окружения, не в JSON воркфлоу.

# Вход через eGov QR

Пользователь нажимает «Войти через eGov», сканирует QR в eGov Mobile (раздел «eGov QR») и подтверждает. Ваш бэкенд получает XML с подписью XMLDSig и сертификатом пользователя (ИИН, ФИО).

- API: `https://sign.mussin.kz/relay/v1/egov` — без ключей, CORS открыт.
- Домен релея уже в whitelist eGov Mobile, свой домен регистрировать не нужно.
- QR живёт 5 минут. Статусы: `pending → scanned → completed | expired | rejected`.

Попробовать вживую: [sign.mussin.kz/#sso](https://sign.mussin.kz/#sso)

## Промпт для ИИ-агента

Вставьте в Claude Code, Cursor или Copilot в своём репозитории.

```text
Встрой в этот проект вход через eGov QR (приложение eGov Mobile) через KazEDS Relay. Используй текущий стек и конвенции проекта, напиши тесты.

API: https://sign.mussin.kz/relay/v1/egov (без ключей, CORS открыт). Домен релея уже в whitelist eGov Mobile.

1. Бэкенд POST /auth/egov/start:
   - сгенерируй nonce (32 hex), сохрани с TTL 5 мин;
   - POST {API}/sessions с JSON:
     {"description":"Вход в <Сервис>","organisation":{"nameRu":"<Сервис>","bin":"<БИН или 000000000000>"},
      "signMethod":"XML","documentsToSign":[{"id":1,"nameRu":"Вход в <Сервис>",
      "documentXml":"<login><service>...</service><nonce>{nonce}</nonce><timestamp>{ISO}</timestamp></login>"}]}
   - ответ: {session_id, qr_content, deeplink, expires_at}; свяжи session_id с nonce, отдай фронту qr_content, deeplink, expires_at, session_id.

2. Фронтенд: кнопка «Войти через eGov QR» → QR из qr_content (любая QR-библиотека), на мобильном — кнопка-ссылка deeplink, таймер до expires_at.
   Опрашивай свой бэкенд GET /auth/egov/status/:session_id каждые 2 с; бэкенд сам ходит в GET {API}/{session_id}/status.
   Статусы: pending → scanned → completed | expired | rejected.

3. При completed бэкенд берёт signedDocuments[0].documentXml и:
   - проверяет подпись XMLDSig и цепочку сертификата до НУЦ РК (NCANode / Kalkan SDK), релей проверяет только структуру;
   - проверяет, что nonce совпадает, не использован и не истёк;
   - достаёт из сертификата: ИИН из subject serialNumber (IIN…), ФИО из CN / SURNAME / GIVENNAME, БИН из OU (BIN…), если ключ юрлица.

4. Найди или создай пользователя по ИИН, выдай свою сессию/JWT, удали nonce.

Правила: результату с фронта не доверять, статус и XML бэкенд получает сам; QR живёт 5 минут; при expired предложи новый QR.
```

## API

Два запроса: создать сессию и опрашивать статус. Проверку XMLDSig делайте на своём бэкенде.

```bash
# 1. создать сессию входа
curl -X POST https://sign.mussin.kz/relay/v1/egov/sessions \
  -H 'Content-Type: application/json' -d '{
  "description": "Вход в MyStartup",
  "organisation": { "nameRu": "MyStartup", "bin": "000000000000" },
  "signMethod": "XML",
  "documentsToSign": [{ "id": 1, "nameRu": "Вход в MyStartup",
    "documentXml": "<login><nonce>8f3a…</nonce></login>" }]
}'
# → { session_id, qr_content, deeplink, expires_at }

# 2. показать QR из qr_content и опрашивать каждые 2 с
curl https://sign.mussin.kz/relay/v1/egov/{session_id}/status
# → { status: "completed",
#     signedDocuments: [{ documentXml: "<login>…<ds:Signature>" }] }
```

## Проверка

Подпись обязательно проверяйте на своём бэкенде: см. [verify.md](verify.md).

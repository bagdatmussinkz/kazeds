# Подпись документов ЭЦП

Сайт отправляет файл (PDF и т. п.) в eGov Mobile, пользователь подписывает его своим ключом ЭЦП в телефоне, сайт получает подпись CMS (PKCS#7) с данными внутри (`CMS_WITH_DATA`). NCALayer не нужен.

- API: `https://sign.mussin.kz/relay/v1/egov` — без ключей, CORS открыт.
- **Лимит: запрос до 200 КБ** (файл примерно до 150 КБ после base64). Больше — релей ответит `413` с кодом `KAZEDS_PAYLOAD_TOO_LARGE`. Так сервис остаётся бесплатным и стабильным.
- Большой файл подписывайте **по хешу**: отправьте на подпись короткий текст с именем файла и его SHA-256 (см. ниже).
- Подписанный CMS приходит в `signedDocuments[0].document.file.data` (base64).

Попробовать вживую (можно прикрепить свой файл): [sign.mussin.kz/#eds](https://sign.mussin.kz/#eds)

## Промпт для ИИ-агента

Вставьте в Claude Code, Cursor или Copilot в своём репозитории.

```text
Добавь в этот проект подпись документов ЭЦП (НУЦ РК) через eGov Mobile и KazEDS Relay, без NCALayer. Используй текущий стек и конвенции проекта, напиши тесты.

API: https://sign.mussin.kz/relay/v1/egov (без ключей, CORS открыт). Домен релея уже в whitelist eGov Mobile.

1. Бэкенд POST /documents/:id/sign/start:
   - возьми файл документа (PDF и т. п.), закодируй в base64;
   - POST {API}/sessions с JSON:
     {"description":"Подписание: <название документа>","organisation":{"nameRu":"<Сервис>","bin":"<БИН или 000000000000>"},
      "signMethod":"CMS_WITH_DATA","documentsToSign":[{"id":1,"nameRu":"<название документа>",
      "document":{"file":{"mime":"application/pdf","data":"<base64>"}}}]}
   - ответ: {session_id, qr_content, deeplink, expires_at}; сохрани session_id у документа, отдай фронту qr_content, deeplink, expires_at.

2. Фронтенд: кнопка «Подписать через eGov» → QR из qr_content, на мобильном — кнопка deeplink, таймер до expires_at.
   Опрашивай свой бэкенд каждые 2 с; бэкенд сам ходит в GET {API}/{session_id}/status. Статусы: pending → scanned → completed | expired | rejected.

3. При completed бэкенд берёт signedDocuments[0].document.file.data (CMS в base64) и:
   - проверяет CMS: подпись, совпадение подписанных данных с исходным файлом, цепочку сертификата до НУЦ РК и срок (NCANode / Kalkan SDK);
   - достаёт из сертификата ИИН (serialNumber, IIN…), ФИО и, если есть, БИН;
   - сохраняет CMS рядом с документом и помечает документ подписанным.

Правила: результату с фронта не доверять; QR живёт 5 минут; запрос не больше 200 КБ (файл примерно до 150 КБ), иначе релей вернёт 413; большой файл подписывай по SHA-256 хешу.
Ключ ЭЦП никогда не попадает на сервер: подписывает телефон.
```

## API

Подписанный CMS приходит в signedDocuments[0].document.file.data. Проверяйте его на своём бэкенде.

```bash
# 1. отправить документ на подпись
curl -X POST https://sign.mussin.kz/relay/v1/egov/sessions \
  -H 'Content-Type: application/json' -d '{
  "description": "Подписание договора №12",
  "organisation": { "nameRu": "MyStartup", "bin": "000000000000" },
  "signMethod": "CMS_WITH_DATA",
  "documentsToSign": [{ "id": 1, "nameRu": "Договор №12",
    "document": { "file": { "mime": "application/pdf", "data": "<base64>" } } }]
}'
# → { session_id, qr_content, deeplink, expires_at }

# 2. показать QR и опрашивать каждые 2 с
curl https://sign.mussin.kz/relay/v1/egov/{session_id}/status
# → { status: "completed",
#     signedDocuments: [{ document: { file: { data: "<CMS base64>" } } }] }
```

## Большие файлы: подпись хеша

Файлы больше ~150 КБ бесплатный релей не принимает. Подпишите вместо файла его хеш:

```text
Документ: dogovor-12.pdf
SHA-256: 9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```

Отправьте этот текст как `text/plain` в `documentsToSign`. Человек увидит в eGov Mobile имя файла и хеш, а вы храните CMS рядом с оригиналом и при проверке сверяете хеш. Если вам нужно подписывать большие файлы целиком, напишите в [@kazedsbot](https://t.me/kazedsbot): готовим отдельный, возможно платный, вариант.

## Проверка

Подпись обязательно проверяйте на своём бэкенде: см. [verify.md](verify.md). Проверить файл вручную можно в [ezSigner](https://ezsigner.kz).

# Сайты, которые требуют NCALayer

## Если вы пользователь

1. Установите [расширение KazEDS для Chrome](https://chromewebstore.google.com/detail/kazeds/hjhbchemnnfpkcjoekapillcpfcncmli) (или [скачайте .zip](https://sign.mussin.kz/ext/eds_v2.0.23.zip)).
2. Нажмите «Подписать» на сайте, как обычно. Вместо NCALayer появится QR.
3. Отсканируйте QR в eGov Mobile и подтвердите. Подпись вернётся на сайт.

Сайт ничего не заметит: расширение отвечает на тот же протокол, что и NCALayer.

## Если вы сотрудник компании, чей сайт требует NCALayer — NCALayer.js (KazEDS Bridge)

Добавьте **первой строкой в `<head>`** страниц, где есть подпись:

```html
<script src="https://sign.mussin.kz/ext/kazeds-bridge.js"></script>
```

Без `defer`: многие сайты открывают сокет NCALayer сразу при загрузке, и bridge должен успеть раньше. Код сайта и `ncalayer-js-client` менять не нужно.

Как работает:

- Проверяет, запущен ли у посетителя настоящий NCALayer. Если да, ничего не трогает.
- Если NCALayer нет, предлагает выбор: подписать через eGov QR с телефона или установить NCALayer.
- Подпись приходит в тот же вызов `ncalayer-js-client`, ваш бэкенд проверяет её как обычно ([verify.md](verify.md)).
- Данные на подпись — до 200 КБ на запрос. Если сайт шлёт больше (например, PDF со сканами), bridge покажет «Документ больше 200 КБ» и вернёт ошибку, как при отмене. Для таких сайтов пока нужен NCALayer или подпись хеша.
- Если у посетителя стоит расширение KazEDS, bridge не вмешивается.

Настройки — атрибуты `data-*` у тега `<script>`:

| Атрибут | Значения | По умолчанию |
|---|---|---|
| `data-mode` | `choose` — показать выбор; `egov` — сразу QR | `choose` |
| `data-org` | название организации в eGov Mobile | домен сайта |
| `data-bin` | БИН организации в eGov Mobile | `000000000000` |

```html
<script src="https://sign.mussin.kz/ext/kazeds-bridge.js" data-mode="egov" data-org="ТОО Пример" data-bin="123456789012"></script>
```

KazEDS не связан с NCALayer или НУЦ РК.

# Синхронизация дневника — актуальный контракт

Текущие форматы — push v8, pull v4, receipt/settle v2; журнал и ack сохраняют прежнюю оболочку. Push v6/v7 и pull v1–v3 доступны в пределах таблицы совместимости. Поддержка v8 сама по себе не означает поддержки нового `seriesOccurrences`: для него нужен сервер с WAY-029. [Реализация и приёмка](STATUS.md).

## Запуск и доступ

Из корня worktree, Node.js 24, PostgreSQL 17:

```sh
npm ci
npm run api:build
npm run db:migrate
npm run sync:generation -- init # Только первое включение, см. SYNC-RESTORE
npm run api:start
```

Использовать настройки [API-LOCAL](API-LOCAL.md) и [API-AUTH](API-AUTH.md). `DATABASE_URL` может указывать на обычную локальную PostgreSQL без Docker. Сборка не подключается к БД. Мигратор применяет полный каталог выбранного выпуска, не переписывая ранее применённые миграции. 0003 и 0004 — историческое введение обмена и поколения; ими нельзя ограничивать установку текущего выпуска. До миграции readiness отвечает `MIGRATIONS_REQUIRED`.

На подготовленном Mac можно использовать `../way-local-services/with-env.sh npm run db:migrate` и `../way-local-services/with-env.sh npm run api:start`; это внешняя локальная утилита, не зависимость репозитория. Для проверок нужна отдельная БД. Исходная `way_dev` при реализации этого блока не изменялась.

Маршруты push, pull, receipt и settle — JSON POST, `Cache-Control: no-store`. Владелец берётся из действующей сессии. Web передаёт HttpOnly-cookie, разрешённый Origin и `X-Way-Auth: 1`; native — Bearer, без Origin/cookie. Двойные credentials отклоняются. В теле нет accountId. CORS/guards совпадают с авторизацией. Секреты и токены не включаются в URL, логи и примеры ниже.

```sh
curl http://127.0.0.1:3081/v1/sync/push \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <native session token>' \
  --data-binary @operation.json
```

`operation.json` — подготовленный пакет. Ниже приведены полные примеры v8/v4 и архив прежних форматов. Сессия должна быть настоящей для своей локальной среды. Для серверной проверки с вымышленными аккаунтами допустима ручная подготовка accounts/auth_emails/auth_sessions в отдельной БД, с SHA-256 digest токена. Обхода авторизации и seed endpoint нет. Это не проверяет email/парольный вход.

## Версии и атомарность

| Клиент | Сервер WAY-019 | Сервер до WAY-019 |
| --- | --- | --- |
| Push v8, pull v4 | Поддерживаются новые и прежние записи | Pull v4 отклоняется, клиент сохраняет очередь и показывает несовместимость |
| Push v6/v7, pull v1–v3 | Прежняя запись может пройти для прежних сущностей. Перезапись новой сущности или создание прежнего исключения для серии v2 отклоняется. Страница с новым форматом отклоняется целиком | Совместимость в пределах предыдущего выпуска |
| Точный прежний пакет | Совпадающая квитанция возвращается до проверки права на новую запись. Receipt/settle сохраняют прежние правила поколения | Прежнее поведение |

В Task v7 и каждом определении серии v2 обязательны канонические настройки `reminders` с полями `enabled` и `offsetsMinutes`. Старые записи читаются с выключенными настройками по умолчанию. История Task v8 описывает создание или изменение, включая выбор версии. Task history v9 содержит снимки до и после материализации экземпляра. Series history v3 хранит новую редакцию и прежний снимок, v4 — создание через прежнюю команду создания серии с новым снимком. Исторические записи старых версий передаются в исходном формате. В записи под push v6/v7 новые схемы отклоняются. При записи Task с изменёнными напоминаниями сервер проверяет итог по новой истории, включая историю переносимой записи. Для новой Task с неполной прежней историей действует существующее исключение.

Push v8 сохраняет поколение, guards, approvals, лимиты и порядок записи. Pull v4 возвращает полный журнал без преобразования сохранённых payload. Новая SQL-миграция не требуется, потому что записи и события хранятся в существующих JSONB. Сервер не меняет generation при обновлении Way.

Task передаётся в schemaVersion 6/7, серия — 1/2, история дел — в форматах 1–9, история серий — 1–4. ID старых записей сохраняются: непустые строки до 200 UTF-16 code units. operationId — UUID в нижнем регистре. Неизвестные поля, неподдерживаемые версии, NUL и непарные UTF-16 суррогаты отклоняются. Глубина JSON ограничена 32; до 2000 определений каждой области серии, 100 элементов monthlyWeekdays и 366 yearly. Действуют чистые валидаторы ядра и строгая проверка структуры, текстовые пределы 200/5000.

`revision` внутри payload сохраняет локальное происхождение. `serverVersion` и `sequence` — отдельные канонические десятичные строки, до 9223372036854775807. Ноль допустим только для позиции до первого коммита. Время устройства не определяет победителя. Исчерпание счётчика даёт SERVICE_UNAVAILABLE, без переполнения/записи.

В push одна атомарная операция: `writes`, `guards`, `history`, а в v7/v8 также обязательный массив `approvals` (может быть пустым). `baseVersion:null` создаёт отсутствующую запись, строка точно сравнивается с serverVersion. Guards проверяют прочитанные зависимости без их изменения. Одна сущность не повторяется и не входит одновременно в guards и writes. History относится к writes. Для исключения версия серии входит в guards либо серия входит в writes.

Полный пакет сначала проверяется. При успехе каждому write назначается очередная serverVersion, всем — один sequence. Состояния, новые события, неизменяемый журнал и квитанция фиксируются одной транзакцией. История не перезаписывается: прежний ID с тем же содержимым не дублируется, с другим — конфликт. Изменённому состоянию нужны новые события; исключение — первоначальная Task с historyComplete=false. Старые события можно дослать при неизменном value и актуальной baseVersion; локальная revision не используется как уникальный номер истории. Полностью пустой по результату пакет отклоняется.

В commit.history сервер включает только новые события. При получении собственного коммита клиент должен подтвердить каждое событие исходного пакета по текущему ответу либо по ранее полученной серверной истории с меньшим sequence, с полным совпадением содержимого и пары kind/id. Отсутствие события в обоих источниках — нарушение целостности ответа, а не подтверждение доставки. Наличие события только в локальном дневнике не заменяет эту проверку.

История v7 — только `type: updated`, `reason: syncResolution`: пользователь выбрал итог версии при синхронизации. `changes` содержит фактические отличия обычных полей и/или атомарное поле `state` с `before`/`after`, каждый из которых содержит ровно `status`, `completedAt`, `cancelledAt`. Действуют обычные инварианты состояния: у active обе даты null, у completed заполнена только completedAt, у cancelled — только cancelledAt. Одинаковое состояние не является изменением. Это не statusChanged и не повторное выполнение/отмена. `occurredAt` — время решения; выбранная историческая дата остаётся в state и payload Task. Форматы 1–6 не расширяются полем state, прежние события не переписываются. Изменение recurrence по-прежнему использует v6.

Клиент решения пересечений включает всех просмотренных участников в основания операции: изменённые — в writes, неизменённые — в guards. Для повторения проверяется версия серии и состояние экземпляра по исходной дате. Guard фиксируется при подтверждении и сохраняется с outbox, поздняя отправка не подставляет новую версию незаметно. Конкурентная правка требует нового просмотра после 409; при неизменённых сущностях отдельная операция нужна только для нового подтверждения одновременного выполнения; без изменений и подтверждений push не создаётся.

В guards добавлен вид `occurrence`: `{kind:"occurrence",seriesId,nominalDate,taskId,baseVersion}`. Для вычисляемого повторения taskId/baseVersion равны null/null — это проверка отсутствия сохранённого экземпляра, а не создаваемая сущность. Для сохранённого экземпляра передаются его ID и serverVersion. Смешанные null/не-null, неверная дата, повтор одной пары и отсутствие связанной серии в обычных guards/writes отклоняются. Все виды guards вместе ограничены 200 элементами.

Сервер проверяет пару `(seriesId, nominalDate)` в текущем аккаунте под блокировкой потока, до writes, в той же транзакции. Новое исключение, другой ID или версия дают `409 SYNC_OCCURRENCE_CONFLICT`; частично импортированного дела не возникает. Состояние экземпляра проверяется независимо от его статуса и наличия расписания. Создание собственного исключения в этой же операции допустимо, если перед записью условие отсутствия выполнено. Проверка относится к указанной исходной дате, а не блокирует любые изменения всего календаря. Старый API не поддерживает новый вид guard: перед использованием обновить API и клиенты; не отбрасывать guard при повторе.

Исторически при введении v7 требовались обновлённые API и клиенты; старый API не принимает v7, старый клиент не читает его как прежний формат. Обновлять согласованно, без обхода ошибки неизвестной версии или очистки локальной базы. Тогда версии Task/серии/локальной БД оставались 6/1/10. Теперь действуют версии из таблицы WAY-019 выше и DATA-MODEL. Сам формат истории v7 не требует SQL-миграции; текущему выпуску отдельно нужна миграция 0004 для поколения восстановления.

В текущем протоколе createdAt уже существующей сущности неизменяем. Сохранённый recurrence origin не снимается и не подменяется; самостоятельное дело можно впервые связать с серией. Редактирование серии не оставляет сохранённые исключения без их definitionId в definitions/archivedDefinitions. Origin первоначальной даты сохраняется после переноса. Проекции, TimeZoneState, локальные квитанции, тема и секреты не передаются.

`occurredAt` каждой поддерживаемой версии истории должен быть строкой, для которой Date.parse возвращает конечное время; числа и другие типы не приводятся к строке. Исторический source v5 и каждое ненулевое before/after поля recurrence в v6 должны целиком совпадать с origin соответствующей Task: seriesId, nominalDate, key и definitionId. Связанная серия и её активное/архивное определение дополнительно проверяются в области аккаунта при принятии Task. Старые форматы без recurrence не получают выдуманных ссылок. Нарушение — 400 INVALID_REQUEST до начала записи синхронизации. Ранее сохранённые журнал/история/квитанции этой проверкой не переписываются.

## Условие набора занятий серии — WAY-029

При сдвиге будущего графика push v8 может содержать в `guards` объект `{"kind":"seriesOccurrences","seriesId":"…","versionSum":"…"}`. `versionSum` — каноническая неотрицательная десятичная строка, до 40 цифр; `0` допустим для пустого набора. В одном пакете условие для серии уникально и требует записи этой серии в `writes`. Предельный размер общего массива guards остаётся 200.

Сервер под блокировкой потока аккаунта сравнивает условие с суммой `server_version` всех сохранённых Task этой серии. Несовпадение возвращает HTTP 409 `SYNC_OCCURRENCE_CONFLICT` с `operationId`; квитанция сохраняет результат, пакет не применяется. Это дополняет проверки версии самой серии и отдельных занятий, защищая решение от нового или изменённого исключения на другом клиенте. После разбора нужен новый подтверждённый выбор с актуальным условием.

Pull, SQL-схема и версии Task/Series не меняются. Сервер до WAY-029 не понимает это условие, даже если принимает push v8. Обновлять API следует до использования клиентами сдвига графика; откат требует совместимого API. В проверке двух клиентов конкурентное изменение приводило к HTTP 409 и повторному выбору в интерфейсе. [Разбор конфликтов](architecture/CLIENT-SYNC.md).

## Подтверждение одновременного выполнения — P2-17

В v7/v8 `approvals` содержит пары `{left, right}`. Участник: `{kind:"task", id, schedule}` для самостоятельного дела либо `{kind:"occurrence", seriesId, nominalDate, schedule}` для отдельной даты серии. `schedule` — полный timed-слот с startAt/endAt/timeZone, включая неизвестный endAt=null. Пара упорядочена по ключу участника, одинаковые участники/пары и лишние поля отклоняются. Решение относится к данной паре и времени, а не ко всему аккаунту или всей серии.

Оба участника обязательно входят в writes/guards. Для повторения обязательны версия серии и occurrence guard; если экземпляр существует, также его обычный guard/write. Сервер под теми же блокировками проверяет версии/наличие экземпляров, затем соответствие активных итоговых слотов участникам approvals. Устаревший guard даёт 409 до записи; неверный слот — 400. Допустима операция только с approvals: она не меняет сущности/их версии и не создаёт вымышленных событий Task, но получает собственный sequence и обычную идемпотентную квитанцию с versions=[].

Непустые approvals сохраняются в JSON commit в существующей sync_commits и возвращаются в pull v3/v4. SQL-миграции не добавлены. Получатель собирает согласованные пары из журнала; изменение времени/отмена участника делает прежнюю пару неактуальной. Собственный echo обязан содержать все approvals исходного пакета с точным совпадением. Отсутствующее подтверждение не считается доставленным.

Pull v1/v2 может читать старые коммиты, но при достижении коммита с approvals сервер отвечает UNSUPPORTED_SYNC_VERSION и не отдаёт усечённую запись. Новый клиент со старым сервером также требует обновления, без downgrade. Локальный SyncState=8 не позволяет старой вкладке обработать новый outbox и потерять approvals. При введении approvals физические схемы оставались 10; WAY-019 поднял их до IndexedDB 12 / SQLite 11. Сначала обновить API, затем клиенты; старые пакеты v6, квитанции, истории и данные не переписываются.

## Совместимость и повтор после обрыва

Операции push принимаются в v6/v7/v8 с обязательным UUID v4 `generation`, полученным из pull v2/v3/v4. Новые клиенты отправляют v8; v6 сохраняется для прежних очередей без approvals. Он входит в fingerprint вместе с остальным пакетом и не меняется после заморозки. Под блокировками поколения и аккаунта сервер сначала ищет квитанцию: совпадающий ID/пакет возвращает прежний результат 200/409, включая v1–v5; другой fingerprint даёт OPERATION_ID_REUSED. При отсутствии квитанции v1–v5 отклоняются как UNSUPPORTED_SYNC_VERSION. Несовпадающее поколение v6/v7/v8 даёт 409 SYNC_GENERATION_CHANGED до записи сущностей/квитанции.

В одном поколении разрешён повтор того же замороженного пакета. Это закрывает обрыв после локального сохранения до HTTP и потерю ответа после COMMIT. Внешний файл поколения и маркер БД сверяются для каждой sync-транзакции; при отсутствии/несовпадении, а также во время восстановления — 503 SYNC_RESTORE_UNAVAILABLE. Поколение не меняется при обычном перезапуске. Любой поддерживаемый restore, включая отдельный аккаунт, меняет его по обязательной [процедуре](SYNC-RESTORE.md). Произвольный откат БД вместе с внешним маркером или без процедуры этой гарантии не имеет.

Курсоры v2 подписаны и содержат поколение. Старый курсор v1 либо иное поколение при pull вызывает SYNC_RESET_REQUIRED, даже если streamId сохранился. Клиент перестраивает mirror и проверяет сохранность прежних коммитов/истории; потеря доказательств оставляет recovery и местные данные. Пакет прежнего поколения не перепривязывается к новому.

Read-only `/v1/sync/receipt`: `{protocolVersion:2, checkpoint, packet}`. Поддерживаются исходные пакеты v1–v8, вложенный пакет до 1 МиБ, всё тело до 1 МиБ + 4096 байт. Действуют сессия, guards и блокировки аккаунта/поколения; проверяется подписанный checkpoint этого аккаунта и потока. Для чтения старой квитанции допускается прежний подписанный курсор v1. Старый курсор v2 другого поколения нужно заменить проверенной текущей сверкой, не подделывать.

Ответ: `{protocolVersion:2, operationId, result:{status:200|409, body}}`. Отсутствие квитанции — 409 SYNC_RECEIPT_UNKNOWN, а не доказательство, что операция не исполнялась; `result:null` клиент отклоняет. Только сохранённый результат отказа внутри result подтверждает отклонение. Endpoint не пишет дневник, историю, коммиты или квитанции. Некорректный/чужой курсор — INVALID_SYNC_CURSOR, иной поток/поколение — SYNC_RESET_REQUIRED, несовпадающий fingerprint — OPERATION_ID_REUSED.

`POST /v1/sync/settle` принимает ту же оболочку, что receipt. Это **записывающий** endpoint остановки неподтверждённого пакета перед разбором: существующая квитанция возвращается неизменно; если её нет, пакет v5/v6/v7/v8 текущего поколения получает долговечный отказ `result:{status:409,body:{code:"SYNC_REVIEW_REQUIRED",operationId}}`. Сам HTTP-ответ settlement — 200 с результатом внутри. Записывается только квитанция; сущности, история, коммит и sequence не меняются. Блокировка аккаунта сериализует отказ с задержанным push: если push уже успел, возвращается его результат; если отказ зафиксирован первым, поздний push получает этот отказ. Повтор settlement идемпотентен; другой fingerprint — OPERATION_ID_REUSED. Для старого поколения/пакета без generation отсутствие квитанции остаётся SYNC_RECEIPT_UNKNOWN. Нельзя объявлять такой пакет неисполненным или менять его поколение.

Клиент не вызывает push при открытии разбора. Он обновляет входящие данные, получает квитанции либо останавливает ещё не принятые пакеты через settle, затем сохраняет выбор участников до решения пользователя. Старый v5-клиент на другом устройстве мог отправлять пакет прямо из разбора; поэтому сервер принимает новые записи только от v6/v7/v8 с дополнительной защитой новых сущностей от старого клиента по таблице совместимости. Формат тела с generation/guards не меняется, новая версия запрещает прежний небезопасный путь. Обычный автоматический повтор v6 в том же поколении сохранён.

Готовые пакеты v1–v4 остаются read-only и не получают generation задним числом. Их неизвестный исход требует подтверждения из прежнего журнала. Не замороженные записи v4/v5 можно перевести на новый протокол; потерянные guards более старого формата требуют свежего просмотра. Старые архивы и исходные пакеты сохраняются. Ограничение прежней версии не объявляется автоматически исправленным для уже неизвестных старых отправок.

Исторический переход при введении поколения требовал остановить старые API, подготовить независимый файл, применить миграцию 0004 и выполнить первоначальный init. При переходе уже настроенного протокола v5→v6 новых миграций и смены поколения не требовалось. Для установки или обновления текущего выпуска применяется полный каталог миграций этого выпуска по [API-LOCAL](API-LOCAL.md), а не только 0004. Init нужен лишь при первоначальном включении механизма. Смешанный пул серверов не поддерживается; клиент не понижает протокол и не очищает очередь ради совместимости. Подробности — [CLIENT-SYNC](architecture/CLIENT-SYNC.md), эксплуатация — [SYNC-RESTORE](SYNC-RESTORE.md).

## Примеры для выпущенного клиента

Начать с `POST /v1/sync/pull` в авторизованной сессии. Первый запрос для данного аккаунта:

```json
{
  "protocolVersion": 4,
  "cursor": null,
  "limit": 20
}
```

Используйте полученный `generation` вместо условного UUID ниже. При постраничной выдаче передайте в следующем pull выданный `pageToken` вместо `cursor`. Сохраните `checkpoint` последней страницы вместе с её изменениями.

### Создать дело с напоминаниями, выключенными по умолчанию

Полный запрос `POST /v1/sync/push` создаёт дело в аккаунте, где его ID свободен. Событие создания содержит тот же снимок полей и настройки напоминаний.

```json
{
  "protocolVersion": 8,
  "approvals": [],
  "generation": "42d8ec16-f924-4295-bef9-e33a3951f07f",
  "operationId": "00000000-0000-4000-8000-000000000001",
  "writes": [
    {
      "kind": "task",
      "id": "task-1",
      "baseVersion": null,
      "value": {
        "schemaVersion": 7,
        "id": "task-1",
        "title": "Купить продукты",
        "description": "Список",
        "estimateMinutes": 30,
        "isImportant": true,
        "isUrgent": false,
        "deadlineDate": null,
        "schedule": {
          "kind": "day",
          "date": "2026-10-28"
        },
        "recurrence": null,
        "status": "active",
        "completedAt": null,
        "cancelledAt": null,
        "revision": 1,
        "historyComplete": true,
        "createdAt": "2026-10-28T09:00:00.000Z",
        "updatedAt": "2026-10-28T09:00:00.000Z",
        "reminders": {"enabled": false, "offsetsMinutes": []}
      }
    }
  ],
  "guards": [],
  "history": [
    {
      "kind": "task",
      "value": {
        "schemaVersion": 8,
        "id": "event-1",
        "taskId": "task-1",
        "revision": 1,
        "occurredAt": "2026-10-28T09:00:00.000Z",
        "type": "created",
        "snapshot": {
          "title": "Купить продукты",
          "description": "Список",
          "estimateMinutes": 30,
          "isImportant": true,
          "isUrgent": false,
          "deadlineDate": null,
          "schedule": {
            "kind": "day",
            "date": "2026-10-28"
          },
          "status": "active",
          "completedAt": null,
          "cancelledAt": null,
          "reminders": {"enabled": false, "offsetsMinutes": []}
        }
      }
    }
  ]
}
```

Ответ на первом коммите пустого аккаунта:

```json
{
  "protocolVersion": 1,
  "operationId": "00000000-0000-4000-8000-000000000001",
  "status": "accepted",
  "sequence": "1",
  "versions": [
    {
      "kind": "task",
      "id": "task-1",
      "serverVersion": "1"
    }
  ]
}
```

### Проверить набор исключений при изменении серии

В следующем примере серия уже существует в версии `"1"` с началом в 09:00. Подтверждённое зеркало содержит ноль сохранённых исключений. Клиент сдвигает время до 10:00 и передаёт условие о составе исключений вместе с изменением серии. Снимки в истории приведены полностью, чтобы показать связь условия с записью. Если после просмотра появится исключение, сервер отклонит решение. При реальном редактировании берите сумму версий из своего полного зеркала.

```json
{
  "protocolVersion": 8,
  "generation": "42d8ec16-f924-4295-bef9-e33a3951f07f",
  "operationId": "00000000-0000-4000-8000-000000000022",
  "writes": [
    {
      "kind": "series",
      "id": "series-1",
      "baseVersion": "1",
      "value": {
        "schemaVersion": 2,
        "id": "series-1",
        "revision": 2,
        "createdAt": "2026-10-28T09:00:00.000Z",
        "updatedAt": "2026-10-29T09:00:00.000Z",
        "definitions": [
          {
            "id": "definition-1",
            "anchorDate": "2026-10-01",
            "fromDate": "2026-10-01",
            "throughDate": null,
            "rule": {"kind": "monthlyDates", "interval": 1, "days": ["last"]},
            "template": {
              "title": "Месячное дело",
              "description": "",
              "estimateMinutes": 30,
              "isImportant": false,
              "isUrgent": false,
              "reminders": {"enabled": false, "offsetsMinutes": []}
            },
            "slot": {
              "kind": "timed",
              "startTime": "10:00",
              "timeZone": "Europe/Moscow",
              "durationMinutes": 30,
              "fold": "earlier",
              "gap": "skip"
            }
          }
        ]
      }
    }
  ],
  "guards": [{"kind": "seriesOccurrences", "seriesId": "series-1", "versionSum": "0"}],
  "history": [
    {
      "kind": "series",
      "value": {
        "schemaVersion": 3,
        "type": "change",
        "revision": 2,
        "id": "event-series-change",
        "seriesId": "series-1",
        "requestId": "local-series-change",
        "occurredAt": "2026-10-29T09:00:00.000Z",
        "fromDate": "2026-10-01",
        "before": {
          "schemaVersion": 2,
          "id": "series-1",
          "revision": 1,
          "createdAt": "2026-10-28T09:00:00.000Z",
          "updatedAt": "2026-10-28T09:00:00.000Z",
          "definitions": [
            {
              "id": "definition-1",
              "anchorDate": "2026-10-01",
              "fromDate": "2026-10-01",
              "throughDate": null,
              "rule": {"kind": "monthlyDates", "interval": 1, "days": ["last"]},
              "template": {
                "title": "Месячное дело",
                "description": "",
                "estimateMinutes": 30,
                "isImportant": false,
                "isUrgent": false,
                "reminders": {"enabled": false, "offsetsMinutes": []}
              },
              "slot": {
                "kind": "timed",
                "startTime": "09:00",
                "timeZone": "Europe/Moscow",
                "durationMinutes": 30,
                "fold": "earlier",
                "gap": "skip"
              }
            }
          ]
        },
        "snapshot": {
          "schemaVersion": 2,
          "id": "series-1",
          "revision": 2,
          "createdAt": "2026-10-28T09:00:00.000Z",
          "updatedAt": "2026-10-29T09:00:00.000Z",
          "definitions": [
            {
              "id": "definition-1",
              "anchorDate": "2026-10-01",
              "fromDate": "2026-10-01",
              "throughDate": null,
              "rule": {"kind": "monthlyDates", "interval": 1, "days": ["last"]},
              "template": {
                "title": "Месячное дело",
                "description": "",
                "estimateMinutes": 30,
                "isImportant": false,
                "isUrgent": false,
                "reminders": {"enabled": false, "offsetsMinutes": []}
              },
              "slot": {
                "kind": "timed",
                "startTime": "10:00",
                "timeZone": "Europe/Moscow",
                "durationMinutes": 30,
                "fold": "earlier",
                "gap": "skip"
              }
            }
          ]
        }
      }
    }
  ],
  "approvals": []
}
```

### Прочитать созданное дело через pull v4

Ниже — полная страница после создания `task-1` первым коммитом пустого аккаунта, без последующих изменений. Запрос — `{ "protocolVersion": 4, "cursor": null, "limit": 20 }`. `generation`, `committedAt` и подписанный `checkpoint` выдаёт сервер; строки с угловыми скобками обозначают непрозрачный токен, их нельзя отправлять как настоящий курсор.

```json
{
  "protocolVersion": 4,
  "generation": "42d8ec16-f924-4295-bef9-e33a3951f07f",
  "changes": [
    {
      "sequence": "1",
      "operationId": "00000000-0000-4000-8000-000000000001",
      "committedAt": "2026-10-28T09:00:01.000Z",
      "writes": [
        {
          "kind": "task",
          "id": "task-1",
          "serverVersion": "1",
          "value": {
            "schemaVersion": 7,
            "id": "task-1",
            "title": "Купить продукты",
            "description": "Список",
            "estimateMinutes": 30,
            "isImportant": true,
            "isUrgent": false,
            "deadlineDate": null,
            "schedule": {
              "kind": "day",
              "date": "2026-10-28"
            },
            "recurrence": null,
            "status": "active",
            "completedAt": null,
            "cancelledAt": null,
            "revision": 1,
            "historyComplete": true,
            "createdAt": "2026-10-28T09:00:00.000Z",
            "updatedAt": "2026-10-28T09:00:00.000Z",
            "reminders": {
              "enabled": false,
              "offsetsMinutes": []
            }
          }
        }
      ],
      "history": [
        {
          "kind": "task",
          "value": {
            "schemaVersion": 8,
            "id": "event-1",
            "taskId": "task-1",
            "revision": 1,
            "occurredAt": "2026-10-28T09:00:00.000Z",
            "type": "created",
            "snapshot": {
              "title": "Купить продукты",
              "description": "Список",
              "estimateMinutes": 30,
              "isImportant": true,
              "isUrgent": false,
              "deadlineDate": null,
              "schedule": {
                "kind": "day",
                "date": "2026-10-28"
              },
              "status": "active",
              "completedAt": null,
              "cancelledAt": null,
              "reminders": {
                "enabled": false,
                "offsetsMinutes": []
              }
            }
          }
        }
      ]
    }
  ],
  "nextPageToken": null,
  "checkpoint": "<opaque-checkpoint>"
}
```

При наличии продолжения `nextPageToken` содержит токен следующей страницы, а `checkpoint` равен `null`. Следующий запрос использует `pageToken`; сохранённый checkpoint берётся только из последней страницы вместе с применёнными изменениями. Пустая конечная страница также содержит пригодный checkpoint. В push v8 массив `approvals` обязателен и может быть пустым; в коммите pull поле `approvals` присутствует только при непустом наборе согласий.

<details>
<summary>Архив примеров для чтения старых пакетов v7/v3</summary>

## Исторические JSON-примеры v7/v3

Следующие четыре раздела иллюстрируют сохранённые прежние форматы, а не стартовый шаблон нового клиента. Payload и история намеренно оставлены прежних версий. Они допустимы только в пределах совместимости; ими нельзя перезаписывать новые сущности. Для нового клиента обязательны текущие push v8 / pull v4 и нормализованные модели WAY-019; см. раздел «Версии и атомарность». Это не инструкция по понижению протокола.

### Создание обычного дела

На пустом аккаунте сначала выполнить pull v3. В примерах заменить `<generation from pull v3>` настоящим UUID из ответа, не генерировать его на клиенте:

```json
{
  "protocolVersion": 7,
  "approvals": [],
  "generation": "<generation from pull v3>",
  "operationId": "00000000-0000-4000-8000-000000000001",
  "writes": [{"kind":"task","id":"task-1","baseVersion":null,"value":{
    "schemaVersion":6,"id":"task-1","title":"Купить продукты","description":"Список",
    "estimateMinutes":30,"isImportant":true,"isUrgent":false,"deadlineDate":null,
    "schedule":{"kind":"day","date":"2026-10-28"},"recurrence":null,
    "status":"active","completedAt":null,"cancelledAt":null,"revision":1,"historyComplete":true,
    "createdAt":"2026-10-28T09:00:00.000Z","updatedAt":"2026-10-28T09:00:00.000Z"
  }}],
  "guards": [],
  "history": [{"kind":"task","value":{
    "schemaVersion":4,"id":"event-1","taskId":"task-1","revision":1,
    "occurredAt":"2026-10-28T09:00:00.000Z","type":"created","snapshot":{
      "title":"Купить продукты","description":"Список","estimateMinutes":30,"isImportant":true,
      "isUrgent":false,"deadlineDate":null,"schedule":{"kind":"day","date":"2026-10-28"},
      "status":"active","completedAt":null,"cancelledAt":null
    }
  }}]
}
```

Ответ 200:

```json
{"protocolVersion":1,"operationId":"00000000-0000-4000-8000-000000000001","status":"accepted","sequence":"1","versions":[{"kind":"task","id":"task-1","serverVersion":"1"}]}
```

### Изменение и повтор

Следующий запрос того же аккаунта:

```json
{
  "protocolVersion":7,"approvals":[],"generation":"<generation from pull v3>","operationId":"00000000-0000-4000-8000-000000000002",
  "writes":[{"kind":"task","id":"task-1","baseVersion":"1","value":{
    "schemaVersion":6,"id":"task-1","title":"Купить продукты на неделю","description":"Список",
    "estimateMinutes":30,"isImportant":true,"isUrgent":false,"deadlineDate":null,
    "schedule":{"kind":"day","date":"2026-10-28"},"recurrence":null,
    "status":"active","completedAt":null,"cancelledAt":null,"revision":2,"historyComplete":true,
    "createdAt":"2026-10-28T09:00:00.000Z","updatedAt":"2026-10-28T09:10:00.000Z"
  }}],"guards":[],"history":[{"kind":"task","value":{
    "schemaVersion":6,"id":"event-2","taskId":"task-1","revision":2,
    "occurredAt":"2026-10-28T09:10:00.000Z","type":"updated",
    "changes":[{"field":"title","before":"Купить продукты","after":"Купить продукты на неделю"}]
  }}]
}
```

Ответ 200 содержит sequence `"2"` и serverVersion `"2"`. Повтор любого из этих запросов с тем же operationId и содержимым возвращает его прежний результат, включая после нового входа и перезапуска API. Порядок ключей JSON не важен; порядок массивов и baseVersion — часть fingerprint. Изменённый запрос со старой operationId даёт OPERATION_ID_REUSED.

Если после изменения повторить первый пакет с **новым** operationId, создание занятого task-1 даст 409. Пример тела:

```json
{"error":{"code":"SYNC_VERSION_CONFLICT","message":"Данные изменены на другом устройстве","requestId":"diagnostic-request-id","operationId":"00000000-0000-4000-8000-000000000003","conflicts":[{"kind":"task","id":"task-1","expectedVersion":null,"actualVersion":"2"}]}}
```

Версионный/исторический/экземплярный конфликт имеет durable-квитанцию без изменения дневника и без нового sequence. Повтор конфликтного ID возвращает исходный отказ; после решения нужен новый ID и актуальные основания. requestId формируется для каждого HTTP-запроса и не входит в fingerprint/сохранённый результат. Актуальное состояние получают через pull. Sequence из успешного push не позволяет пропустить непрочитанные изменения.

### Серия с перенесённым исключением: пакет из двух объектов

Пример для того же аккаунта после предыдущих успешных операций. Дело стоит первым в массиве, новая серия вторым: порядок не разрывает транзакцию. История Task v5 хранит отдельные снимки до/после. Номинальная дата — 31 октября, фактическое время перенесено на 2 ноября.

```json
{
  "protocolVersion":7,"approvals":[],"generation":"<generation from pull v3>","operationId":"00000000-0000-4000-8000-000000000004",
  "writes":[
    {"kind":"task","id":"exception-1","baseVersion":null,"value":{
      "schemaVersion":6,"id":"exception-1","title":"Месячное дело","description":"",
      "estimateMinutes":30,"isImportant":false,"isUrgent":false,"deadlineDate":null,
      "schedule":{"kind":"timed","startAt":"2026-11-02T06:00:00.000Z","endAt":"2026-11-02T06:30:00.000Z","timeZone":"Europe/Moscow"},
      "recurrence":{"seriesId":"series-1","nominalDate":"2026-10-31","key":"[\"series-1\",\"2026-10-31\"]","definitionId":"definition-1"},
      "status":"active","completedAt":null,"cancelledAt":null,"revision":1,"historyComplete":true,
      "createdAt":"2026-10-28T09:00:00.000Z","updatedAt":"2026-10-28T09:00:00.000Z"
    }},
    {"kind":"series","id":"series-1","baseVersion":null,"value":{
      "schemaVersion":1,"id":"series-1","revision":1,"createdAt":"2026-10-28T09:00:00.000Z","updatedAt":"2026-10-28T09:00:00.000Z",
      "definitions":[{"id":"definition-1","anchorDate":"2026-10-01","fromDate":"2026-10-01","throughDate":null,
        "rule":{"kind":"monthlyDates","interval":1,"days":["last"]},
        "template":{"title":"Месячное дело","description":"","estimateMinutes":30,"isImportant":false,"isUrgent":false},
        "slot":{"kind":"timed","startTime":"09:00","timeZone":"Europe/Moscow","durationMinutes":30,"fold":"earlier","gap":"skip"}}]
    }}
  ],"guards":[],"history":[
    {"kind":"series","value":{
      "schemaVersion":1,"id":"series-event-1","seriesId":"series-1","revision":1,"occurredAt":"2026-10-28T09:00:00.000Z","type":"created","requestId":"local-series-create",
      "snapshot":{"schemaVersion":1,"id":"series-1","revision":1,"createdAt":"2026-10-28T09:00:00.000Z","updatedAt":"2026-10-28T09:00:00.000Z",
        "definitions":[{"id":"definition-1","anchorDate":"2026-10-01","fromDate":"2026-10-01","throughDate":null,
          "rule":{"kind":"monthlyDates","interval":1,"days":["last"]},
          "template":{"title":"Месячное дело","description":"","estimateMinutes":30,"isImportant":false,"isUrgent":false},
          "slot":{"kind":"timed","startTime":"09:00","timeZone":"Europe/Moscow","durationMinutes":30,"fold":"earlier","gap":"skip"}}]}
    }},
    {"kind":"task","value":{
      "schemaVersion":5,"id":"exception-event-1","taskId":"exception-1","revision":1,"occurredAt":"2026-10-28T09:00:00.000Z","type":"created","action":"update","requestId":"local-exception-update",
      "source":{"seriesId":"series-1","nominalDate":"2026-10-31","key":"[\"series-1\",\"2026-10-31\"]","definitionId":"definition-1"},
      "before":{"title":"Месячное дело","description":"","estimateMinutes":30,"isImportant":false,"isUrgent":false,"deadlineDate":null,"schedule":{"kind":"timed","startAt":"2026-10-31T06:00:00.000Z","endAt":"2026-10-31T06:30:00.000Z","timeZone":"Europe/Moscow"},"status":"active","completedAt":null,"cancelledAt":null},
      "snapshot":{"title":"Месячное дело","description":"","estimateMinutes":30,"isImportant":false,"isUrgent":false,"deadlineDate":null,"schedule":{"kind":"timed","startAt":"2026-11-02T06:00:00.000Z","endAt":"2026-11-02T06:30:00.000Z","timeZone":"Europe/Moscow"},"status":"active","completedAt":null,"cancelledAt":null}
    }}
  ]
}
```

Ответ 200: sequence `"3"`, versions exception-1/series-1 по `"1"`. Для последующей правки только исключения нужны его актуальная baseVersion и `guards:[{"kind":"series","id":"series-1","baseVersion":"1"}]`. Другая Task с той же парой seriesId/nominalDate даёт SYNC_OCCURRENCE_CONFLICT с existingTaskId. Изменение версии guard даёт SYNC_VERSION_CONFLICT. Пересечение расписаний разных дел допускается; автоматического переноса нет.

### Pull и постраничное начало — прежний v3

```json
{"protocolVersion":3,"cursor":null,"limit":1}
```

Если выполнено только первое создание, полный ответ одной страницы имеет вид:

```json
{
  "protocolVersion":3,"generation":"<server generation UUID>","changes":[{
    "sequence":"1","operationId":"00000000-0000-4000-8000-000000000001","committedAt":"2026-10-28T09:00:01.000Z",
    "writes":[{"kind":"task","id":"task-1","serverVersion":"1","value":{
      "schemaVersion":6,"id":"task-1","title":"Купить продукты","description":"Список","estimateMinutes":30,"isImportant":true,"isUrgent":false,"deadlineDate":null,
      "schedule":{"kind":"day","date":"2026-10-28"},"recurrence":null,"status":"active","completedAt":null,"cancelledAt":null,
      "revision":1,"historyComplete":true,"createdAt":"2026-10-28T09:00:00.000Z","updatedAt":"2026-10-28T09:00:00.000Z"
    }}],"history":[{"kind":"task","value":{
      "schemaVersion":4,"id":"event-1","taskId":"task-1","revision":1,"occurredAt":"2026-10-28T09:00:00.000Z","type":"created",
      "snapshot":{"title":"Купить продукты","description":"Список","estimateMinutes":30,"isImportant":true,"isUrgent":false,"deadlineDate":null,"schedule":{"kind":"day","date":"2026-10-28"},"status":"active","completedAt":null,"cancelledAt":null}
    }}]
  }],"nextPageToken":null,"checkpoint":"<opaque-checkpoint>"
}
```

committedAt устанавливает сервер; приведённое время иллюстративное. Все `<opaque-...>` здесь — обозначения: использовать фактическую непрозрачную строку ответа, не отправлять эти обозначения буквально.

Если до начала чтения уже сделано и второе изменение, первая страница имеет **тот же коммит 1**, но `nextPageToken:"<opaque-page-token>"`, `checkpoint:null`. Следующая страница запрашивается так:

```json
{"protocolVersion":3,"pageToken":"<actual nextPageToken from previous response>","limit":1}
```

Полный ответ второй страницы для двух операций:

```json
{
  "protocolVersion":3,"generation":"<server generation UUID>","changes":[{
    "sequence":"2","operationId":"00000000-0000-4000-8000-000000000002","committedAt":"2026-10-28T09:10:01.000Z",
    "writes":[{"kind":"task","id":"task-1","serverVersion":"2","value":{
      "schemaVersion":6,"id":"task-1","title":"Купить продукты на неделю","description":"Список","estimateMinutes":30,"isImportant":true,"isUrgent":false,"deadlineDate":null,
      "schedule":{"kind":"day","date":"2026-10-28"},"recurrence":null,"status":"active","completedAt":null,"cancelledAt":null,
      "revision":2,"historyComplete":true,"createdAt":"2026-10-28T09:00:00.000Z","updatedAt":"2026-10-28T09:10:00.000Z"
    }}],"history":[{"kind":"task","value":{
      "schemaVersion":6,"id":"event-2","taskId":"task-1","revision":2,"occurredAt":"2026-10-28T09:10:00.000Z","type":"updated",
      "changes":[{"field":"title","before":"Купить продукты","after":"Купить продукты на неделю"}]
    }}]
  }],"nextPageToken":null,"checkpoint":"<opaque-checkpoint-at-2>"
}
```

Изменения, принятые после начала прохода, не меняют эти страницы. Следующий проход:

```json
{"protocolVersion":3,"cursor":"<actual checkpoint from finished pass>","limit":20}
```

Пустой результат — `changes:[]`, nextPageToken=null, пригодный checkpoint. Пока есть страницы, checkpoint не выдаётся. Передвигать курсор только после сохранения полученных коммитов; не очищать очередь неподтверждённых действий при ошибке/повторном начале. Клиентское применение реализовано в WAY-015/016 и описано в [CLIENT-SYNC](architecture/CLIENT-SYNC.md); JSON выше сохраняет историческую версию примера.

</details>

Первая загрузка проигрывает журнал с нуля до фиксированного throughSequence и восстанавливает согласованный снимок. Следующий проход продолжает с его checkpoint. Нет долгоживущей PostgreSQL-транзакции между страницами. Токен подписан HMAC-SHA256 с контекстом `way-sync-cursor-v1`, связан с protocol/account/stream/позициями. Он не содержит дела/email. Подмена/чужой токен/будущая позиция → INVALID_SYNC_CURSOR; иной streamId или разрыв доступного журнала → SYNC_RESET_REQUIRED. Смена AUTH_SECRET ломает подпись и требует начального чтения, не удаления местных данных. Новая сессия того же аккаунта сохраняет пригодность курсора. Таймеров истечения/сокращения журнала пока нет.

## Лимиты, транзакции и ошибки

Push: 1 МиБ UTF-8 JSON, до 200 writes, 200 guards, 200 approvals и 2000 событий. Нулевое число writes разрешено в v7/v8 при непустом approvals. Pull: limit 1–100 целых коммитов, по умолчанию 20; ответ до 2 МиБ, запрос до 4096 байт. Коммиты не разрываются. Перед записью проверяется, что один коммит с метаданными можно выдать. Автоматического усечения или дробления локальной атомарной операции нет.

Потоки/состояния/журнал/история/квитанции находятся в пяти таблицах `sync_*`. Строка потока блокируется FOR UPDATE, затем строка сессии FOR SHARE; отзыв сессий не блокирует поток в обратном порядке. Срок проверяется по clock_timestamp после ожидания и перед COMMIT. Номера назначаются под блокировкой, поэтому поздний COMMIT с меньшим sequence не теряется за курсором.

lock_timeout — 1 с, statement_timeout — 1,5 с, idle transaction — 5 с, HTTP-сигнал — 12 с. Отказ до COMMIT откатывается. Отмена/потеря подтверждения после отправки COMMIT не изображает откат: сервер возвращает инфраструктурную ошибку, повреждённое соединение удаляется, бизнес-компенсация не выполняется. В обычном обмене клиент после обрыва или временного отказа сначала читает изменения и может повторить точный замороженный push v6/v7/v8, если поколение не изменилось. При восстановлении, конфликте, старом пакете или подготовке ручного разбора применяются receipt/settle по правилам раздела «Совместимость и повтор после обрыва»; подготовка разбора сама push не выполняет. Временная ошибка не закрепляется квитанцией навсегда; её отсутствие оставляет исход неизвестным.

Формат ошибок — `{error:{code,message,requestId}}`; квитанции 409 дополнительно содержат operationId и, если применимо, conflicts. Действия клиента при отказе приведены в таблице ниже. Содержимое чужого аккаунта, SQL и stack trace не выдаются. Логи — только шаблон маршрута, requestId, статус/код, длительность, признак неопределённого COMMIT. Тексты дел/история/credentials/курсоры не логируются.

Журнал, квитанции, история и выполненные/отменённые дела в этом этапе автоматически не удаляются. Это ограничение текущего выпуска; сроки хранения и порядок удаления нужно согласовать до внешнего пилота. Серверный успех не означает пользовательского подтверждения пересечения. Перенос обычных дел гостя и выбор версии при конфликте входят в выпущенный клиент. Полный перенос дел с частями разрабатывается отдельно. [Разбор на клиенте](architecture/CLIENT-SYNC.md).

| HTTP | Код | Действие клиента |
| --- | --- | --- |
| 400 | `INVALID_REQUEST`, `UNSUPPORTED_SYNC_VERSION`, `UNSUPPORTED_ENTITY_VERSION` | Проверить форму пакета и совместимость версий. Очередь сохранить. |
| 400 | `INVALID_SYNC_CURSOR` | Проверить позицию чтения и выполнить начальную сверку с сохранением локальных правок. |
| 401 / 403 | `UNAUTHENTICATED` / `ORIGIN_NOT_ALLOWED` | Восстановить сессию либо исправить условия доступа разрешённого клиента. |
| 409 | `SYNC_VERSION_CONFLICT`, `SYNC_OCCURRENCE_CONFLICT`, `SYNC_HISTORY_CONFLICT` | Сохранить обе версии, получить актуальное состояние и разобрать конфликт. |
| 409 | `OPERATION_ID_REUSED` | Сверить ID и неизменность ранее подготовленного пакета. |
| 409 | `SYNC_RESET_REQUIRED`, `SYNC_GENERATION_CHANGED`, `SYNC_RECEIPT_UNKNOWN` | Перейти к сверке журнала и квитанций. Неизвестный исход требует подтверждения. |
| 409 | `SYNC_REVIEW_REQUIRED` | Операция остановлена до записи. Для settle этот исход также возвращается внутри `result` успешного HTTP-ответа. |
| 404 | `NOT_FOUND` | Проверить маршрут; не удалять локальную очередь из-за недоступного endpoint. |
| 408 | `REQUEST_TIMEOUT` | Исход записи может быть неизвестен. Сохранить очередь и сверить исход по правилам повтора текущего поколения и receipt/settle, описанным выше. |
| 413 | `SYNC_OPERATION_TOO_LARGE`, `PAYLOAD_TOO_LARGE` | Проверить предел операции или тела запроса. Для push превышение тела отображается как `SYNC_OPERATION_TOO_LARGE`; сохранить все исходные записи. |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | Передать JSON с поддерживаемым `Content-Type`. |
| 500 | `INTERNAL_ERROR` | Сохранить очередь и `requestId`; при неизвестном исходе действовать по правилам повтора текущего поколения и receipt/settle, описанным выше. |
| 503 | `SYNC_BUSY`, `DATABASE_UNAVAILABLE`, `SERVICE_UNAVAILABLE`, `SYNC_RESTORE_UNAVAILABLE` | Сохранить очередь, при временном отказе повторить по правилам прежней операции. После восстановления сверить поколение. |
| 503 | `MIGRATIONS_REQUIRED`, `SCHEMA_INCOMPATIBLE` | Требуется вмешательство оператора: привести API и схему к совместимому выпуску. Переподготовка клиентского пакета это не исправляет. |

Таблица охватывает ошибки маршрутов обмена и общие отказы API; ошибки отправки кода и парольного входа описаны в [контракте авторизации](API-AUTH.md). `receipt` и `settle` могут вернуть HTTP 200 с сохранённым `result.status:409`: транспортный успех не равен применению операции.

## Разрабатываемый обмен частями

WAY-046 расширяет модель обмена частями личного дела в отдельной ветке. Этот документ описывает текущий push v8/pull v4; готовность следующего контракта и ограничения независимой проверки — в [STATUS](STATUS.md).

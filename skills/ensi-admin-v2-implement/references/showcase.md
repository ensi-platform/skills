# Витрина кейсов: эталоны и шаблоны

Открой этот файл до пункта 4 «Порядок работы» в `ensi-admin-v2-implement`, когда в плане есть список или карточка. Если кейс плана есть в таблице, возьми шаблон и сверься с эталоном. Не пиши с нуля то, что уже собрано.

Витрина без гейта и вне меню. Оглавление — на `/` и `/showcase`; кейсы — под `/showcase/list/…` и `/showcase/card/…`. Каждый кейс — отдельный маршрут: список `/showcase/list/<вариант>`, карточка `/showcase/card/<кейс>/1` (создание — `/showcase/card/<кейс>/create`). Состояния включает `?scenario=slow|forbidden|readonly|field-rights|load-error|save-error`, справочник — `?dictionary=error`. Старая страница `/dev/ui` (`src/pages/template-record`, `src/pages/template-records`) остаётся полным кейсом «всё в одном» и обновляется отдельно.

## Таблица: кейс → маршрут → код → шаблон

Шаблоны лежат в `../assets/templates/<шаблон>/`. Карточке всегда нужен `card-model`: форма, права, сохранение, конфиг карточки и их тесты.

| Кейс                                                  | Маршрут                         | Код                                    | Шаблон                           |
| ----------------------------------------------------- | ------------------------------- | -------------------------------------- | -------------------------------- |
| Список: «Создать» в шапке, «Изменить» в меню строки   | `/showcase/list/basic`          | `src/pages/showcase-list-basic`        | `list-basic`                     |
| Список только для чтения                              | `/showcase/list/readonly`       | `src/pages/showcase-list-readonly`     | `list-readonly`                  |
| Вторичная кнопка рядом с «Создать»                    | `/showcase/list/secondary`      | `src/pages/showcase-list-secondary`    | `list-secondary`                 |
| Создание в модалке                                    | `/showcase/list/modal-create`   | `src/pages/showcase-list-modal-create` | `list-modal-create`              |
| Несколько действий в шапке                            | `/showcase/list/multi`          | `src/pages/showcase-list-multi`        | `list-multi`                     |
| Массовые действия                                     | `/showcase/list/bulk`           | `src/pages/showcase-list-bulk`         | `list-bulk`                      |
| Экспорт CSV                                           | `/showcase/list/export`         | `src/pages/showcase-list-export`       | `list-export`                    |
| Список с кнопкой «Назад»                              | `/showcase/list/back`           | `src/pages/showcase-list-back`         | `list-back`                      |
| Карточка: одна панель полей (ступень 2)               | `/showcase/card/single/1`       | `src/pages/showcase-single`            | `card-single`, `card-model`      |
| Карточка только для чтения                            | `/showcase/card/readonly/1`     | `src/pages/showcase-single`            | `card-single`, `card-model`      |
| Права на поля                                         | `/showcase/card/field-rights/1` | `src/pages/showcase-single`            | `card-single`, `card-model`      |
| Состояния: загрузка, 404, ошибка, нет прав            | `/showcase/card/states/1`       | `src/pages/showcase-single`            | `card-single`, `card-model`      |
| Две группы и линия (ступень 3)                        | `/showcase/card/groups/1`       | `src/pages/showcase-groups`            | `card-groups`, `card-model`      |
| Пять групп без `SectionMenu` (D-33)                   | `/showcase/card/groups-many/1`  | `src/pages/showcase-groups`            | `card-groups-many`, `card-model` |
| `SectionMenu`, зависимые поля, справочник (ступень 4) | `/showcase/card/sections/1`     | `src/pages/showcase-sections`          | `card-sections`, `card-model`    |
| Вкладки, массив формы, таблица на чтение (ступень 5)  | `/showcase/card/tabs/1`         | `src/pages/showcase-tabs`              | `card-tabs`, `card-model`        |
| Частичное сохранение в два запроса                    | `/showcase/card/partial/1`      | `src/pages/showcase-partial`           | `card-partial`, `card-model`     |
| Действия в диалогах: форма и подтверждение            | `/showcase/card/dialogs/1`      | `src/pages/showcase-dialogs`           | `card-dialogs`, `card-model`     |
| Связанные товары и пикер                              | `/showcase/card/linked/1`       | `src/pages/showcase-linked`            | `card-linked`, `card-model`      |
| Всё сразу                                             | `/showcase/card/full/1`         | `src/pages/showcase-full`              | `card-full`, `card-model`        |

Строки «только для чтения», «права на поля» и «состояния» используют тот же слайс `src/pages/showcase-single`: отличается сценарий, а не код страницы. В боевой странице эти режимы даёт `use__Entity__DetailAccess` из `card-model`. Тесты швов этого файла: права — `card-model/model/__entity__-access`, форма — `__entity__-form`, тело patch — `save-__entity__`, конфиг карточки — `build-detail-config`, зависимые поля — `card-sections/model/kind-binding`, частичное сохранение — `card-partial/model/save-partial`.

Эталон в коде есть и для «Также»: вкладки и «всё сразу» повторяет `src/pages/template-record`; списки с параметрами и массовыми действиями — `src/pages/template-records`.

## Как брать шаблон

1. Найди кейс в таблице. Карточка берёт два каталога: `card-<кейс>` и `card-model`; список — один.
2. Скопируй файлы в `src/pages/<slice>/` без суффикса `.tmpl`. Подставь плейсхолдеры в именах файлов и в тексте: `__Entity__` (PascalCase), `__entity__` (kebab или camelCase по месту), `__entities__` (путь в `CARD_PATH` и `LIST_PATH`), `__ENTITY__`.
3. Удали первые строки-заголовок («Эталон в коде», «Плейсхолдеры») в каждом файле. В `messages/*.json.tmpl` удали ключ `_reference` и перенеси остальное в `messages/<ns>/{ru,en}.json`.
4. Замени демо-поля (`name`, `code`, `kind`, `amount`, `description`, `items`) полями плана. Вместе с ними поменяй форму, права, тесты швов и подписи.
5. Сущность не копируется: контракт ниже реализуй в `src/entities/<entity>/api` поверх `@shared/api`. Контракт — это то, что шаблоны импортируют из `@entities/__entity__`.
6. Маршрут и меню — по [wiring.md](wiring.md).

## Контракт сущности для шаблонов

Имена после подстановки `__Entity__`. Список взят из `src/entities/showcase/index.ts`.

- Типы: `I__Entity__Record`, `I__Entity__Item`, `I__Entity__Product`, `T__Entity__Write`.
- Запросы: `use__Entity__Detail({ id, enabled })`, `__entity__Keys.detail`, `use__Entity__Kinds()` (справочник: `options`, `error`, `retrying`, `retry`), `use__Entity__Meta({ enabled })`, `use__Entity__Access(rights)`, `search__Entity__Records`.
- Связанные товары: `use__Entity__ProductsMeta`, `search__Entity__Products`, `link__Entity__Products`, `unlink__Entity__Products`.
- Мутации: `create__Entity__Record(body)` возвращает `{ data: { id } }`; `patch__Entity__Record(id, body)`, `patch__Entity__Records(ids, body)`, `delete__Entity__Record(id)`, `delete__Entity__Records(ids)`, `export__Entity__Records(ids?)`.

## Что с витрины не копировать

Слайс `src/entities/showcase` — стенд для витрины: локальное хранилище, `?scenario=`, `useScenarioQuery`, `runScenarioSave`, `useShowcaseScenario`, мета с литералом полей. Всё это в боевую страницу не переносится: шаблоны уже заменили его на права из матрицы, мету с бэка и запросы сущности. Хаб `src/pages/showcase` и маршруты `src/app/_app/showcase` — только для витрины.

## Проба и дрейф

Шаблон — статическая копия кода витрины. Генератора и проверки в CI нет, поэтому шаблон может разойтись с эталоном. Меняешь витрину — обнови шаблон тем же коммитом и повтори пробу: на копии репозитория подставь в шаблоны вымышленное имя (`brand` занято сущностью `src/entities/brand`), положи заглушку сущности по контракту и прогони `tsc`, `eslint`, `prettier`, `stylelint`, `vitest`; копию удали. Расхождение без пробы — замечание «Повтор» в ревью.

## Зависит от незакоммиченного

Кейсы `linked` и `full` и алерт справочника в `sections` используют слайс `src/widgets/linked-products` и блок `src/shared/ui/LoadErrorAlert`. Шаблоны `card-linked`, `card-full`, `card-sections` ссылаются на те же файлы. Закоммить их вместе с витриной.

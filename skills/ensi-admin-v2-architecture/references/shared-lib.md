# Готовые хелперы shared

Перед тем как писать утилиту, проверь, нет ли её здесь. Импорт — из `@shared/lib` и `@shared/api` (публичные `index.ts`). Глубже `index.ts` не импортируй.

## lib/access — матрица прав

```ts
import { canEditField, defineAccessMatrix, getDetailAccess, useAccess } from '@shared/lib';
```

- `defineAccessMatrix({ LIST: {...}, ID: {...} })` — матрица: ключ → числовой код права. Коды берутся из enum клиента (`UnitsAdminUserRoleRightsAccessEnum` из `@shared/api` — один enum на все права). Действия: `view`, `edit`, `delete`, `create`, `all`. Вложенные секции (`ACTIVE`, `PASSWORD`, `ROLES`) — права на отдельные поля.
- `useAccess(matrix, rights)` — превращает матрицу в булевы значения той же формы. `rights` — `user.data?.data.rights_access`.
- `use*Access(rights)` в сущности только считает матрицу и не вызывает `useCurrentUser`. Страница берёт текущего пользователя из `@entities/user` и передаёт `rights_access`. Пока этот запрос идёт, страницу не рисует оболочка (`src/app/_app.tsx`). `user.isLoading` в `isLoading` списка и карточки не передают. Копию `useCurrentUser` в другую сущность не заводят.
- `getDetailAccess(access.ID, isCreation)` → `{ canView, canEdit, canDelete }`: на создании смотрит `create`, иначе `view`/`edit`; `canDelete` только на существующей записи.
- `canEditField(baseCanEdit, access.ID.FIELD)` → можно ли править поле: карточку можно править или есть отдельное право на поле.
- Типы из `@shared/lib`: `IMetaCrudAccess { LIST, ID }`, `IDetailAccess`. Тип ветки `LIST`/`ID` (`IListCrudAccess`) объявлен в `src/shared/lib/access/index.ts`, но из `@shared/lib` не экспортируется: снаружи пиши `IMetaCrudAccess['LIST']`.

Матрицу объявляет сущность (`entities/<e>/model/hooks/use<E>Access.ts`), права карточки собирает хук страницы.

## lib/diff — разница значений для PATCH

```ts
import { type TFieldModel, apply, diff } from '@shared/lib';
```

- `diff(before, after)` → только изменённые ключи (вложенные объекты сравниваются по ключам, массивы целиком).
- `apply(source, fields, values)` → превращает изменения в тело запроса по модели полей `TFieldModel`: `false` — убрать ключ; функция `(value, values) => x` — преобразовать (вернула `undefined` — убрать ключ); нет правила — оставить как есть.

Пример модели: `phone: cleanPhone`, `password: v => v || undefined`, `role_id: false` (роли уходят отдельным запросом).

## lib/validation — zod-хелперы

`requiredString`, `cyrillicString`, `emailString`, `phoneString`, `passwordString(messages, required)`, `requiredArray(itemSchema, message)`, `requiredNumber(message)` — `number | null`, `null` не проходит. Сообщения передаются снаружи из `m['constants.errorMessages.*']()` — схема сама не переводит. Версия zod — 4 (`z.email`, `ctx.issues.push`).

## lib/suggest — поиск в автокомплите

```ts
import { searchSuggest } from '@shared/lib';
```

`searchSuggest({ scope, field, search, filter, pickedFilter, option })` возвращает стабильный `IUseAutocompleteSuggest`. Вызов — один раз на уровне модуля, не в рендере. `scope` — корень ключей сущности (`discountKeys.all`), строку ключа фабрика не принимает. Имя поля — страница. Поиск, фильтр и подпись опции — сущность. Фабрика сама делает offset на 20, два запроса (поиск и выбранный id), склейку опций и `hasMore`. Контракт ключей и кто их пишет — [placement-screen.md](placement-screen.md), раздел «Ресурс API и ключи запросов». Образец — `src/entities/discount` и `src/pages/promocode/model/hooks/useDiscountSuggest.ts`.

## lib/форматирование

- `format-date`: `formatDay(value, withTime)` → `дд.мм.гггг [чч:мм]` (ru-RU) или `undefined`.
- `format-phone`: `formatPhone` (для отображения), `formatPhoneInput` (значение поля), `cleanPhone` (в запрос).
- `format-price`: `formatPrice(копейки)` → `1 234,5 ₽`.

## lib/form — помощники формы

- `focusField(form, name)` — фокус и скролл к полю по имени.
- `matchesField(path, pattern)` — совпадение пути ошибки с именем поля (включая вложенные `a.b`).
- `useNavigationObserver` — перехват перехода (его использует `LeaveGuard` виджета, на страницах напрямую не нужен).

Прочее: `flattenErrors` (пути ошибок формы; тип `FieldErrors` из `@ensi-platform/admin-ui/form`), `defineSlot` (компонент страницы, который рендерит слот `crud-*`; правила — `widgets-api.md`) и `slotChildren` (поиск слотов внутри виджета), `useReveal`, `useDoubleClick` (одиночный клик после паузы, двойной клик её отменяет; по умолчанию 300 мс), тема и масштаб шрифта — настройки приложения, на страницах не нужны. Локаль страницы — `m` из `@shared/lib`. Ключи лежат в `messages/<ns>/ru.json` и `messages/<ns>/en.json`. Каталог `src/shared/lib/i18n/` генерируется и в git его нет. Типы и хуки формы — из `@ensi-platform/admin-ui/form`. Пакет `react-hook-form` ловит `no-restricted-imports`.

## meta — списки по метаданным бэка

```ts
import { useMetaList, useQueryAdapter, useStorageAdapter, toMetaSearchResponse } from '@shared/lib';
```

Метаданные приходят от бэка как `GetResourceMetaResponse1Data`: `fields[]` (`code`, `name`, `list`, `type`, `sort`, `sort_key`, `filter`, `filter_key`, `filter_range_key_from/to`, `include`, `enum_info`, …), `default_list`, `default_filter`, `default_sort`, `detail_link`. По ним строятся колонки (`list: true`), фильтры (`filter != null`), сортировка (`sort`). Страница ничего из этого не описывает.

- `useMetaList({ meta, metaError, refetchMeta?, metaFetching?, search, adapters, mapMeta?, extraFilter?, defaultPerPage?, enabled? })` → `{ query, rows, total, totalPages, isLoading, isFetching, error, metaError, refetch, isRetrying, filters, table }`. `error` — ошибка меты, иначе ошибка search (только экземпляры `Error`); `metaError` — ошибка меты или `null`; `refetch`: при ошибке меты зовёт только `refetchMeta` (search запустится сам после успеха меты), иначе только search и только когда search разрешён; `isRetrying` — идёт ручной повтор (`metaFetching` или `isFetching` упавшего search). Search-query: `retry: shouldRetryQuery`. Ключ запроса `['meta-list', pathname, body]`, где `pathname` — путь **своего маршрута** из `useMatch({ strict: false })`, а не глобальный `location` (у index-маршрута со слэшем: `/settings/users/`). При переходе уходящая страница ещё смонтирована; с глобальным путём она заняла бы ключ новой страницы своим `:search`, и новая показала бы чужие строки. Префикс `['meta-list']` инвалидирует `CrudDetailPage` после сохранения. Запрос меты (`use*Meta`) своего `retry` не задаёт и не ретраится: в `QueryClient` `retry: false` (`src/router.tsx`), повтор меты — только ручной «Повторить» через `refetchMeta`. Запрос строк (`:search`) внутри `useMetaList` и детальные запросы сущностей повторяют временные ошибки через `shouldRetryQuery`.
- `shouldRetryQuery` / `queryErrorMessage` — `@shared/lib`. `shouldRetryQuery` — авто-retry до 2 раз только для сети (`TypeError` от `fetch`, `AbortError` таймаута), 5xx, 408 и 429. Ограничение: `TypeError` из бага в `queryFn` тоже повторяется. `queryErrorMessage(error, fallback)` — `error.message` или fallback.
- `allowBackgroundRefetch` / `holdBackgroundRefetch` — запрет фоновых рефетчей детальных запросов (фокус окна, восстановление сети), пока форма карточки грязная. Хук сущности передаёт `refetchOnWindowFocus: allowBackgroundRefetch, refetchOnReconnect: allowBackgroundRefetch`; удержание держит `RefetchGuard` в `CrudDetailPage`.
- `prefersReducedMotion()` — пользователь просит меньше анимации (`prefers-reduced-motion: reduce`).
- `search(body: IMetaSearchBody) => Promise<IMetaSearchResponse>` — функция сущности: вызывает сгенерированный `search<…>` и оборачивает ответ `toMetaSearchResponse(response)`. Тело: `sort[]`, `filter`, `include[]`, `pagination { type: 'offset', offset, limit }`.
- Адаптеры снимка: `useQueryAdapter()` (адрес), `useStorageAdapter(key)` (localStorage); `memoryAdapter`, `queryAdapter`, `storageAdapter` — не-хуковые варианты.
- `useQueryAdapter()` читает путь и параметры своего маршрута (`useMatch`), а пишет через `navigate({ to, search, replace: true, resetScroll: false })`. `resetScroll: false` обязателен: в роутере включён `scrollRestoration: true`, и без него роутер возвращает старый скролл таблицы после смены страницы или сортировки. Скролл таблицы сбрасывает сама таблица (`widgets-api.md`, «Режимы таблицы и скролл»).
- Ключ localStorage в хуках списков — `meta:${pathname}`, где `pathname` из глобального `useRouterState`, без слэша на конце. Так сделано намеренно: смена формы ключа сбросит сохранённые колонки и фильтры у пользователей. Писать в хранилище может только действие пользователя, поэтому уходящая страница чужой ключ не затирает. Ключ запроса и ключ хранилища берут путь из разных источников — не «выравнивай» их.
- `columns`/`filters` через `list.table` и `list.filters` (`IMetaTableState`, `IMetaFiltersState`: `apply`, `reset`, `remove`, `chips`, `visibleIds`, `setVisibleIds`).
- `formatCell`, `readRowValue`, `isEmptyFilterValue`, `filterKeys`, `formName`, `isDateField`, `isNumberField` — для виджетов `table`/`filters`.

Типы фильтров и ячеек (`text`, `number`, `date`, `bool`, `enum`, `enum-async`, `range`) разобраны в `widgets/table/ui/MetaColumnFilter/` и `widgets/filters/ui/FilterControl/`. Новый тип поля из меты — изменение виджетов, не страницы.

`isMetaSearchEnabled` (`src/shared/lib/meta/model/search-enabled.ts`) — поиск списка включён, когда есть право, адаптеры, снимок, мета и клиент. Хук `useMetaList` уже вызывает его. Со страницы функцию не дублируй. `metaListKey` — `['meta-list']`, импорт из `@shared/lib`. После массового действия инвалидируй его, сборка в [complex-page.md](../../ensi-admin-v2-implement/references/complex-page.md).

## api

- `src/shared/api/gen/**` — сгенерированный клиент. Руками не править. Перегенерация — `pnpm run open-api:generate`, только по согласию (хост бэка из `API_GEN_HOST`). Импорт операций и моделей — `@shared/api`.
- `src/shared/api/mutator.ts` и `src/shared/api/client.ts` — транспорт и сессия. Используются генератором и оболочкой.
- `src/shared/api/enum-suggest.ts` — `enumSuggest(endpoint)` для `enum-async` фильтров, тоже через `@shared/api`.

## ui

Импорт из `@shared/ui`. Сборки страницы — [complex-page.md](../../ensi-admin-v2-implement/references/complex-page.md).

- `Forbidden` — экран «нет доступа» (`title`).
- `Table`, `useSort`, `useSortedRows` — таблица без меты: колонки задаёт страница, сортировка клиентская. Шестерёнка настроек колонок — `TableSettings`, её передают в `headerUtility`. Страница кнопку не собирает. Колонки открывает `useColumnSettings`. Полосу массовых действий рисует `TableBulkActions`.
- Раскрытие строки у `Table`: `renderDetail(row)` — содержимое открытой строки (ведущая колонка `Table.Expand`, все строки сначала свёрнуты, состояние внутри таблицы), `detailLabel(row)` — обязательная подпись кнопки и области. Вложенная таблица в раскрытии — тот же `Table` с `nested` и `fill={false}`; второй уровень раскрытия пакет не поддерживает. Группировка строк — необязательный проп `groups`: у каждой группы `id`, `content` (ячейка на всю ширину) и `rows`. У `Table` пакета admin-ui своего API группировки нет. `rows` всё равно передают (плоский список) — по нему считают пустое состояние, если групп нет; если `groups` не пустой, оверлей пустой таблицы не показывают.
- `TextEditor`, `FormTextEditor` — разметка страницы. Правила — [complex-page.md](../../ensi-admin-v2-implement/references/complex-page.md), раздел «Разметка страницы».
- `DocumentTitle` — заголовок вкладки браузера (его ставят виджеты `crud-*`), `Generate` — иконка «сгенерировать».

Из `@shared/lib` ещё: `phoneMask` (маска телефона для `FormMask`), `searchSuggestKeys`, `getLocale`/`setLocale`. Внутренности списка (`useMetaSnapshot`, `useMetaTable`, `useMetaFilters`, `pinColumn` и другие `pin*`, `orderColumns`) экспортируются для виджетов `table`/`filters`; страница ими не пользуется.

`mergeKeyedSelection` живёт внутри `Table` (`src/shared/ui/Table/utils/merge-page-selection.ts`). Страница его не импортирует: она держит `Map` и передаёт проп `selection`.

Сетка полей, ряд и копирование идентификатора — примитивы пакета: `GridLayout` (`@ensi-platform/admin-ui/grid-layout`), `FlexLayout` (`@ensi-platform/admin-ui/flex-layout`), `CopyButton` (`@ensi-platform/admin-ui/copy-button`). Меню строки таблицы без меты — `useTableRowMenu` из `@ensi-platform/admin-ui/data-table`, `RowMenu` и `ContextMenu.Item` из `@ensi-platform/admin-ui/context-menu`. Отключённая кнопка с подсказкой — `ButtonHint` из `@ensi-platform/admin-ui/button-hint`. Список значений формы — `FieldList` из `@ensi-platform/admin-ui/field-list`. Локальных копий в `shared/ui` нет. Поля фильтра списка лежат в `Filters.Body`, колонки задаёт `GridLayout`.

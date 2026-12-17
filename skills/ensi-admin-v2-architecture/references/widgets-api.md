# Контракт виджетов crud-list-page и crud-detail-page

Источник — код в `src/widgets/`. Перед использованием нестандартного слота сверься с ним. Живые примеры слотов — `/showcase`, кейсы и пути в `../../ensi-admin-v2-implement/references/showcase.md`.

## CrudListPage

Импорт: `import { CrudListPage } from '@widgets/crud-list-page';`

Пропсы корня:

| Проп         | Тип                              | Смысл                                                                                                              |
| ------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `title`      | `ReactNode`                      | заголовок (`headingM`). Строка ещё пишется в `<title>` вкладки браузера                                            |
| `isLoading`  | `boolean`                        | загрузка метаданных (`meta.isLoading`)                                                                             |
| `access`     | `IMetaCrudAccess`                | `{ LIST: { view, create?, edit?, delete? }, ID: {…} }` из матрицы сущности                                         |
| `basePath`   | `string`                         | путь списка, например `/settings/users`; от него строятся `basePath/create` и `basePath/${id}`                     |
| `list`       | `ReturnType<typeof useMetaList>` | состояние списка                                                                                                   |
| `dataTestId` | `string`                         | идентификатор страницы; `${dataTestId}-filters` — id формы фильтра, `${dataTestId}-row-menu` — тест-id меню строки |
| `table`      | `FC<ICrudListTableProps>`        | `MetaTable` из `@widgets/table`                                                                                    |
| `filters`    | `FC<ICrudListFiltersProps>`      | `MetaFilters` из `@widgets/filters`                                                                                |

Слоты (дочерние элементы, ищутся по типу):

> Виджет ищет слоты по типу среди своих детей (`Actions` — среди детей `Header`, `Tabs`/`Panel` — среди детей `Body`). Слот кладут прямо или выносят в компонент страницы, объявленный через `defineSlot` из `@shared/lib`: один компонент — один файл в `ui/` страницы, в `Page.tsx` — `<CategoriesActions />`.
>
> ```tsx
> const CategoriesActions = () => (
>     <CrudListPage.Actions>
>         <CrudListPage.CreateAction>{m['common.control.make']()}</CrudListPage.CreateAction>
>     </CrudListPage.Actions>
> );
>
> export default defineSlot(CrudListPage.Actions, CategoriesActions);
> ```
>
> Виджет разворачивает такой компонент (`slotChildren`, `src/shared/lib/slots`): вызывает его как функцию от пропсов и берёт слот, который тот вернул. Поэтому компонент слота — чистая функция пропсов: без хуков и состояния. Данные и колбэки приходят пропсами из `Page.tsx`, хуки живут там или внутри содержимого панели (`<ProductGroupFields />`). Корнем он рендерит слот, указанный в `defineSlot`, или `null`; другой корень — ошибка «must render <…>». Компонент слота может собирать другие (`GroupBody` рендерит `Body` с `<GeneralPanel />` внутри), фрагменты вокруг слотов виджет тоже раскрывает. Компонент без `defineSlot` поиск не видит: карточка падает с «requires CrudDetailPage.Body», в списке пропадают действия и меню строки. Образцы — `src/pages/product-group/ui/GroupBody/index.tsx`, `src/pages/categories/ui/CategoriesActions/index.tsx`.

| Слот                       | Что внутри                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CrudListPage.Actions`     | действия шапки. Готовое: `CrudListPage.CreateAction` (ссылка на `basePath/create`, рисуется только при `access.LIST.create`)                                                                                                                                                                                                                                                                                                                                   |
| `CrudListPage.RowMenu`     | пункты меню строки. Готовое: `CrudListPage.EditAction` (открывает `basePath/:id`, неактивен без `access.ID.view`). Внутри слота страница читает строку через `useRowMenuRow` из `@widgets/crud-list-page`: `{ row, close }` (`row` может быть `undefined`, пока меню закрыто). Вне слота хук бросает ошибку. Свой пункт — `ContextMenu.Item` из `@ensi-platform/admin-ui/context-menu`. Сборка — [complex-page.md](../../ensi-admin-v2-implement/references/complex-page.md) |
| `CrudListPage.BulkActions` | дети уходят в `MetaTable` и рисуют панель, когда есть выбор. Выбор сбрасывается при смене страницы и фильтров. Внутри слота страница читает его через `useBulkSelection` из `@widgets/table`: `{ rows, clear }`. Вне слота хук бросает ошибку. Сборка — [complex-page.md](../../ensi-admin-v2-implement/references/complex-page.md)                                                                                                                                          |

Что виджет делает сам: «нет доступа» при `!access.LIST.view` (с тем же заголовком), ошибку меты/списка внутри таблицы (сообщение + «Повторить» → `list.refetch`, на время повтора спиннер и неактивная кнопка; при упавшей мете режим «Фильтры» показывает заглушку «Фильтры недоступны» с «Повторить»), кнопка «Фильтры» (открывает форму вместо таблицы), чипы применённых фильтров, настройки колонок и фильтров (`ArrangementSettings`), меню строки (правый щелчок и кнопка в строке), двойной щелчок по строке открывает карточку при `ID.view`, `aria-hidden` на скрытой панели.

Ограничения:

- Наружу из виджета отдаётся именованный `CrudListPage` со слотами и `useRowMenuRow`. `useCrudContext` не экспортируется.
- Второе главное действие в `Actions` не ставят (см. `ensi-admin-v2-design`).

Типичная сборка:

```tsx
const pathname = useRouterState({ select: state => state.location.pathname });
const user = useCurrentUser();
const access = useUsersAccess(user.data?.data.rights_access);
const meta = useUsersMeta({ enabled: access.LIST.view });
const queryAdapter = useQueryAdapter();
const storageAdapter = useStorageAdapter(`meta:${pathname}`);

const list = useMetaList({
    meta: meta.data,
    metaError: meta.error,
    refetchMeta: () => {
        meta.refetch().catch(() => undefined);
    },
    metaFetching: meta.isFetching,
    search: searchUsers,
    adapters: [queryAdapter, storageAdapter],
    enabled: access.LIST.view && meta.isSuccess,
});
```

`useMetaList` принимает также `mapMeta` (подправить метаданные), `extraFilter` (постоянный фильтр в запросе), `defaultPerPage` (по умолчанию 25), `refetchMeta` (ручной retry меты: при упавшей мете «Повторить» зовёт только его), `metaFetching` (флаг загрузки меты для прогресса повтора). Search-query ретраит временные ошибки (`shouldRetryQuery`). Подробнее — [shared-lib.md](shared-lib.md).

`MetaTable` / `Table` принимают `error`, `onRetry`, `isRetrying`. При ошибке тело таблицы — сообщение (`error.message` или `common.table.loadError`, `role="alert"`) и «Повторить» (на время повтора спиннер и неактивная кнопка). Футер (`TableFooter`) не попадает в `<table>` и в обоих режимах стоит под таблицей: во flow-режиме прилипает к низу окна, пока таблица на экране; в fill-режиме не перекрывается оверлеем пустого состояния и ошибки; utility-колонка вмещает несколько кнопок. `MetaTable` также принимает `selection` и `extraColumns` для попапа. `selection` — `{ selected, onSelectedChange }`: `selected` это `Map` id → строка, его держит вызывающий код (форма попапа). Смена страницы и фильтров этот набор не сбрасывает. Строка без `id` в `selection` не попадает. У `bulkActions` такая строка выбирается по индексу текущей страницы. `extraColumns` встают после колонок меты, ячейку рисует страница. Колонка с `pinLocked` встаёт перед метой, закреплена слева и не снимается меню шапки. При `bulkActions` наружный `selection` не используется: выбор остаётся внутренним. Каркас строк без меты — `Table` из `@shared/ui`, его подвал рисуется, только если передана пагинация. Смещения закреплённых колонок `Table` считает по дробной ширине ячейки. У `MetaTable` подвал есть всегда.

### Режимы таблицы и скролл

- `Table` принимает `fill` (по умолчанию `true`). **fill** — таблица занимает оставшуюся высоту родителя и прокручивается внутри своего контейнера, шапка и закреплённые колонки прилипают, футер прибит к низу. Оверлей пустого состояния и ошибки закрывает только тело, футер виден всегда. **flow** (`fill={false}`) — таблица растёт по содержимому, прокручивается страница, футер `sticky` у низа окна, пока таблица на экране. `MetaTable` всегда в режиме fill.
- При смене страницы, размера страницы и сортировки таблица сама прокручивает тело к началу: плавно, при `prefers-reduced-motion` — сразу. Горизонтальный скролл при сортировке сохраняется. Страница скролл не сбрасывает и `scrollTo` не вызывает.
- Чтобы роутер не вернул старую позицию, адрес списка пишется с `resetScroll: false` (`useQueryAdapter`, см. `shared-lib.md`).

## CrudDetailPage

Импорт: `import { CrudDetailPage, useDetailRoute } from '@widgets/crud-detail-page';`

Пропсы корня (`Root`):

| Проп               | Тип                                                  | Смысл                                                                                                                      |
| ------------------ | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `title`            | `ReactNode`                                          | заголовок; для создания и карточки разный. Строка ещё пишется в `<title>` вкладки браузера                                 |
| `listPath`         | `string`                                             | необязательный. «Назад», редирект после удаления и база адреса новой записи. Нет пропа — нет кнопки «Назад»                |
| `route`            | `IDetailRoute`                                       | `{ id?: number; isCreation: boolean }` из `useDetailRoute()`                                                               |
| `access`           | `IMetaCrudAccess`                                    | матрица сущности. Виджет сам считает `getDetailAccess(access.ID, route.isCreation)`                                        |
| `isLoading`        | `boolean`                                            | своя загрузка страницы, не текущий пользователь. Пока `true`, тело под `Loader`. Загрузку пользователя показывает оболочка |
| `query`            | `{ isLoading; isFetching; isError; error; refetch }` | детальный запрос (опционально). Загрузка, ошибка с «Повторить» и «не найдено» показываются виджетом                        |
| `initialValues`    | `DefaultValues<T>`                                   | **мемоизировать**: форма в режиме `enableReinitialize`                                                                     |
| `validationSchema` | zod-схема                                            | передаётся в `Form` из `admin-ui`                                                                                          |
| `canSave`          | `boolean`                                            | можно ли сохранять. По умолчанию `detail.canEdit`                                                                          |
| `readOnly`         | `boolean` \| `{ [поле]: boolean }`                   | «видно и можно скопировать» для текста и комбобоксов `Form*`. Страница передаёт один раз                                   |
| `disabled`         | `boolean` \| `{ [поле]: boolean }`                   | закрывает остальные контролы (`FormSwitch`, `FormMultiSelect`, пароль). Проп поля побеждает карту                          |
| `detailKey`        | `(id: number) => QueryKey`                           | ключ детального запроса; после сохранения инвалидируется                                                                   |
| `onSubmit`         | `(values, form) => Promise<ISaveResult \| void>`     | сохранение. У записи с id верни `{ id, message? }`. Без id в маршруте верни `void`                                         |
| `onDelete`         | `() => Promise<void>`                                | если задан, включается подтверждение удаления и `DeleteAction`                                                             |
| `deleteTitle`      | `string`                                             | заголовок подтверждения удаления. Нет пропа — ключ `common.detail.deleteTitle`                                             |
| `deleteMessage`    | `string`                                             | текст подтверждения удаления. Нет пропа — ключ `common.detail.deleteMessage`                                               |
| `children`         | слоты                                                | `Header`, `Body`, `Aside`                                                                                                  |

`useDetailRoute()` определяет создание, если `id` пуст, равен `create` или путь заканчивается на `/create`.

Что делает виджет по результатам `onSubmit`:

- успех без исключения — тост (`successCreate` на создании, `successUpdate` на карточке). `message` в результате заменяет его на тост `danger`;
- в результате есть `id` — инвалидирует `detailKey(id)`; на создании заменяет адрес на `${listPath}/${id}`;
- `void` — тост успеха есть, `detailKey` и редирект нет. Страница сама инвалидирует свой запрос;
- всегда инвалидирует `['meta-list']`;
- выбросил ошибку — тост `danger` с `error.message` или `common.detail.saveError` и пробрасывает дальше.

Удаление: на время запроса тело под `Loader`; успех — тост `successDelete` и переход на список; ошибка — тост `danger` с `error.message` или `common.detail.deleteError`. Модалка подтверждения ждёт завершения удаления (кнопки неактивны) и закрывается после ответа.

Пока `isLoading` или детальный запрос без данных, шапка остаётся, тело закрыто `Loader` (`active`). То же на сохранении и удалении: форма не размонтируется. После загрузки: нет `canView` → `Forbidden` с тем же заголовком; ошибка запроса (не 404) → `FailedView` с текстом и «Повторить» (`query.refetch`); ответ 404 → `NotFound`; пустой `id` → `NotFound`, только если в маршруте есть параметр `id` (`$id`). Страница без этого сегмента (настройки одной записи) остаётся формой. Без вкладок под шапкой рисуется та же линия, что под списком вкладок. Загрузку текущего пользователя страница сюда не передаёт. Query на карточке ретраит временные ошибки (`shouldRetryQuery`). Текст ошибки загрузки — `error.message` или `common.detail.loadError`, «Повторить» на время повтора со спиннером и неактивна. Пока форма грязная, детальный запрос не рефетчится при фокусе окна и восстановлении сети (`RefetchGuard` + `allowBackgroundRefetch` в хуке сущности).

Слоты:

| Слот                          | Назначение                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CrudDetailPage.Header`       | обёртка для редких действий; внутри `CrudDetailPage.Actions`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `CrudDetailPage.Actions`      | меню `⋯` в шапке. Пункты: `.Actions.Item` (это `ContextMenu.Item`), `.Actions.Separator`. Без дочерних меню не рисуется                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `CrudDetailPage.DeleteAction` | пункт «Удалить» (`variant="danger"`). Виден при `detail.canDelete` и заданном `onDelete`. Ставится последним. `Actions.Separator` перед ним — только когда в меню есть другие пункты. Единственный пункт идёт без разделителя                                                                                                                                                                                                                                                                                                                                                       |
| `CrudDetailPage.Body`         | тело. Обязателен. Линия между блоками в колонке — `CrudDetailPage.Body.Divider`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `CrudDetailPage.Tabs`         | `items: [{ id, label, fields? }]`, `defaultTab?`. Рисует только полосу вкладок. `fields` передавай, когда на вкладке есть поля формы; панель только с таблицей проп не получает                                                                                                                                                                                                                                                                                                                                                                                                     |
| `CrudDetailPage.Panel`        | `id` — панель вкладки. Все панели смонтированы, неактивные `hidden`. Видимая панель заполняет колонку и прокручивает контент: отступ `--aui-spacing-24` внутри скролла, полоса у границы боковой панели. Смена вкладки: новая панель выезжает снизу, прежняя уходит (`opacity` и `translateY` на `--aui-vertical-tabs-*`). При `prefers-reduced-motion` смена мгновенная                                                                                                                                                                                                            |
| `CrudDetailPage.SectionMenu`  | вертикальное меню секций внутри вкладки на `VerticalTabs`: `items: [{ id, label, fields? }]`, `defaultSection?`, `fill?`; панели — `CrudDetailPage.SectionMenu.Panel id`. Выбор в адрес не пишется. Без `fill` прокручивается правая колонка, список секций остаётся, отступ `--aui-spacing-24` внутри колонки. С `fill` колонка отдаёт высоту панели секции и её содержимому и не скроллится. Страница свою flex-колонку не собирает. Таблица в секции только `fill` (по умолчанию), иначе шапка не приклеивается                                                                  |
| `CrudDetailPage.Group`        | группа полей или раздел: `title?`, `level?` (`group` по умолчанию — `h3` `bodyL`, `section` — `h2` `headingM`), `spacing?` как у `Title`, `className?`, `children`. Сама рисует `Title` с `id` (`useId`) и ставит `section aria-labelledby` только если есть `title`. Свой `Group.Header` и свой `<section aria-label>` с дублем подписи страница не пишет                                                                                                                                                                                                                          |
| `CrudDetailPage.Body.Divider` | линия между соседними блоками в колонке тела (`Group`, `section` с полями): `hr`, без своего отступа; шаг задаёт `gap` у `FlexLayout` / `GridLayout.Item col="full"`. Ставят в раскладку родителя, не внутрь `Group`                                                                                                                                                                                                                                                                                                                                                                |
| `CrudDetailPage.Title`        | заголовок в теле карточки. `level="section"` (по умолчанию) — заголовок раздела: `h2`, `headingM`, отступ снизу `--aui-spacing-16`; `spacing={8}` — отступ 8, если сразу под ним подпись группы. `level="group"` — подпись группы полей внутри раздела: `h3`, `bodyL`, без отступа. `as="h2" \| "h3"` меняет тег, `className` добавляет класс (линия и отступ сверху у группы через линию). Свой `h2`/`h3` с `styles.title` страница не пишет. `SectionMenu` страница ставит без `div`-обёртки: корень `SectionMenu` сам заполняет высоту родителя (`flex: 1 1 0`, `min-height: 0`) |
| `CrudDetailPage.Aside`        | боковая панель. Обязательна. Дети: `.Group`, `.Item label`, `.Id id`, `.Dates createdAt updatedAt`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

Тело без вкладок: поля кладут прямо в `Body`, каркас сам оборачивает их в тот же скролл, что у панели вкладки. Форму прокручивает каркас; страница `overflow` на форму и панель не добавляет. Свой скролл остаётся у fill-таблицы и у правой колонки `SectionMenu`.

Aside: `Id` скрыт без `id`, `Dates` скрыт на создании, `Item` показывает «—» для пустого значения. Группы отделяются линией автоматически.

Ошибки и фокус: при неудачной проверке `revealFirstError` выбирает первую ошибку по порядку вкладок, открывает вкладку (`setTab`), вызывает зарегистрированные обработчики (так `SectionMenu` открывает секцию) и ставит фокус в поле. Для этого у вкладок и секций должны быть записаны `fields` — имена полей формы. Совпадение по `path === field` или `path.startsWith(field + '.')`. Число ошибок на вкладке и пункте секции считается по тем же `fields`.

Уход с несохранёнными изменениями (`LeaveGuard`) перехватывается самим виджетом: переход и закрытие вкладки браузера при `isDirty`.

Публичные экспорты виджета — именованные: `CrudDetailPage`, `useDetailRoute`, `useDetailContext`, типы `IDetailRoute`, `ISaveResult`, `IDetailContextValue`, `IAsideProps`, `IDetailTabItem`, `IBodyProps`, `IPanelProps`, `ITabsProps`.

`useDetailContext()` (внутри `CrudDetailPage`) даёт `access`, `detail`, `route`, `listPath`, `tab`, `setTab`, `requestDelete`, `registerReveal`.

Выбор вкладки пишется в search-параметр `tab` через `navigate({ search, replace: true })`.

Типичная сборка — `src/pages/user/Page.tsx`.

## PickerModal

Импорт: `import { PickerModal } from '@widgets/picker-modal';`. Модалка выбора строк из списка по мете на карточке: шапка с кнопкой «Фильтры», чипы применённых фильтров, таблица или форма фильтра, свой футер. Образец — `src/pages/product-group/ui/ProductPicker/index.tsx`, без меты с бэка — `src/pages/template-record/ui/Items/components/AddItemModal/index.tsx`.

| Проп         | Тип                                                    | Смысл                                                                                                                                                                   |
| ------------ | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `open`       | `boolean`                                              | открыта ли модалка. При закрытии виджет возвращает вид «таблица»                                                                                                        |
| `title`      | `ReactNode`                                            | заголовок                                                                                                                                                               |
| `list`       | `ReturnType<typeof useMetaList>`                       | состояние списка. Адаптер — `memoryAdapter()` в `useMemo`: выбор в пикере не пишется в адрес и в localStorage. `enabled` — только пока модалка открыта и мета загружена |
| `dataTestId` | `string`                                               | `${dataTestId}-filters` — id формы фильтра                                                                                                                              |
| `filters`    | `FC<{ filters, formId, onApplied?, onOpenSettings? }>` | `MetaFilters` из `@widgets/filters`                                                                                                                                     |
| `footer`     | `ReactNode`                                            | содержимое `Modal.Footer`: счётчик и кнопка «Добавить»                                                                                                                  |
| `children`   | `ReactNode`                                            | таблица (`MetaTable` с `selection`) — страница рисует её сама                                                                                                           |
| `onClose`    | `() => void`                                           | закрытие крестиком, фоном или `Esc`                                                                                                                                     |

Выбор держит страница (`Map` в `useState`, проп `selection` у `MetaTable`) и сбрасывает его при закрытии. Ошибку меты и «Повторить» показывает `MetaTable`, поэтому `metaError`, `refetchMeta` и `metaFetching` передают в `useMetaList` так же, как на списке.

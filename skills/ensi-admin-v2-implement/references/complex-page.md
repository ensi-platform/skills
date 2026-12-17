# Сложная страница

Открой этот файл до пунктов 5, 6, 8 и 9 плана и перед вёрсткой, если в задаче есть вкладки, таблица на карточке, массовые действия, вторая кнопка шапки, пикер, дерево, зависимые поля, файл, цвет, оценка, пароль или разметка страницы. Контракт пропсов — [widgets-api.md](../../ensi-admin-v2-architecture/references/widgets-api.md). Ступень — [layout.md](../../ensi-admin-v2-design/references/layout.md). Здесь проверки и сборки.

Готово: в плане у каждого такого блока есть ответ проверки и путь образца.

## Главный эталон и что с витрины не копировать

Главный эталон — `/showcase`: кейс, маршрут, путь в коде и шаблон — в [showcase.md](showcase.md). Блок, которого нет в таблице, собирай по рецептам ниже.

Старые `src/pages/template-records` и `src/pages/template-record` остаются полным кейсом «всё в одном». Витринный стенд `src/entities/showcase` (хранилище, сценарии) тоже не копируется.

`src/pages/template-records` и `src/pages/template-record` показывают слоты. Данные, права и подсказки оттуда не бери:

- литерал полей меты в хуке страницы (`useTemplateRecordsList`);
- доступ, у которого все флаги `true` (`useTemplateRecordsAccess`);
- локальное хранилище `src/entities/template-record/api/store.ts`;
- подсказка из массива в рендере (`useTemplateSuggest`).

Боевая страница: мета хуком сущности с бэка (образец `useUsersMeta` в `src/entities/user`), права через `useCurrentUser`, операция из `@shared/api`. Подсказка автокомплита — `searchSuggest` из `@shared/lib`, образец `src/pages/promocode/model/hooks/useDiscountSuggest.ts`.

## Ступень

Иди сверху вниз и остановись на первом «да». Номер запиши в пункт 6. Внутри вкладки пройди список заново.

1. Экран только список. Ступень 1. Слоты копируй из `src/pages/promocodes/Page.tsx` и `src/pages/users/Page.tsx`.
   Готово: в пункте 6 стоит 1, либо экран не список.
2. Кусок — состояние, id, даты, один переключатель или короткий факт. Место — `Aside`. Ступень карточки от этого не меняется.
   Готово: кусок назван в aside, либо он не такой.
3. Кусок — другое действие или другой набор данных (таблица, история, не продолжение той же анкеты). Место — вкладка, ступень 5. Образец вкладок — `src/pages/product-group/ui/GroupBody/index.tsx`.
   Готово: у вкладки есть `id` и подпись, либо кусок — та же анкета.
4. Та же анкета, одна группа полей. Ступень 2. Образец — `src/pages/promocode`.
5. Та же анкета, две группы. Ступень 3: группы друг под другом через линию, `SectionMenu` нет.
6. Та же анкета, три группы и больше. Ступень 4. `SectionMenu` без `div`-обёртки; заголовок раздела — `CrudDetailPage.Title`. Образец — `src/pages/user/ui/Profile`.

Внутри секции больше 8 полей с признаком разбиения — группы внутри панели, ступень не меняется. Правило — `../../ensi-admin-v2-design/references/principles.md`, «Группы внутри секции».

## Отклонение

Пункт 9 — «нет», пока на каждый вопрос ответ «нет». Ответ «да» — отклонение: опиши его и остановись до согласия.

1. Корень страницы — не `CrudListPage` и не `CrudDetailPage`.
2. Мета боевой страницы собрана литералом полей в хуке страницы.
3. В шапке списка две главные кнопки (`CreateAction` дважды или вторая кнопка без `variant="secondary"`).
4. В задаче есть правка `src/widgets/crud-*`, `src/widgets/table` или `src/widgets/filters`.
5. Поле формы лежит глубже, чем «вкладка → секция → поля».
6. У вкладки карточки свой `Form` и свой `onSubmit`. Сохранение карточки при этом не одно.

Не отклонение, сборка ниже:

- своя таблица в пропе `table` у `CrudListPage`;
- `Table` и `RowMenu` из `@shared/ui` внутри `CrudDetailPage.Panel`;
- одна `CreateAction` и одна `Button variant="secondary"`, которая открывает свою модалку;
- модалка параметров, массовой правки или добавления строки со своей `Form`;
- `useBulkSelection` внутри `CrudListPage.BulkActions`;
- `useRowMenuRow` внутри `CrudListPage.RowMenu` (свой пункт со строкой).

## Сборки

Лишнее пропусти. Новый виджет под страницу не заводи.

### Вторичная кнопка шапки

Образец — `src/pages/template-records/Page.tsx`, `src/pages/template-records/ui/RecordActions/index.tsx` и `src/pages/template-records/ui/Parameters/index.tsx`. Подпись вторичной кнопки там — `m['template.records.parameters']()`.

Модалка стоит рядом с `CrudListPage`, не внутри него. Внутри модалки свой `Form` и `Form*`. Сохранение списка эта форма не заменяет. Значение уходит в операцию сущности из `@shared/api`. Операции нет — остановись и назови её. `localStorage` и копию `store.ts` витрины для этого не заводи.

### Меню строки со своими пунктами

`useRowMenuRow` из `@widgets/crud-list-page` вызывай только внутри `CrudListPage.RowMenu`. Он даёт `{ row, close }` (`row` может быть `undefined`, пока меню закрыто). Вне слота хук бросает ошибку. Пункт — `ContextMenu.Item` из `@ensi-platform/admin-ui/context-menu`. Рядом можно оставить `CrudListPage.EditAction`.

```tsx
const { row, close } = useRowMenuRow();

if (!row) return null;

const id = typeof row.id === 'number' ? row.id : Number(row.id);

return (
    <ContextMenu.Item
        onClick={() => {
            close();
            // действие со строкой, например navigate с id
        }}
    >
        {m['common.control.change']()}
    </ContextMenu.Item>
);
```

### Массовые действия

`useBulkSelection` из `@widgets/table` вызывай только внутри `CrudListPage.BulkActions`. Он даёт `{ rows, clear }`. Выбор сбрасывается при смене страницы и фильтров. Образец — `src/pages/template-records/ui/RecordBulk/components/BulkActions/index.tsx`. Хук — `src/widgets/table/model/hooks/useBulkSelection.ts`. Тело запроса — чистая функция, образец `src/pages/template-records/model/bulk-edit/index.ts` (`toBulkPatch`).

```tsx
const { rows, clear } = useBulkSelection();

const refresh = () => {
    clear();
    queryClient.invalidateQueries({ queryKey: metaListKey });
};
```

`metaListKey` импортируй из `@shared/lib`. Id достань из `rows` на странице. После успеха вызови `refresh`. Запрос — функция сущности, которая вызывает операцию, уже экспортированную из `@shared/api`. Её нет — остановись и назови операцию. `APIClient.post` с путём строкой со страницы и из `entities` не вызывай.

### Удаление на карточке

`deleteTitle` и `deleteMessage` — пропсы корня `CrudDetailPage`. Единственный пункт — `DeleteAction` без `Separator`. Есть другие пункты — они, затем `Actions.Separator`, затем `DeleteAction`. Действия карточки, открывающие диалог (`useModal` / `useModalAsync`), — пункты `CrudDetailPage.Actions` (меню `⋯` шапки), не кнопки в `Aside`.

```tsx
<CrudDetailPage.Actions>
    <CrudDetailPage.DeleteAction>{m['common.control.delete']()}</CrudDetailPage.DeleteAction>
</CrudDetailPage.Actions>
```

### Вкладка и поля ошибок

В `fields` вкладки и секции запиши имена полей формы этой панели. Имя массива (`items`, `products`) тоже записывай, даже если на панели нет других полей: по нему открывается вкладка при ошибке проверки. Проп `fields` не передавай только у панели, где нет ни одного `name` формы. Образец без полей — `src/pages/template-record/ui/View/index.tsx`. Образец массива — вкладка `items` в `src/pages/template-record/Page.tsx`, у неё `fields: itemFields`, а `itemFields` это `['items']`.

### Таблица в пропе `table`

Свой вид списка (дерево, две колонки) передай компонентом в проп `table`. Корень страницы остаётся `CrudListPage`. Образец — `src/pages/categories/Page.tsx`, вид — `src/pages/categories/ui/ListView`. Дерево и поиск — `src/entities/category/api`.

### Пикер

Список — другой набор данных. Ступень 5: анкета и список на разных вкладках, не в одной панели друг под другом. Кнопка добавления на вкладке списка открывает `PickerModal` из `@widgets/picker-modal`. Отключённую кнопку с подсказкой рисуй `ButtonHint` из `@ensi-platform/admin-ui/button-hint`. Имя массива (`products`) запиши в `fields` этой вкладки. Образец вкладок — `src/pages/product-group/Page.tsx` (`general` и `products`). Кнопка и таблица — `src/pages/product-group/ui/Products/index.tsx`. Фильтр запроса пикера — чистая функция сущности, образец `buildMainProductPickerFilter` в `src/entities/product/api/picker-filter.ts`.

### Массив формы

Колонки и ячейки остаются на странице. Фабрику колонок положи в файл компонента таблицы и вызови в теле. Подписи через `m()` — `code-style.md`. Ячейка пишет `items.${index}.field` через `Form*` с `size="sm"`. Имя массива `items` стоит в `fields` вкладки. Сортировка — `useSort` и `useSortedRows` из `@shared/ui`. Срез страницы считает страница. Меню строки — `useTableRowMenu` из `@ensi-platform/admin-ui/data-table`, `RowMenu` и `ContextMenu.Item` из `@ensi-platform/admin-ui/context-menu`. Выбор строк массива — `Map` в `useState` и проп `selection` у `Table`. Запись массива — `setValue` с `shouldDirty: true` и `shouldValidate: true`. Сохранение карточки остаётся одной кнопкой шапки. Образец — `src/pages/template-record/ui/Items/index.tsx`.

### Таблица только на чтение

Строки уже лежат на карточке. Собери поля (`filter: null`) и отдай их в `useClientMetaTable` из `@shared/lib`. Таблицу рисуй `MetaTable`. Это не поиск: `useMetaList` не вызывай. Ссылку и свой рисунок передай `extraColumns`: они встают после полей меты и в шестерёнку колонок не попадают. `fields`, `rows`, `sortColumns` и `extraColumns` стабильны между рендерами: `useMemo` или константа модуля. Пустой `useMemo` вокруг локального `m()` не ставь (D-17): такую сборку вынеси в константу модуля. Поле с точечным кодом — `sort: false` либо значение задаёт `sortColumns`. Клиентская сортировка читает строку по `code` через `readRowValue`, не по `sort_key` (D-41). `emptyTitle` пробрось в `MetaTable`. Пагинация включена по умолчанию. `paginated={false}` у хука и у таблицы оставляет все строки и не рисует подвал. Образец — `src/pages/showcase-tabs/ui/ReadPanel`. Шаблоны — `assets/templates/card-tabs` и `assets/templates/card-full`.

### Связанная таблица без меты с бэка

Вкладка карточки с поиском, у которого нет meta-операции, всё равно рисуется `MetaTable`. Мету собери на странице объектом `GetResourceMetaResponse1Data` и отдай в `useMetaList` вместе с `search`, `extraFilter` и адаптерами снимка. `filter: null`, если поиск не умеет колоночные фильтры. Вложенное поле разложи в плоский ключ до ячейки: `MetaCell` читает только `row[field.code]`. Ссылку и другой свой рисунок колонки передай `extraColumns`, не полем меты. «Добавить» и «Удалить все» передаются в `actions` у `MetaTable` и стоят в одном ряду с удалением выбранных (`bulkActions`, `useBulkSelection`, кнопка `size="sm"` `variant="danger"`). Не выноси «Добавить» отдельным рядом над таблицей — образец `@widgets/linked-products` и `FavoriteActions` у покупателя. «Удалить все», если такая кнопка есть, только при `total > 0`. Применённые фильтры — чипы `MetaTable`: `chips`, `onRemoveChip`, `onResetFilters`. Мутации вызывай хуками `@entities/<entity>` (опции `onSuccess`/`onError`); тост — в хуке модели через `useMutationToast`, закрытие диалога — `mutate(..., { onSuccess: onClose })`, не в кнопке. Окно открывай `useModal` / `useModalAsync` и `use<X>Dialog` в `ui/.../hooks`, не `useState` + условный рендер в `Page.tsx`. Образец — вкладки адресов и избранного в `src/pages/customer`. Шаблон — `assets/templates/card-related`. Отдельного маршрута витрины у приёма нет.

### Строка с вложенной таблицей

Строка таблицы раскрывается и показывает свою таблицу: `Table` из `@shared/ui` с `renderDetail` и `detailLabel`, внутри — `Table` с `nested`. Отдельный блок под каждой строкой и своя кнопка-шеврон не нужны. На вкладке «Товары» заказа так не делаем: товары одной таблицей, сгруппированные по отгрузкам через `groups` у `Table` (см. `features/orders-core/DECISIONS.md`, D-11).

### Выбор строк между страницами

Наружный `selection` у `MetaTable` и у `Table` — `Map`, его держит вызывающий код. Смена страницы этот набор не сбрасывает. Склейку страницы с уже выбранным делает сам `Table` через `mergeKeyedSelection` (`src/shared/ui/Table/utils/merge-page-selection.ts`). Со страницы эту функцию не импортируй. При `bulkActions` наружный `selection` не используется: выбор остаётся внутренним, его читает `useBulkSelection`.

### Зависимые поля

Источник читай `useWatch`. Поле-источник стоит в той же секции, что и поля, которые оно записывает. Новые значения считает чистая функция в `model/`, не в JSX. Запись — `setValue` с `shouldDirty: true` и `shouldValidate: true`, только когда источник изменился. Образец функции — `placeBinding` в `src/pages/template-record/model/template-record-form/place-binding.ts`, вызов — `src/pages/template-record/ui/Fields/components/ChoiceSection/index.tsx`. Сохранение карточки берёт операцию из `@shared/api` через `entities`. Импорт из `src/shared/api/gen` относительным путём — не сборка: остановись и назови недостающую операцию.

### Права полей

Один раз на корне `CrudDetailPage`. `readOnly` — текстовые поля, `FormTextEditor`, комбобоксы `Form*`. Переключателям, файлам и датам — карта `disabled`. На сам контрол эти флаги не вешай. Поле из вёрстки не убирай.

### Разметка страницы

Поле хранит HTML-разметку страницы. Контрол — `FormTextEditor` из `@shared/ui`; обычный многострочный текст — `FormTextArea` из `@ensi-platform/admin-ui/textarea`, `FormTextEditor` для него не используй.

1. Размести `FormTextEditor` внутрь `Form` карточки: укажи `name` и `label`, импорт из `@shared/ui`. Имя поля пропиши в `fields` вкладки и секции.
   Готово: в JSX есть `FormTextEditor` с `name` и `label` и импортом из `@shared/ui`; имя поля есть в `fields` вкладки и секции.
2. Режим только для чтения передай корню `CrudDetailPage` пропом `readOnly`, не на самом редакторе (раздел «Права полей» выше).
   Готово: у `FormTextEditor` нет своих `readOnly` и `disabled`.
3. Панель редактора и доступные кнопки смотри в `src/shared/ui/TextEditor/components/BundledEditor/index.tsx`; конфиг TinyMCE в страницу не копируй.
   Готово: в диффе страницы нет импорта `tinymce`.

### Оценка, цвет, файл, пароль

До таблицы навыка пакета открой [admin-ui.md](../../ensi-admin-v2-architecture/references/admin-ui.md): `FormRating`, `FormColorField`, `FormDropzone`, `FormPassword`.

## Тесты

Чистая функция из сборки выше — шов «вычисление». Тест `*.test.ts` рядом, вход и литерал на выходе. Цикл — навык `test-driven-development`.
Готово: путь теста стоит в строке «Швы» плана, либо чистых функций нет и в этой строке этого шва нет.

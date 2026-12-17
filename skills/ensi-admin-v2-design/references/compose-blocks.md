# Тело, которое не анкета

Открывай из шага 4 [compose.md](compose.md). JSX и проверки «отклонение или нет» — [complex-page.md](../../ensi-admin-v2-implement/references/complex-page.md), раздел «Сборки». Здесь только какой блок чем является. Новый виджет под страницу не заводи.

Образец порядка слотов — `src/pages/product-group/Page.tsx` (компоненты слотов — `ui/GroupBody/index.tsx`, `ui/GroupSide/index.tsx`): поля анкеты и список лежат в `CrudDetailPage.Body`, служебные данные — в `CrudDetailPage.Aside`.

## Привязанный список с пикером

Список — другой набор данных, чем анкета. Он лежит на своей вкладке, анкета — на своей. В одну панель их не складывай. Кнопка добавления стоит на вкладке списка и открывает `PickerModal` из `@widgets/picker-modal`. Отключённую кнопку с подсказкой рисует `ButtonHint` из `@ensi-platform/admin-ui/button-hint`. Имя массива формы (`products`) запиши в `fields` вкладки списка. Сохранение карточки остаётся одной кнопкой шапки.

Образец вкладок — `src/pages/product-group/ui/GroupBody/index.tsx`: панель `general` — поля, панель `products` — список. Кнопка и таблица — `src/pages/product-group/ui/Products/index.tsx`. Фильтр запроса — `src/entities/product/api/picker-filter.ts`.

## Массив формы

Ячейки пишут поля массива формы. Сортировка, срез страницы, меню строки и выбор живут на странице. Сохранение карточки остаётся одной кнопкой шапки.

Образец — `src/pages/template-record/ui/Items/index.tsx`; на витрине — `src/pages/showcase-tabs/ui/ItemsTable/index.tsx` (шаблон `card-tabs`).

## Таблица только на чтение

Таблица без создания и правки строк лежит в теле или на вкладке с другим набором данных. Сохранение карточки остаётся одной кнопкой шапки.

Образец — `src/pages/template-record/ui/View/index.tsx` (`fill={false}`); на витрине — `src/pages/showcase-tabs/ui/ReadPanel/index.tsx`.

## Пустое состояние

Пустой список рисуется внутри своего блока: текст и действие этого блока. Карточка из-за пустого списка остаётся на месте.

## Длинный текст

Длинное имя обрезается в ячейке строки. Строка остаётся одной высоты, соседний блок остаётся на своём месте.

## Свой вид списка

Дерево или другой вид вместо `MetaTable` передаётся пропом `table` у `CrudListPage`. Корень страницы остаётся каркасом списка.

Образец — `src/pages/categories/Page.tsx`, вид — `src/pages/categories/ui/ListView`.

## Зависимые поля

Новое значение считает чистая функция в `model/`. Страница читает источник через `useWatch` и пишет `setValue` с `shouldDirty: true`.

Образец — `placeBinding` в `src/pages/template-record/model/template-record-form/place-binding.ts`.

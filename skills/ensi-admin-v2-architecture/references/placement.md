# Размещение кода (FSD)

Источник границ — навык `ensi-fsd` и `eslint.config.js` (`createFsdEslintConfig`, `local/no-page-api`, `local/thin-route`, `local/slice-root-folders`, `local/tab-folder`, запрет `shared/api/gen` вне `shared/api`). Здесь — куда класть файл экрана; дубль запретов линта не повторяем. При расхождении с навыком `ensi-fsd` о слое файла действует этот файл. Образец главнее текста: `src/pages/user`, `src/pages/promocode`, `src/pages/promocodes`, `src/entities/user`.

**Главное — если читаешь только начало:** таблица «Куда класть файл экрана», правило извлечения, ресурс API и ключи запросов, раскладка деталки и расхождения — в [placement-screen.md](placement-screen.md); для задачи про экран прочитай его целиком.

Слои сверху вниз: `app` → `pages` → `widgets` → `features` → `entities` → `shared`. Слой импортирует только нижестоящие. Слайсы одного слоя друг друга не импортируют. Сегменты слайса: `ui`, `model`, `api`, `lib`, `config`. Внутри слайса импорты относительные.

Кросс-импорты `@x` в коде не используются. Связь между соседними слайсами идёт через слой ниже (`entities`, `shared`).

## Алиасы

Алиасы слоёв — `paths` в `tsconfig.json`. Порядок групп импорта задаёт `importOrder` в `eslint.config.js`. Образец файла — `src/pages/promocodes/Page.tsx`.

Снаружи слайса доступен только его `index.ts`: именованный реэкспорт, `export *` нельзя (навык `ensi-fsd`). Образцы: `src/pages/user/index.ts`, `src/entities/user/index.ts`, `src/widgets/crud-detail-page/index.ts`. Импорт глубже `index.ts` (`@widgets/<слайс>/ui/...`) не добавляй.

Что публиковать:

- `pages` — именованный компонент страницы (`UserDetailPage`, `PromocodesPage`).
- `widgets` — именованный компонент и, если потребителю нужно, хуки и типы (`useDetailRoute` у `crud-detail-page`).
- `entities` — запросы, ключи, хуки доступа, типы payload. Внутренние хелперы не публикуются.

## Корень слайса страницы

Сборка экрана — `Page.tsx` (default export компонента). Публичный вход — `index.ts`: `export { default as UserDetailPage } from './Page'`. Образцы — `src/pages/user`, `src/pages/promocode`, `src/pages/promocodes`.

Образец списка — `src/pages/users/Page.tsx`: сборка в `Page.tsx`, публичный вход `index.ts`.

```
pages/<slice>/
  Page.tsx           сборка слотов
  index.ts           именованный реэкспорт Page
  ui/…               блоки, из которых Page собран
  model/…            предметная логика страницы: схема, сохранение, связка поля
```

У `entities` и `features` компонента страницы нет: публичный `index.ts` без `Page.tsx`. Образец — `entities/user/index.ts`.

Сегмента `pages/<slice>/api` нет (`local/no-page-api`). Вызов клиента — в `entities/<entity>/api`, см. [placement-screen.md](placement-screen.md), «Ресурс API и ключи запросов».

Слайсу нужен хотя бы один сегмент (`ui`, `model` или `api`). У страницы списка сегмент — `model/hooks/use<Entities>List.ts`; `Page.tsx` остаётся сборкой слотов. Папку без кода ради структуры не создают.

Виджеты `crud-*`, `table`, `filters`, `picker-modal` держат компонент в `ui/` и отдают его именованным реэкспортом из `index.ts`. `widgets/workspace` собирает корень в `Workspace.tsx`. Новую страницу под эту раскладку не подгоняй.

## `model/`

`model/` нужен, если у слайса есть собственная предметная логика: схема и значения формы, подготовка запроса (`diff`/`apply`), права, маппинг данных, оркестрация нескольких запросов. Тогда она лежит в сегменте `model/` (`hooks/`, `<предмет>/index.ts`), а не в сегменте `ui/`. Папку `hooks/` внутри компонента это не запрещает: хук компонента клади в его `hooks/`, путь — раздел «Составной компонент» в `../../ensi-admin-v2-implement/references/code-style.md`.

Если логики нет — `model/` не заводят, слайсу нужен другой сегмент.

`model/` не импортирует `ui/` того же слайса. `ui/` импортирует `model/` своего слайса (`UserAside.tsx` берёт тип из `model/hooks`). Хук открытия диалога (`use<X>Dialog`) с импортом компонента окна — в `ui/.../hooks`, не в `model/hooks`.

Файлы в `model/` называют по предмету: `user-form`, `save-user`, `useUserDetailAccess`.

Форма пропсов компонента — `I<Name>Props`, объявляется над компонентом в его файле. Тип значений формы выводится из zod-схемы (`z.infer`) и живёт в `model/<entity>-form`. Типы ответа API — из `@shared/api`.

## `ui/`

Файлы составного компонента — раздел «Составной компонент» в `../../ensi-admin-v2-implement/references/code-style.md`. Вкладка страницы — тот же составной компонент: `src/pages/<слайс>/ui/<вкладка>/`. Образец — `src/pages/user/ui/Profile`. Папка компонента в `ui/` с `index.tsx` — PascalCase (`ui/Products/`, `ui/OrderBody/`). Lowercase только у группы без своего `index.tsx` (`ui/primitives/ButtonProduct`, `ui/fields/InputProduct`). Проверка — `local/ui-folder-case` (D-48). Данные и флаги секции получает пропсами. Блок `ui` переиспользует другой блок как готовый компонент и не импортирует его внутренние хуки. Хелпер, нужный нескольким табам, — в `model/` слайса.

Область `local/tab-folder` — `src/pages/<слайс>/ui/<вкладка>/<файл>`: правило читает ts и tsx, файл `.css` не видит. Что класть рядом с `components/` — раздел «Составной компонент» в `../../ensi-admin-v2-implement/references/code-style.md`. `local/tab-folder` смотрит только `src/pages`. На `widgets` и `shared/ui` раскладку папки держит `local/own-styles-folder`. Колонки таблицы клади в файл компонента: правило в `../../ensi-admin-v2-implement/references/code-style.md`.

Папки `components`, `hooks`, `utils` и `types` в корне слайса не создают (`local/slice-root-folders`). «`hooks` — внутри `model/`» — про этот корень: папки `hooks/` и `utils/` корня слайса не заводи, хук слайса клади в `model/hooks/`. У компонента свои `hooks/` и `utils/` — раздел «Составной компонент» в `../../ensi-admin-v2-implement/references/code-style.md`.

## `entities/<entity>`

```
entities/<entity>/
  index.ts                       публичный API
  api/                           запросы сущности
  model/hooks/                   матрица прав (use<Entities>Access)
```

`api/` — React Query хуки (`useQuery`, `useMutation` в файлах `api/use<Действие>.ts`) и функции запросов поверх `@shared/api`, объект ключей `<entity>Keys` в `api/keys.ts`, маппинг ответа в `select`, инвалидация в `onSuccess` мутации. Хуки мутаций принимают `onSuccess`/`onError` (`TMutationCallbacks`); тост — в хуке модели страницы через `useMutationToast`, закрытие диалога — колбэком у `mutate`. Эталон — `entities/user/api`, мутации — `entities/order/api/useChangeOrderStatus.ts`. Ресурс заводят здесь и при одном потребителе: см. [placement-screen.md](placement-screen.md), «Ресурс API и ключи запросов».

Вызовы функций клиента живут в `entities/*/api`. Страница импортирует сущность из `@entities/<entity>` и массив `queryKey` не пишет.

## Состояние

Отдельного клиентского хранилища нет. Серверное состояние — React Query, состояние формы — `Form` из `admin-ui`, вид экрана — локальный `useState`, фильтры списка — снимок в адресе и localStorage (`shared/lib/meta`). Стор без согласования не заводят (`no-restricted-imports` на `zustand`).

## Маршрут и слой app

`src/pages` — слайсы FSD. `src/app` — файловые маршруты TanStack Router, не слой с логикой экрана.

- Файл `src/app/_app/<путь>.tsx` только объявляет маршрут: `createFileRoute('/_app/...')` и компонент из `@pages/<slice>` (`local/thin-route`). Образец — `src/app/_app/marketing/promocodes`. Логики, хуков и вёрстки там нет.
- `src/routeTree.gen.ts` генерируется при работе роутера. Вручную его не правят.
- Оболочка (провайдеры, тема, меню) — `src/app/__root.tsx` и `src/app/_app.tsx`. Их компоненты лежат по одному на файл в `src/app/-shell/`: папку с префиксом `-` роутер маршрутом не считает. Страницы туда не кладут.
- Карточка — два файла с одним слайсом: `$id.tsx` и `create.tsx`.

Продолжение — [placement-screen.md](placement-screen.md).

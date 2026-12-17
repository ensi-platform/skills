# Обвязка страницы: маршруты, переводы, меню, клиент

## Файлы маршрутов

Маршрут — файл в `src/app/_app/`. Он называет путь и компонент слайса, без логики. Образец — `src/app/_app/marketing/promocodes`.

Список:

```tsx
import { createFileRoute } from '@tanstack/react-router';

import { PromocodesPage } from '@pages/promocodes';

export const Route = createFileRoute('/_app/marketing/promocodes/')({
    component: PromocodesPage,
});
```

Карточка и создание — два файла с одним слайсом: `$id.tsx` и `create.tsx` внутри `src/app/_app/`. Оба импортируют компонент из `@pages/<slice>`. Образцы — `src/app/_app/settings/users/$id.tsx`, `src/app/_app/settings/users/create.tsx`, `src/app/_app/products/catalog/$id.tsx`.

`src/routeTree.gen.ts` собирается сам. Вручную его не правят.

Пути страниц: `/settings/users`, `/marketing/promocodes`.

Слайс публикует именованный компонент из `index.ts` (`export { default as PromocodesPage } from './Page'`).

## Переводы

Тексты — `messages/<ns>/ru.json` и `messages/<ns>/en.json`. Новый ключ добавляй в оба файла. Ключи множественного числа в ru и en различаются (`_few`/`_many` есть только в ru) — `docs/locales.md`, «Множественное число». Вызов — `m` из `@shared/lib`, ключ `settings.users.list`. Как устроены ключи — `docs/locales.md`. Каталог `src/shared/lib/i18n/` генерируется и в git его нет: читай JSON в `messages/`.

Ключи страницы лежат в пространстве раздела. Для пользователей — `messages/settings`, ключи `settings.users.list`, `settings.users.detail.*`. Образец карточки — блок `users.detail` в `messages/settings/ru.json`.

Новое пространство — новая папка `messages/<ns>/{ru,en}.json` и строка в `pathPattern` файла `project.inlang/settings.json`. Уже зарегистрированные (`common`, `settings`, `marketing`, `menu`, `constants` и остальные из этого файла) второй раз не добавляй.

Общие подписи кнопок — `common.control.*` (`make`, `change`, `save`, `delete`). Сообщения проверки — `constants.errorMessages.*`. Не дублируй ключ, который уже есть в `common` или `constants`.

## Пункт меню

`src/widgets/workspace/model/menu.ts` — дерево `ICascadeMenuItem`: `text` (вызов `m['menu.<key>']()`), `code`, `icon` (из `@ensi-platform/admin-ui/icons`), `link` (путь страницы), `children`. Тексты — `messages/menu/{ru,en}.json`. У каждого пункта с `link` есть своя `icon`.

Пункт добавляй, только если он есть в плане.

## Права

Коды прав — enum `UnitsAdminUserRoleRightsAccessEnum` из `@shared/api`. Матрица — `defineAccessMatrix({ LIST: {...}, ID: {...} })`; права на отдельные поля — вложенные секции в `ID` (`ACTIVE: { edit: … }`). Хук сущности принимает `rights` и не запрашивает пользователя. Образец — `src/entities/role/model/hooks/useRolesAccess.ts`. Страница вызывает `useCurrentUser()` из `@entities/user` и передаёт `data.data.rights_access`. `user.isLoading` в виджет не передают: оболочка в `src/app/_app.tsx` уже закрывает экран, пока пользователь грузится. `useCurrentUser` в чужую сущность не копируют.

## Клиент API

Операции и модели страница и сущность импортируют из `@shared/api`. Файлы генератора лежат в `src/shared/api/gen/` и в `src/shared/api/index.ts` реэкспортируются по тегам. Транспорт — `src/shared/api/mutator.ts` и `src/shared/api/client.ts`.

Если нужной операции нет:

1. Не пиши запрос вручную в странице.
2. Проверь, есть ли она в OpenAPI бэка (конфиг — `typescript-openapi-generator.ts`, хост — `API_GEN_HOST` в `.env`, образец — `.env.example`).
3. Сообщи человеку: нужна перегенерация `pnpm run open-api:generate`. Генерация стирает `src/shared/api/gen`, поэтому запускай её только по согласию.

## Запросы сущности (`entities/<entity>/api`)

Образец — `src/entities/user/api`:

- `keys.ts`: объект `<entity>Keys`. Хуки импортируют его отсюда. Контракт веток — [placement-screen.md](../../ensi-admin-v2-architecture/references/placement-screen.md), «Ресурс API и ключи запросов». Слои и сегменты — [placement.md](../../ensi-admin-v2-architecture/references/placement.md).
- `search<Entities>.ts`: вызывает поиск клиента, оборачивает `toMetaSearchResponse(response)`.
- `use<Entities>Meta.ts`: `useQuery`, `select: response => response.data`, `enabled`.
- `use<Entity>Detail.ts`: `useQuery` с ключом из `<entity>Keys.detail(id)`, `enabled: enabled && id != null`.
- `<entity>.ts`: функции `create`, `patch` (и `delete`, если есть). Типы тел — `NonNullable<Parameters<typeof createX>[0]>`.
- `index.ts`: именованные реэкспорты. Страница импортирует только `@entities/<entity>`.

Справочники для контролов — отдельный хук сущности, возвращающий `{ value, label }[]` (`useUserRoleOptions`).

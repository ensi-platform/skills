# Список, меню строки, удаление

Образец списка — `src/pages/promocodes/Page.tsx` и `src/pages/users/Page.tsx`. Хук — `src/pages/users/model/hooks/useUsersList.ts`. Контракт слотов — `../../ensi-admin-v2-architecture/references/widgets-api.md`.

## Сборка списка

Хук `model/hooks/use<Entities>List.ts` собирает права, мету и `useMetaList`. Страница его вызывает и заполняет слоты. Имена в блоке — из `src/pages/users/model/hooks/useUsersList.ts`. В новом слайсе подставь свои: сущность во множественном числе (`useBrandsAccess` в `src/pages/brands/model/hooks/useBrandsList.ts`).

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

`refetchMeta` и `metaFetching` обязательны: без них при ошибке меты `MetaTable` покажет ошибку без кнопки «Повторить», а запрос меты сам не повторяется (`retry: false`). `pathname` здесь — ключ localStorage, он намеренно берётся из `useRouterState` ([shared-lib.md](../../ensi-admin-v2-architecture/references/shared-lib.md)).

`mapMeta`, `extraFilter`, `defaultPerPage` — только если они есть в плане.

Корень страницы:

```tsx
<CrudListPage
    title={m['settings.users.list']()}
    isLoading={meta.isLoading}
    access={access}
    basePath={USERS_PATH}
    list={list}
    dataTestId="users"
    table={MetaTable}
    filters={MetaFilters}
>
    <CrudListPage.Actions>
        <CrudListPage.CreateAction>{m['common.control.make']()}</CrudListPage.CreateAction>
    </CrudListPage.Actions>
    <CrudListPage.RowMenu>
        <CrudListPage.EditAction>{m['common.control.change']()}</CrudListPage.EditAction>
    </CrudListPage.RowMenu>
</CrudListPage>
```

`dataTestId` берётся из плана. Колонки и фильтры страница не описывает: их даёт мета.

## Что страница может добавить сама

- Главное действие шапки — `CreateAction`. Оно само скрывается без `LIST.create`. Рядом одна `Button variant="secondary"` со своей модалкой. Две главные кнопки — отклонение. Сборка — [complex-page.md](complex-page.md).
- `EditAction` открывает `${basePath}/${id}` и неактивен без `ID.view`.
- Свой пункт `RowMenu` со строкой — `useRowMenuRow` из `@widgets/crud-list-page` и `ContextMenu.Item`. Сборка — [complex-page.md](complex-page.md).
- `CrudListPage.BulkActions` и `useBulkSelection` из `@widgets/table`. Сборка — [complex-page.md](complex-page.md).

## Чего страница сделать не может

- Читать `useCrudContext` снаружи виджета: он не экспортируется.

## Удаление на деталке

Виджет уже умеет подтверждение и редирект на список. Страница задаёт операцию и пункт меню.

1. В API сущности есть `delete`, в матрице — `ID.delete`. На создании `canDelete` ложен.
2. `onDelete` на `CrudDetailPage` вызывает `delete` и ничего не ловит: ошибку показывает виджет.
3. В `CrudDetailPage.Actions` пункт стоит последним и это `CrudDetailPage.DeleteAction`. `Actions.Separator` перед ним ставь, только когда в меню есть другие пункты. Без `onDelete` пункт не рисуется. `deleteTitle` и `deleteMessage` — пропсы корня, контракт в [widgets-api.md](../../ensi-admin-v2-architecture/references/widgets-api.md).

В образце `pages/user` удаления нет: операции нет в API. Это не образец «удаления не делают».

# Форма, права и сохранение детальной страницы

Образец — `src/pages/user/model` и `src/pages/user/Page.tsx`.

## Значения формы и схема (`model/<entity>-form/index.ts`)

В одном файле:

1. **Фабрика схемы** `create<Entity>Schema({ isCreation, initialX, messages })` на zod. Тексты ошибок приходят в `messages` снаружи, сама схема не переводит. Хелперы — `@shared/lib` (`requiredString`, `emailString`, `phoneString`, `passwordString`, `requiredArray`, …). Регулярку из другого репозитория не переносят, если того же шаблона нет в контракте запроса: у названия роли остаётся только обязательная непустая строка. Правило между полями — `.check(ctx => ctx.issues.push({ code: 'custom', input: ctx.value, path: ['field'], message }))`. Пример: причина деактивации обязательна, только если запись была активна и её выключают.
2. **Тип** `T<Entity>FormValues = z.infer<ReturnType<typeof create<Entity>Schema>>`.
3. **Пустые значения** `empty<Entity>Values` — значения создания.
4. **Преобразование записи в форму** `to<Entity>Form(entity?)`: нет записи — пустые значения. Строки без `null` (`value ?? ''`), телефон — `formatPhoneInput`, связанные сущности — массив id.

Хук схемы `use<Entity>Schema` заводят, только если схема зависит от режима страницы или от набора сообщений. Тогда это `useMemo` над фабрикой, сообщения из `m['constants.errorMessages.*']()`. Образец — `src/pages/user/model/hooks/useUserSchema.ts`. Если зависимости нет, фабрику вызывает хук сборки страницы. Образец — `usePromocodeDetailPage`.

Имена полей формы совпадают с полями запроса, где возможно (`last_name`, `role_id`). Поле, которого нет в теле запроса (`period`, `infinite`), превращает одна функция рядом со схемой. Её вызывают и сборка значений, и `save-*`. В `requestFields` у такого ключа стоит `false`. Образец — `toPromocodeDates` в `src/pages/promocode/model/promocode-form/index.ts`.

## Исходные значения

В странице: `const initialValues = useMemo(() => to<Entity>Form(entity), [entity]);`. Мемоизация обязательна: виджет работает в режиме `enableReinitialize`, иначе форма сбрасывается на каждом рендере.

## Права карточки (`model/hooks/use<Entity>DetailAccess.ts`)

```ts
const user = useCurrentUser();
const access = useEntitiesAccess(user.data?.data.rights_access); // use<Entities>Access
const detail = getDetailAccess(access.ID, isCreation); // { canView, canEdit, canDelete }
const active = canEditField(detail.canEdit, access.ID.ACTIVE);

return {
    ...detail,
    canSave: detail.canEdit || active || password || roles, // можно сохранить карточку или хотя бы одно поле
    active,
    access,
};
```

Страница передаёт в виджет `access={detail.access}`, `canSave={detail.canSave}`, а в запрос — `enabled: detail.canView && !route.isCreation`. `isLoading` карточки — не загрузка текущего пользователя: её уже показывает оболочка. Закрытие полей — один раз на `CrudDetailPage`, зачем текстовое поле остаётся читаемым — в [page-anatomy.md](../../ensi-admin-v2-architecture/references/page-anatomy.md), раздел «Права». Одно право на все текстовые поля — булево `readOnly`. Права полей различаются — карта `{ [имя]: boolean }`. `disabled` булевым не ставят: тогда закроются и текстовые поля. Карта `disabled` — на переключатели, файлы, даты и прочие контролы без `readOnly`. Комбобоксы и текст — в `readOnly`. На контрол эти флаги не вешают. Поле из вёрстки не убирается.

## Сохранение (`model/save-<entity>/index.ts`)

Модель полей запроса `requestFields: TFieldModel<TValues>`:

```ts
const requestFields: TFieldModel<TUserFormValues> = {
    phone: cleanPhone, // преобразовать
    middle_name: value => value.trim() || null,
    password: value => value || undefined, // undefined — ключ в запрос не попадает
    role_id: false, // false — ключ в запрос не попадает (уходит отдельным запросом)
    cause_deactivation: (value, values) => (values.active ? undefined : value),
};
```

Сохранение `save<Entity>(values, initial, id?)`:

- **Создание** (`id == null`): `create(apply(values, requestFields, values))`; технические значения по умолчанию (например, часовой пояс) добавляются здесь. Дальше — дополнительные запросы (роли), возвращается `{ id: created.data.id }`. Виджет сам заменит адрес на карточку.
- **Редактирование**: `changed = diff(initial, values)`; `patch = apply(changed, requestFields, values)`; `patch` отправляется, только если не пуст (`Object.keys(patch).length`); связанные данные (роли) — отдельной операцией по `changed.role_id`. Возвращается `{ id }`.

Страница: `onSubmit={values => save<Entity>(values, initialValues, route.id)}`. Возврат `{ id }` запускает инвалидацию детального запроса (`detailKey`) и списка и, на создании, переход на карточку.

Ошибка запроса: исключение из `onSubmit` виджет показывает тостом. Своих `try/catch` с `alert` не добавляй. Сообщение без исключения — `{ id, message }`.

Мутацию бери хуком из `@entities/<entity>` (`useMutation` в `entities/*/api`); хук принимает `onSuccess`/`onError` (`TMutationCallbacks` из `@shared/lib`). Хук модели страницы (`use<X>Commands`) задаёт тосты через `useMutationToast`, отдаёт обёртку над `mutate` и `pending` из `isPending`. Диалог закрывают вторым колбэком: `commands.save(vars, onClose)` или `mutate(vars, { onSuccess: onClose })`. Окно открывай через `useModal` / `useModalAsync` из `modal-hub` (хук `ui/<Диалог>/hooks/use<X>Dialog.ts` или `ui/<блок>/hooks/` рядом с диалогом — не в `model/`, он не импортирует `ui` слайса). Компонент диалога расширяет `IModalHubItemProps` (`open`, `onOpenChange`, `onExitComplete`); `close = () => onOpenChange?.(false)`; `onOpenChange` из хаба передают в `Modal` как есть (без `next => !next && close()`); при `pending` — `pending={pending}` на `Modal` (не `dismissable`/`keyboardDismissable`); команды и `pending` — внутри диалога, не в пропсах страницы.

## Сборка страницы

Пропсы `CrudDetailPage` собирает хук `model/hooks/use<Entity>DetailPage`. `Page.tsx` только раскладывает слоты и `{...page}`.

Хук возвращает `{ page, ... }` — в `page` всё, что уходит в виджет: `title`, `listPath`, `route`, `access`, `isLoading`, `query`, `initialValues`, `validationSchema`, `detailKey`, `canSave`, `readOnly`, `disabled`, `onSubmit`, `onDelete`. Рядом — данные для слотов (`user`, `detail`), их в виджет не передают.

```tsx
const { user, detail, page } = useUserDetailPage();

<CrudDetailPage {...page}>
    <CrudDetailPage.Body>{/* вкладки и поля */}</CrudDetailPage.Body>
    <CrudDetailPage.Aside>
        <UserAside user={user} id={page.route.isCreation ? undefined : page.route.id} />
    </CrudDetailPage.Aside>
</CrudDetailPage>;
```

`isLoading` карточки — `false`, если своей загрузки нет: запрос сидит в `query`. `initialValues` мемоизируют внутри хука. `onSubmit` вызывает `save<Entity>`.

Запись с id: `onSubmit` возвращает `{ id }`. Запись без id в маршруте (`route` фиксированный `{ isCreation: false }`): `onSubmit` возвращает `void` и сам инвалидирует запрос. `detailKey` тогда не передают.

Заголовок: для создания и карточки разные ключи (`users.detail.newUser` / `users.detail.user` + идентификатор записи).

## Вкладки, секции и `fields`

- Каждый таб или секция экспортирует список имён своих полей. Вкладки — `src/pages/template-record`: `fieldFields` из `ui/fields`, `itemFields` из `ui/items`; короткий список можно написать прямо в `items` (`src/pages/product-group/Page.tsx`). Секции карточки пользователя — `personFields`, `signinFields`, `rolesFields` в `SectionMenu`. Списки уходят в `Tabs.items[].fields` и `SectionMenu.items[].fields`.
- Нет полей — нет `fields` (вкладка-заглушка).
- Порядок имён в `*Fields` совпадает с порядком полей на экране, и в секции с группами тоже: у группы своего `fields` нет, её поля входят в список секции подряд (`src/pages/catalog-product/model/attribute-sections`).
- Новое поле: имя добавляется в схему, в `empty<Entity>Values`, в `to<Entity>Form`, в `requestFields` (если нужно преобразование) и в `*Fields` секции. Забытое имя в `*Fields` — ошибка в закрытой вкладке или секции не откроет её.
- Поле на половину строки — прямой ребёнок `GridLayout` (`@ensi-platform/admin-ui/grid-layout`) с `cols={2}`; на всю — `GridLayout.Item col="full"`.
- Поле, значение которого зависит от другого (`active` → `cause_deactivation`), читается через `useWatch({ name })` из `@ensi-platform/admin-ui/form`.

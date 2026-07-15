---
name: ensi-admin-frontend-pages
description: Create and modify Ensi admin-gui pages (Next.js Pages Router). Use when working with ListBuilder, metaHook, searchHook, PageWrapper, FormWrapper, detail pages with tabs, CRUD screens, pages/views routing.
compatibility: "Ensi admin-gui: Next.js Pages Router, pages/ + views/ + api/, ListBuilder, @ensi-platform/core-components, React Query, Emotion/GDS"
---

# Ensi Admin Pages

This skill covers page patterns in **Ensi admin-gui**: Next.js Pages Router with `pages/` (routing) and `views/` (UI logic).

## Project structure

```
src/
├── pages/           # Next.js routing — thin re-export + getServerSideProps
├── views/           # Page components (list, detail, access hooks)
├── api/             # React Query hooks (see skill ensi-admin-frontend-api)
├── components/      # ListBuilder, PageWrapper, FormWrapper, PageTemplate, Table
├── scripts/         # hooks, gds, helpers
└── context/         # auth, modal
```

App layout (Header, Sidebar, Footer) lives in `pages/_app.tsx`. No separate `withLayout` wrappers.

## Page types

| Type | views path | Key components |
|------|------------|----------------|
| List | `views/<section>/<entity>/` or `.../list/` | `ListBuilder`, `metaHook`, `searchHook` |
| Detail | `views/<section>/<entity>/[id]/` or `.../list/[id]/` | `PageWrapper`, `FormWrapper`, `PageTemplate`, `Tabs` |

## Routing (pages/)

A `pages/` file only re-exports the view and loads `getCommonData` for i18n:

```typescript
import { GetServerSidePropsContext } from 'next';

import getCommonData from '@scripts/getCommonData';

export { default } from '@views/<section>/<entity>/list';

export async function getServerSideProps(context: GetServerSidePropsContext) {
    const commonData = await getCommonData(context, ['<i18n-namespace>']);

    return { props: { ...commonData } };
}
```

Dynamic route: `pages/<section>/<entity>/[id].tsx` → `export { default } from '@views/<section>/<entity>/[id]'`.

**Rules:**
- Do not put page logic in `pages/` — only in `views/`
- i18n namespace in `getCommonData` — per section (`<namespace>`, …)
- Do not use `withLayout` or `getServerSideProps` with business logic

## List page

### Minimal structure

```
views/<section>/<entity>/index.tsx       # ListBuilder
views/<section>/<entity>/useEntityAccess.ts
pages/<section>/<entity>/index.tsx       # re-export
```

### ListBuilder pattern

```typescript
import { useTranslation } from 'next-i18next';
import { useMemo } from 'react';

import { Entity, useSearchEntities, useEntitiesMeta } from '@api/<domain>';
import { useEntityAccess } from '@views/<section>/<entity>/useEntityAccess';
import ListBuilder from '@components/ListBuilder';
import { TooltipItem } from '@components/Table';
import { useGoToDetailPage } from '@scripts/hooks/useGoToDetailPage';

const EntityList = () => {
    const { t } = useTranslation('<namespace>');
    const { access } = useEntityAccess();

    const goToDetailPage = useGoToDetailPage({ extraConditions: access.LIST.view });

    const tooltipContent = useMemo<TooltipItem[]>(
        () => [{
            type: 'edit',
            text: t('<namespace>:edit'),
            action: goToDetailPage,
            isDisable: !access.LIST.view,
        }],
        [goToDetailPage, access.LIST.view, t]
    );

    return (
        <ListBuilder<Entity>
            access={access}
            searchHook={useSearchEntities}
            metaHook={useEntitiesMeta}
            tooltipItems={tooltipContent}
            title={t('<namespace>:listTitle')}
        />
    );
};

export default EntityList;
```

### Required ListBuilder props

| Prop | Purpose |
|------|---------|
| `access` | Permission matrix (`LIST`, `ID` with `view`/`edit`/`delete`/`create`) |
| `searchHook` | Search hook (`:search` endpoint) |
| `metaHook` | Meta hook (`:meta` endpoint) — field structure from backend |
| `title` | Page title |
| `tooltipItems` | Row actions (edit, delete, …) |
| `canViewDetailPage` | Optional — navigate to detail |

Backend meta endpoint — skill **ensi-meta**. `ListBuilder` + `AutoFilters` build filters/columns from `:meta` response.

### Tooltip menu

```typescript
const tooltipContent: TooltipItem[] = [
    {
        type: 'edit',
        text: t('domain.edit'),
        action: goToDetailPage,           // or custom push
        isDisable: !access.ID.edit,
    },
    {
        type: 'delete',
        text: t('domain.delete'),
        action: onDelete,
        isDisable: !access.ID.delete,
    },
];
```

For delete — `useActionPopup` from `@ensi-platform/core-components` + `useError`/`useSuccess` from `@context/modal`.

### Bulk operations

Pass `headerInner` to render buttons above the table (mass delete, etc.). See [references/list-page.md](references/list-page.md).

## Detail page

### Folder structure

```
views/<section>/<entity>/[id]/
├── index.tsx           # PageWrapper + FormWrapper + PageTemplate + Tabs
├── MainData.tsx        # tab content
├── Additional.tsx      # optional tab
├── Aside.tsx           # optional — extracted aside
├── PageControls.tsx    # optional — extracted buttons
└── scripts/hooks/      # useFormData, useFormSubmit (if logic is large)
```

**Rules:**
- Do **not** extract the form into a separate `Form.tsx` — `FormWrapper` and fields stay in `index.tsx`
- `Aside` and `PageControls` — separate files, wired in `PageTemplate`
- Tabs — `@ensi-platform/core-components` `Tabs` + `useTabs` from `@scripts/hooks/useTabs`

### Detail pattern

```typescript
<PageWrapper
    title={title}
    isLoading={isLoading}
    isForbidden={isIDForbidden}
    isNotFound={isNotFound}
>
    <FormWrapper
        disabled={!access.ID.edit}
        initialValues={initialValues}
        enableReinitialize
        validationSchema={Yup.object().shape({ /* ... */ })}
        onSubmit={async vals => {
            await patchEntity.mutateAsync({ id, ...buildRequest(vals) });
            return { method: RedirectMethods.push, redirectPath: '/back-url' };
        }}
    >
        <PageTemplate
            backlink={{ href: '/back-url', text: t('common:control.back') }}
            h1={title}
            controls={<PageControls access={access} />}
            aside={<DescriptionList>{/* ... */}</DescriptionList>}
        >
            <Layout cols={1}>
                <Tabs {...getTabsProps()}>
                    <Tabs.Tab title={t('tabs.main')} id="0"><MainData /></Tabs.Tab>
                </Tabs>
            </Layout>
        </PageTemplate>
    </FormWrapper>
</PageWrapper>
```

States: `isPageNotFound`, `isIDForbidden` from `useEntityAccess()`.

Full templates: [references/detail-page.md](references/detail-page.md).

## Access rights (use*Access)

```typescript
import { defineAccessMatrix, useAccess } from '@scripts/hooks';
import { useIDForbidden } from '@scripts/hooks/useIDForbidden';

export const accessMatrix = defineAccessMatrix({
    LIST: { view: 1901 },
    ID: { view: 1902, edit: 1903, create: 1908, delete: 1909 },
});

/** Always return `{ access, isIDForbidden }` — do not return the matrix bare. */
export const useEntityAccess = () => {
    const access = useAccess(accessMatrix);
    const isIDForbidden = useIDForbidden(access);
    return { access, isIDForbidden };
};
```

Usage: `const { access, isIDForbidden } = useEntityAccess()`. Permission IDs come from task requirements or existing matrices in the project.

## Field grid (Layout)

Form fields use `Layout` / `Layout.Item` from `@scripts/gds`, not ad-hoc flex/grid.

| Block | Layout |
|-------|--------|
| 2-column form | `cols={2} gap={scale(3)} align="end"` |
| Full-width field | `Layout.Item col={2}` |
| Tab with fields | `cols={1}` |
| Buttons | `type="flex" gap={scale(1)}` |

See [references/layouts.md](references/layouts.md).

## Naming

| Entity | Style | Example |
|--------|-------|---------|
| views/pages folders | kebab-case | `products`, `order-items` |
| Components | PascalCase | `EntityList` |
| Access hook | `use{Domain}Access` | `useEntityAccess` |
| API hooks | `useSearch*`, `use*Meta`, `use*`, `usePatch*` | `useSearchEntities` |

## Workflow: new list page

1. API hooks (`:search`, `:meta`, delete) — skill **ensi-admin-frontend-api**
2. `views/<section>/<entity>/index.tsx` — `ListBuilder`
3. `views/<section>/<entity>/useEntityAccess.ts` — permission matrix
4. `pages/<section>/<entity>/index.tsx` — re-export + `getCommonData`
5. i18n keys in section namespace
6. If needed — Sidebar menu item

## Workflow: new detail page

1. API hooks (get by id, patch/create) — skill **ensi-admin-frontend-api**
2. `views/<section>/<entity>/[id]/index.tsx` — `PageWrapper` + `FormWrapper` + tabs
3. `pages/<section>/<entity>/[id].tsx` — re-export + `getCommonData`
4. `useEntityAccess` — check `ID.view` / `ID.edit`
5. Validation — Yup in `FormWrapper.validationSchema`

## Constraints

- Do not call API directly in views — only via hooks from `src/api/`
- Do not extract a full-page `Form.tsx` for the detail form
- Existing project patterns override this skill

## Additional resources

- [list-page.md](references/list-page.md) — full list template + mass actions + delete popup
- [detail-page.md](references/detail-page.md) — file tree + create/edit template
- [layouts.md](references/layouts.md) — PageWrapper, PageTemplate, GDS Layout

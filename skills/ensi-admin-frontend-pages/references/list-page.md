# List page — full template

## File structure

```
pages/<section>/<entity>/index.tsx     # re-export + getCommonData
views/<section>/<entity>/index.tsx     # ListBuilder
views/<section>/<entity>/use<Entity>Access.ts
src/api/<domain>/<entity>.ts           # useSearch*, use*Meta, useDelete*
```

Example: `pages/<section>/<entity>/index.tsx` → `views/<section>/<entity>/index.tsx`.

## pages/index.tsx

```typescript
import { GetServerSidePropsContext } from 'next';

import getCommonData from '@scripts/getCommonData';

export { default } from '@views/<section>/<entity>';

export async function getServerSideProps(context: GetServerSidePropsContext) {
    const commonData = await getCommonData(context, ['<i18n-namespace>']);

    return { props: { ...commonData } };
}
```

## use<Entity>Access.ts

```typescript
import { defineAccessMatrix, useAccess } from '@scripts/hooks';
import { useIDForbidden } from '@scripts/hooks/useIDForbidden';

export const accessMatrix = defineAccessMatrix({
    LIST: { view: 0 },   // permission IDs from task requirements
    ID: { view: 0, edit: 0, create: 0, delete: 0 },
});

/** Always return `{ access, isIDForbidden }` — do not return the matrix bare. */
export const useExampleAccess = () => {
    const access = useAccess(accessMatrix);
    const isIDForbidden = useIDForbidden(access);
    return { access, isIDForbidden };
};
```

## List with tooltip + delete

```typescript
import { useActionPopup } from '@ensi-platform/core-components';
import { useTranslation } from 'next-i18next';
import { useCallback, useMemo } from 'react';

import { Example, useDeleteExample, useExampleMeta, useSearchExamples } from '@api/<domain>';
import { useError, useSuccess } from '@context/modal';
import ListBuilder from '@components/ListBuilder';
import { TooltipItem } from '@components/Table';
import { ActionType } from '@scripts/enums';
import { useGoToDetailPage } from '@scripts/hooks/useGoToDetailPage';

import { useExampleAccess } from './useExampleAccess';

const ExampleList = () => {
    const { t } = useTranslation(['<namespace>', 'constants']);
    const { access } = useExampleAccess();
    const { popupState, popupDispatch, ActionPopup, ActionEnum } = useActionPopup();

    const deleteExample = useDeleteExample();
    useError(deleteExample.error);
    useSuccess(deleteExample.isSuccess ? t('constants:modalMessages.successDelete') : '');

    const goToDetailPage = useGoToDetailPage({ extraConditions: access.ID.view });

    const onDelete = useCallback(
        (rows?: { original: Example }[]) => {
            const id = rows?.[0]?.original?.id;
            if (!id) return;

            popupDispatch({
                type: ActionType.Delete,
                payload: {
                    title: t('<namespace>:deleteTitle'),
                    popupAction: ActionEnum.DELETE,
                    onAction: () => deleteExample.mutateAsync(id),
                    children: <p>{t('<namespace>:deleteMessage')}</p>,
                },
            });
        },
        [ActionEnum.DELETE, deleteExample, popupDispatch, t]
    );

    const tooltipItems = useMemo<TooltipItem[]>(
        () => [
            { type: 'edit', text: t('<namespace>:edit'), action: goToDetailPage, isDisable: !access.ID.edit },
            { type: 'delete', text: t('<namespace>:delete'), action: onDelete, isDisable: !access.ID.delete },
        ],
        [access.ID.edit, access.ID.delete, goToDetailPage, onDelete, t]
    );

    return (
        <ListBuilder<Example>
            access={access}
            searchHook={useSearchExamples}
            metaHook={useExampleMeta}
            tooltipItems={tooltipItems}
            title={t('<namespace>:listTitle')}
            canViewDetailPage={access.ID.view}
        >
            <ActionPopup popupState={popupState} popupDispatch={popupDispatch} />
        </ListBuilder>
    );
};

export default ExampleList;
```

## Custom navigation to detail (without useGoToDetailPage)

```typescript
import { useRouter } from 'next/router';

const { push } = useRouter();

const tooltipItems: TooltipItem[] = [{
    type: 'edit',
    text: 'Open',
    action: rows => {
        const id = rows?.[0]?.original?.id;
        if (id) push(`/<section>/<entity>/${id}`);
    },
    isDisable: !access.ID.view,
}];
```

## Mass delete (headerInner)

```typescript
import { Table } from '@tanstack/react-table';
import { Button, Layout, scale } from '@scripts/gds';

const massDelete = useMassDeleteExamples();

const headerInner = (table: Table<Example>) => (
    <Layout type="flex" gap={scale(2)} css={{ marginRight: scale(2) }}>
        <Button
            theme="dangerous"
            onClick={() => massDelete.mutateAsync({
                ids: table.getSelectedRowModel().flatRows.map(r => r.original.id),
            })}
            disabled={table.getSelectedRowModel().flatRows.length === 0}
        >
            {t('<namespace>:massDelete')}
        </Button>
    </Layout>
);

// In ListBuilder:
<ListBuilder headerInner={headerInner} /* ... */ />
```

## autoFiltersProps

Filter grid layout:

```typescript
<ListBuilder
    autoFiltersProps={{ layoutCols: { xxxl: 3, md: 2, sm: 1 } }}
    /* ... */
/>
```

## Overriding access for list

When create/edit/delete should not appear in ListBuilder UI:

```typescript
const listAccess = useMemo(
    () => ({
        ...access,
        ID: { ...access.ID, create: false, edit: false, delete: false },
    }),
    [access]
);

<ListBuilder access={listAccess} /* ... */ />
```

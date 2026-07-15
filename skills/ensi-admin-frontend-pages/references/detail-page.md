# Detail page — structure and template

## File structure

```
pages/<section>/<entity>/[id].tsx
views/<section>/<entity>/[id]/
├── index.tsx              # main component (form inside)
├── MainData.tsx           # tab: main fields
├── Additional.tsx         # tab: additional data (optional)
├── Aside.tsx              # sidebar (optional)
├── PageControls.tsx       # Save/Apply/Close buttons (optional)
└── scripts/
    ├── hooks/
    │   ├── useFormData.ts
    │   └── useFormSubmit.ts
    └── types.ts
```

For create pages, a `CREATE_PARAM` query param is sometimes used instead of `[id]` — check existing pages in the section.

## pages/[id].tsx

```typescript
import { GetServerSidePropsContext } from 'next';

import getCommonData from '@scripts/getCommonData';

export { default } from '@views/<section>/<entity>/[id]';

export async function getServerSideProps(context: GetServerSidePropsContext) {
    const commonData = await getCommonData(context, ['<i18n-namespace>']);
    return { props: { ...commonData } };
}
```

## index.tsx — detail skeleton

```typescript
import { Tabs } from '@ensi-platform/core-components';
import { useTranslation } from 'next-i18next';
import { useRouter } from 'next/router';
import { useMemo, useRef } from 'react';
import * as Yup from 'yup';

import { useEntity, usePatchEntity } from '@api/<domain>';
import { useError, useSuccess } from '@context/modal';
import FormWrapper from '@components/FormWrapper';
import PageControls from '@components/PageControls';
import { PageTemplate } from '@components/PageTemplate';
import PageWrapper from '@components/PageWrapper';
import { RedirectMethods } from '@scripts/enums';
import { Layout, scale } from '@scripts/gds';
import { isPageNotFound } from '@scripts/helpers';
import { useTabs } from '@scripts/hooks/useTabs';

import { useEntityAccess } from '../useEntityAccess';
import MainData from './MainData';

const EntityDetail = () => {
    const { t } = useTranslation(['common', '<namespace>', 'constants']);
    const { query: { id }, push } = useRouter();
    const entityId = +`${id}`;

    const { data, isFetching: isLoading, error } = useEntity({ id: entityId }, Number.isInteger(entityId) && entityId > 0);
    const patchEntity = usePatchEntity();
    const { access, isIDForbidden } = useEntityAccess();
    const { getTabsProps } = useTabs();
    const redirectAfterSave = useRef(false);

    useError(error);
    useError(patchEntity.error);
    useSuccess(patchEntity.isSuccess ? t('constants:modalMessages.successUpdate') : '');

    const entity = data?.data;
    const title = `${t('<namespace>:detailTitle')} ${entity?.name || id || ''}`;
    const isNotFound = isPageNotFound({ id: entityId, error });

    const initialValues = useMemo(
        () => ({
            name: entity?.name || '',
            // ... other fields
        }),
        [entity]
    );

    return (
        <PageWrapper
            title={title}
            isLoading={isLoading || patchEntity.isPending}
            isForbidden={isIDForbidden}
            isNotFound={isNotFound}
        >
            <FormWrapper
                disabled={!access.ID.edit}
                initialValues={initialValues}
                enableReinitialize
                validationSchema={Yup.object().shape({
                    name: Yup.string().required(t('constants:errorMessages.required')),
                })}
                onSubmit={async vals => {
                    await patchEntity.mutateAsync({ id: entityId, ...vals });

                    if (redirectAfterSave.current) {
                        return { method: RedirectMethods.push, redirectPath: '/<section>/<entity>' };
                    }
                    return {
                        method: RedirectMethods.replace,
                        redirectPath: `/<section>/<entity>/${entityId}`,
                    };
                }}
            >
                <PageTemplate
                    backlink={{ href: '/<section>/<entity>', text: t('common:control.back') }}
                    h1={title}
                    customChildren
                    controls={
                        <PageControls access={access} gap={scale(1)}>
                            <PageControls.Close onClick={() => push('/<section>/<entity>')} />
                            <PageControls.Apply onClick={() => { redirectAfterSave.current = false; }} />
                            <PageControls.Save onClick={() => { redirectAfterSave.current = true; }} />
                        </PageControls>
                    }
                >
                    <Layout cols={1} css={{ flexGrow: 2 }}>
                        <Tabs {...getTabsProps()}>
                            <Tabs.Tab title={t('<namespace>:tabs.main')} id="0">
                                <MainData />
                            </Tabs.Tab>
                        </Tabs>
                    </Layout>
                </PageTemplate>
            </FormWrapper>
        </PageWrapper>
    );
};

export default EntityDetail;
```

## MainData.tsx — tab fields

```typescript
import { FormField } from '@ensi-platform/core-components';
import { useTranslation } from 'next-i18next';

import { Layout, scale } from '@scripts/gds';

const MainData = () => {
    const { t } = useTranslation('<namespace>');

    return (
        <Layout cols={2} gap={scale(3)} align="end">
            <Layout.Item col={{ xxxl: 1, xxs: 2 }}>
                <FormField name="name" label={t('name')} />
            </Layout.Item>
            <Layout.Item col={2}>
                <FormField name="description" label={t('description')} />
            </Layout.Item>
        </Layout>
    );
};

export default MainData;
```

## Rules

1. **Form in index.tsx** — do not create a full-page `Form.tsx`
2. **Tabs** — content in separate files (`MainData.tsx`), but inside `FormWrapper`
3. **Aside** — `DescriptionList` with ID, dates (`getDefaultDates`), read-only fields
4. **PageControls** — Save (redirect to list), Apply (stay), Close
5. **Nested entities** in tabs — separate API hooks, `enabled` by parent id
6. **404** — `isPageNotFound({ id, error })`, do not render form on not found

## Create vs Edit

- Edit: `useEntity({ id })`, `enabled: isDetailIdValid(id)`
- Create: separate route or `CREATE_PARAM` in query — check analogs in section `views/`
- Create: `useCreateEntity` + redirect to detail on success

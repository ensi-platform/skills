# Layout in admin-gui

## Layout levels

### 1. Application (`pages/_app.tsx`)

After auth: `Header` → `SidebarContainer` → page → `Footer`.

Pages are not wrapped in `withLayout`.

### 2. Page (`PageWrapper`)

```typescript
import PageWrapper from '@components/PageWrapper';

<PageWrapper
    title={pageTitle}
    isLoading={isLoading}
    isNotFound={isNotFound}
    isForbidden={isForbidden}
>
    {children}
</PageWrapper>
```

### 3. Content (`PageTemplate`)

```typescript
import { PageTemplate } from '@components/PageTemplate';

<PageTemplate
    backlink={{ text: t('common:control.back'), href: '/list-url' }}
    controls={<PageControls />}
    aside={<Aside />}
    h1={title}
    customChildren={false}  // true — skip Block.Body wrapper
>
    {children}
</PageTemplate>
```

| Prop | Purpose |
|------|---------|
| `backlink` | Back button; without `href` — `router.back()` |
| `controls` | `PageControls` (Save, Apply, Close) |
| `aside` | Sidebar; on mobile — moves to top |
| `customChildren` | `true` — do not wrap in `Block.Body` |

## GDS Layout — field grid

```typescript
import { Layout, scale } from '@scripts/gds';
```

### Two columns (form)

```typescript
<Layout cols={2} gap={scale(3)} align="end">
    <Layout.Item col={{ xxxl: 1, xxs: 2 }}>
        <FormField name="code" label={t('code')} />
    </Layout.Item>
    <Layout.Item col={{ xxxl: 1, xxs: 2 }}>
        <FormField name="name" label={t('name')} />
    </Layout.Item>
    <Layout.Item col={2}>
        <FormField name="description" label={t('description')} />
    </Layout.Item>
</Layout>
```

### Single column (tab)

```typescript
<Layout cols={1}>
    <Layout.Item><FormField name="name" label={t('name')} /></Layout.Item>
    <Layout.Item><FormField name="email" label={t('email')} /></Layout.Item>
</Layout>
```

### Responsive

```typescript
<Layout cols={{ xxxl: 2, xs: 1 }} gap={scale(2)}>
    ...
</Layout>
```

### Flex (buttons, toolbar)

```typescript
<Layout type="flex" gap={scale(1)}>
    <PageControls.Save />
    <PageControls.Apply />
</Layout>
```

## When to use what

| Task | Component |
|------|-----------|
| Page shell, loading/404/forbidden | `PageWrapper` |
| Back + controls + aside + h1 | `PageTemplate` |
| Form fields, tab blocks | `Layout` + `Layout.Item` |
| Button row | `Layout type="flex"` |
| Header/Sidebar | do not touch — in `_app.tsx` |

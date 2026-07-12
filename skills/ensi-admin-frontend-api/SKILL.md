---
name: ensi-admin-frontend-api
description: API layer for Ensi admin-gui — React Query hooks, domain types, useAuthApiClient. Use when adding :search, :meta, CRUD endpoints, creating src/api modules, mutations with invalidateQueries.
compatibility: "Ensi admin-gui: useAuthApiClient, @tanstack/react-query, types in src/api/<domain>/"
---

# Ensi Admin API

This skill covers the API layer in **Ensi admin-gui**: React Query hooks on top of `useAuthApiClient`, types in `src/api/`.

Types and hooks are written manually from the backend OpenAPI contract.

## Module structure

```
src/api/<domain>/
├── index.ts              # export * from './entity', './types'
├── <entity>.ts           # hooks useSearch*, use*Meta, use*, usePatch*, useDelete*
└── types/
    ├── index.ts
    └── <entity>.ts       # Entity, *Request, *Response, *FillableProperties
```

Large domains group multiple entities under one `src/api/<domain>/` folder.

Shared types: `@api/common/types` — `CommonResponse`, `CommonSearchParams`, `Meta`, `FetchError`.

## Base types

```typescript
// @api/common/types
CommonResponse<T>           // { data: T, meta?: ... }
CommonSearchParams<F, S>    // filter, sort, pagination, include
Meta                        // fields, filters, sort for ListBuilder
FetchError                  // API error (status, message)
```

Backend `Meta` type is built via skill **ensi-meta** (`ModelMetaResource`).

## useAuthApiClient

All requests go through the hook, not directly in components:

```typescript
import { useAuthApiClient } from '@api/hooks/useAuthApiClient';

const apiClient = useAuthApiClient();
apiClient.get(url, config);
apiClient.post(url, { data });
apiClient.patch(url, { data });
apiClient.delete(url);
```

## Endpoint patterns

| Operation | Method | URL |
|-----------|--------|-----|
| Search (list) | POST | `<domain>/<entity>:search` |
| Meta (fields/filters) | GET | `<domain>/<entity>:meta` |
| Detail | GET | `<domain>/<entity>/{id}` |
| Create | POST | `<domain>/<entity>` |
| Update | PATCH | `<domain>/<entity>/{id}` |
| Delete | DELETE | `<domain>/<entity>/{id}` |
| Mass delete | POST | `<domain>/<entity>:mass-delete` |

Example: `catalog/products:search`, `orders/items:meta`.

## QueryKeys

Define in an object at the top of the file:

```typescript
const QueryKeys = {
    searchEntities: (data?: SearchEntitiesRequest) =>
        data ? ['search-entities', data] : ['search-entities'],
    getEntitiesMeta: (lng: string) => ['get-entities-meta', lng],
    getEntity: (id?: number | string) => (id ? ['get-entity', id] : ['get-entity']),
};
```

## Search hook (:search)

Signature for `ListBuilder.searchHook` — hook accepts `data` (search params) and `enabled`:

```typescript
export const useSearchEntities = (data: SearchEntitiesRequest, enabled = true) => {
    const apiClient = useAuthApiClient();

    return useQuery<SearchEntitiesResponse, FetchError>({
        queryKey: QueryKeys.searchEntities(data),
        queryFn: () => apiClient.post(`${API_URL}:search`, { data }),
        enabled,
    });
};
```

## Meta hook (:meta)

For `ListBuilder.metaHook`. Language goes in queryKey and header:

```typescript
export const useEntitiesMeta = (enabled = true) => {
    const apiClient = useAuthApiClient();
    const { i18n } = useTranslation();

    return useQuery<CommonResponse<Meta>, FetchError>({
        queryKey: QueryKeys.getEntitiesMeta(i18n.language),
        queryFn: () => apiClient.get(`${API_URL}:meta`, { headers: { Language: i18n.language } }),
        enabled,
    });
};
```

## Detail hook (GET by id)

```typescript
export const useEntity = ({ id }: { id: number | string }, enabled = true) => {
    const apiClient = useAuthApiClient();

    return useQuery<EntityResponse, FetchError>({
        queryKey: QueryKeys.getEntity(id),
        queryFn: () => apiClient.get(`${API_URL}/${id}`),
        enabled: isDetailIdValid(id) && enabled,
    });
};
```

`isDetailIdValid` — from `@scripts/helpers`.

## Mutations

### Create

```typescript
export const useCreateEntity = () => {
    const queryClient = useQueryClient();
    const apiClient = useAuthApiClient();

    return useMutation<EntityResponse, FetchError, CreateEntityRequest>({
        mutationFn: data => apiClient.post(API_URL, { data }),
        onSuccess: () => {
            queryClient.invalidateQueries({ queryKey: QueryKeys.searchEntities() });
        },
    });
};
```

### Patch

```typescript
export const usePatchEntity = () => {
    const queryClient = useQueryClient();
    const apiClient = useAuthApiClient();

    return useMutation<EntityResponse, FetchError, { id: number | string } & PatchEntityRequest>({
        mutationFn: ({ id, ...data }) => apiClient.patch(`${API_URL}/${id}`, { data }),
        onSuccess: response => {
            queryClient.invalidateQueries({ queryKey: QueryKeys.searchEntities() });
            queryClient.setQueryData(QueryKeys.getEntity(response.data.id), response);
        },
    });
};
```

### Delete / Mass delete

```typescript
export const useDeleteEntity = () => {
    const queryClient = useQueryClient();
    const apiClient = useAuthApiClient();

    return useMutation<CommonResponse<null>, FetchError, number | string>({
        mutationFn: id => apiClient.delete(`${API_URL}/${id}`),
        onSuccess: (_, id) => {
            queryClient.invalidateQueries({ queryKey: QueryKeys.searchEntities() });
            queryClient.invalidateQueries({ queryKey: QueryKeys.getEntity(id) });
        },
    });
};
```

## Typing (types/)

Project naming — **no** `I` prefix or `Type` suffix:

```typescript
export interface Entity { id: number; name: string; /* ... */ }
export interface SearchEntitiesRequest { filter?: EntityFilter; sort?: string[]; pagination?: OffsetPaginationQuery }
export type SearchEntitiesResponse = CommonResponse<Entity[]>;
export interface EntityForPatch { name?: string; }
export type PatchEntityRequest = EntityForPatch;
```

Request/response types live next to the entity in `types/<entity>.ts`, re-exported via `types/index.ts`.

## Workflow: new API domain

1. Review backend OpenAPI (skill **ensi-openapi**)
2. Create `types/<entity>.ts` — entity, filter, request/response
3. Create `<entity>.ts` — QueryKeys + hooks
4. Add export to domain `index.ts`
5. Wire in view — skill **ensi-admin-frontend-pages**

## Workflow: new endpoint in existing domain

1. Extend types in `types/`
2. Add hook in `<entity>.ts`
3. `invalidateQueries` / `setQueryData` for related keys
4. Update consumers in `views/`

## Constraints

- No `fetch` / `axios` directly in `views/` or `components/`
- No `useAuthApiClient` outside `src/api/` (except rare shared hooks)
- No `I*` prefixes / `*Type` suffixes for types — not used in admin-gui
- Mutations must invalidate the related search query
- Backend contract is the source of truth; on mismatch — check service OpenAPI

## Additional resources

- [query-mutation-examples.md](references/query-mutation-examples.md) — full module example

# Query/mutation examples — full module

## types/entity.ts (fragment)

```typescript
import type { CommonResponse, CommonSearchParams } from '@api/common/types';

export interface Entity {
    id: number;
    name?: string;
    code?: string;
    created_at?: string;
    updated_at?: string;
}

export interface EntityFilter {
    name_like?: string;
    code?: string;
}

export interface SearchEntitiesRequest extends CommonSearchParams<EntityFilter> {}

export type SearchEntitiesResponse = CommonResponse<Entity[]>;
export type EntityResponse = CommonResponse<Entity>;

export interface CreateEntityRequest {
    name: string;
    code: string;
}

export interface PatchEntityRequest {
    name?: string;
    code?: string;
}
```

## entity.ts — full CRUD

```typescript
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { useTranslation } from 'next-i18next';

import { CommonResponse, type FetchError, Meta } from '@api/common/types';
import { useAuthApiClient } from '@api/hooks/useAuthApiClient';
import { isDetailIdValid } from '@scripts/helpers';

import {
    CreateEntityRequest,
    EntityResponse,
    PatchEntityRequest,
    SearchEntitiesRequest,
    SearchEntitiesResponse,
} from './types';

const API_URL = '<domain>/<entity>';

const QueryKeys = {
    searchEntities: (data?: SearchEntitiesRequest) =>
        data ? ['search-entities', data] : ['search-entities'],
    getEntitiesMeta: (lng: string) => ['get-entities-meta', lng],
    getEntity: (id?: number | string) => (id ? ['get-entity', id] : ['get-entity']),
};

export const useSearchEntities = (data: SearchEntitiesRequest, enabled = true) => {
    const apiClient = useAuthApiClient();

    return useQuery<SearchEntitiesResponse, FetchError>({
        queryKey: QueryKeys.searchEntities(data),
        queryFn: () => apiClient.post(`${API_URL}:search`, { data }),
        enabled,
    });
};

export const useEntitiesMeta = (enabled = true) => {
    const apiClient = useAuthApiClient();
    const { i18n } = useTranslation();

    return useQuery<CommonResponse<Meta>, FetchError>({
        queryKey: QueryKeys.getEntitiesMeta(i18n.language),
        queryFn: () => apiClient.get(`${API_URL}:meta`, { headers: { Language: i18n.language } }),
        enabled,
    });
};

export const useEntity = ({ id }: { id: number | string }, enabled = true) => {
    const apiClient = useAuthApiClient();

    return useQuery<EntityResponse, FetchError>({
        queryKey: QueryKeys.getEntity(id),
        queryFn: () => apiClient.get(`${API_URL}/${id}`),
        enabled: isDetailIdValid(id) && enabled,
    });
};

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

export const useMassDeleteEntities = () => {
    const queryClient = useQueryClient();
    const apiClient = useAuthApiClient();

    return useMutation<CommonResponse<null>, FetchError, { ids: number[] }>({
        mutationFn: data => apiClient.post(`${API_URL}:mass-delete`, { data }),
        onSuccess: () => {
            queryClient.invalidateQueries({ queryKey: QueryKeys.searchEntities() });
        },
    });
};
```

## index.ts — re-exports

```typescript
export * from './entity';
export * from './types';
```

## Error handling in views

```typescript
import { useError, useSuccess } from '@context/modal';

const mutation = usePatchEntity();
useError(mutation.error);
useSuccess(mutation.isSuccess ? t('constants:modalMessages.successUpdate') : '');
```

## Search request — typical structure

```typescript
const searchParams: SearchEntitiesRequest = {
    filter: { name_like: 'test' },
    sort: ['-created_at'],
    pagination: { limit: 20, offset: 0 },
};
```

Filters match backend meta fields (`name_like` for `Field::text` with `filterLike()`).

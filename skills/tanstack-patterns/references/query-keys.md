# TanStack Query Key Conventions

**Kategori:** Query
**Etki:** HIGH
**Etiketler:** `query-key`, `cache`, `invalidation`

## Query Key Factory Pattern

```tsx
// lib/query-keys.ts
export const queryKeys = {
  // Users
  users: {
    all: ['users'] as const,
    lists: () => [...queryKeys.users.all, 'list'] as const,
    list: (filters: UserFilters) => [...queryKeys.users.lists(), filters] as const,
    details: () => [...queryKeys.users.all, 'detail'] as const,
    detail: (id: string) => [...queryKeys.users.details(), id] as const,
  },

  // Projects
  projects: {
    all: ['projects'] as const,
    lists: () => [...queryKeys.projects.all, 'list'] as const,
    list: (filters?: ProjectFilters) => [...queryKeys.projects.lists(), filters] as const,
    details: () => [...queryKeys.projects.all, 'detail'] as const,
    detail: (id: string) => [...queryKeys.projects.details(), id] as const,
    tasks: (projectId: string) => [...queryKeys.projects.detail(projectId), 'tasks'] as const,
  },

  // Tasks
  tasks: {
    all: ['tasks'] as const,
    lists: () => [...queryKeys.tasks.all, 'list'] as const,
    list: (filters: TaskFilters) => [...queryKeys.tasks.lists(), filters] as const,
    detail: (id: string) => [...queryKeys.tasks.all, 'detail', id] as const,
  },
} as const
```

## Kullanım

```tsx
// Query
const { data: user } = useQuery({
  queryKey: queryKeys.users.detail(userId),
  queryFn: () => api.getUser(userId),
})

// Liste query
const { data: tasks } = useQuery({
  queryKey: queryKeys.tasks.list({ status: 'active', page: 1 }),
  queryFn: () => api.getTasks({ status: 'active', page: 1 }),
})

// Nested resource
const { data: projectTasks } = useQuery({
  queryKey: queryKeys.projects.tasks(projectId),
  queryFn: () => api.getProjectTasks(projectId),
})
```

## Invalidation Patterns

```tsx
const queryClient = useQueryClient()

// Tek bir query invalidate
queryClient.invalidateQueries({
  queryKey: queryKeys.users.detail(userId),
})

// Tüm user list'leri invalidate
queryClient.invalidateQueries({
  queryKey: queryKeys.users.lists(),
})

// Tüm users namespace'i invalidate
queryClient.invalidateQueries({
  queryKey: queryKeys.users.all,
})

// Exact match
queryClient.invalidateQueries({
  queryKey: queryKeys.tasks.list({ status: 'active', page: 1 }),
  exact: true,
})
```

## Query Key Hierarchy

```
['users']                              # users.all
['users', 'list']                      # users.lists()
['users', 'list', { status: 'active' }] # users.list({ status: 'active' })
['users', 'detail']                    # users.details()
['users', 'detail', '123']             # users.detail('123')
```

Invalidation hierarchy:
- `invalidate(['users'])` → Tüm user query'leri
- `invalidate(['users', 'list'])` → Tüm user list'ler
- `invalidate(['users', 'detail', '123'])` → Sadece user 123

## Yanlış Kullanımlar

```tsx
// YANLIŞ - String key
useQuery({ queryKey: 'users' })

// YANLIŞ - Tutarsız key yapısı
useQuery({ queryKey: ['user', id] })      // Bir yerde
useQuery({ queryKey: ['users', id] })     // Başka yerde

// YANLIŞ - Object order
useQuery({ queryKey: ['tasks', { page: 1, status: 'active' }] })
useQuery({ queryKey: ['tasks', { status: 'active', page: 1 }] })
// Bu iki key FARKLI kabul edilir!
```

## İlgili Kurallar

- [query-mutations.md](query-mutations.md)
- [query-prefetching.md](query-prefetching.md)

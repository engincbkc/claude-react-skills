# TanStack Router Search Params

**Kategori:** Router
**Etki:** HIGH
**Etiketler:** `search-params`, `zod`, `validation`

## Type-Safe Search Params

```tsx
// routes/tasks.tsx
import { createFileRoute } from '@tanstack/react-router'
import { z } from 'zod'

// Search params şeması
const searchSchema = z.object({
  page: z.number().default(1),
  filter: z.enum(['all', 'active', 'completed']).default('all'),
  search: z.string().optional(),
  sortBy: z.enum(['createdAt', 'title', 'priority']).default('createdAt'),
  sortOrder: z.enum(['asc', 'desc']).default('desc'),
})

type TaskSearch = z.infer<typeof searchSchema>

export const Route = createFileRoute('/tasks')({
  validateSearch: searchSchema,
  component: TasksPage,
})

function TasksPage() {
  // Type-safe search params
  const { page, filter, search, sortBy, sortOrder } = Route.useSearch()

  return (
    <div>
      <p>Page: {page}</p>
      <p>Filter: {filter}</p>
      <p>Search: {search ?? 'none'}</p>
    </div>
  )
}
```

## Search Params Güncelleme

```tsx
function TasksPage() {
  const search = Route.useSearch()
  const navigate = Route.useNavigate()

  // Tek param güncelle
  const setFilter = (filter: TaskSearch['filter']) => {
    navigate({
      search: (prev) => ({ ...prev, filter, page: 1 }),  // Filter değişince page reset
    })
  }

  // Birden fazla param güncelle
  const setSort = (sortBy: TaskSearch['sortBy'], sortOrder: TaskSearch['sortOrder']) => {
    navigate({
      search: (prev) => ({ ...prev, sortBy, sortOrder }),
    })
  }

  // Search temizle
  const clearSearch = () => {
    navigate({
      search: { page: 1, filter: 'all', sortBy: 'createdAt', sortOrder: 'desc' },
    })
  }

  return (
    <div>
      <select
        value={search.filter}
        onChange={(e) => setFilter(e.target.value as TaskSearch['filter'])}
      >
        <option value="all">All</option>
        <option value="active">Active</option>
        <option value="completed">Completed</option>
      </select>
    </div>
  )
}
```

## Search Params ile React Query

```tsx
function TasksPage() {
  const { page, filter, search, sortBy, sortOrder } = Route.useSearch()

  // Search params query key'e dahil
  const { data, isLoading } = useQuery({
    queryKey: ['tasks', { page, filter, search, sortBy, sortOrder }],
    queryFn: () => api.getTasks({ page, filter, search, sortBy, sortOrder }),
  })

  return (...)
}
```

## Zod Transform ile Parsing

```tsx
const searchSchema = z.object({
  // String'den number'a transform
  page: z.coerce.number().default(1),

  // Comma-separated string'den array'e
  tags: z.string()
    .transform(s => s.split(',').filter(Boolean))
    .default(''),

  // Boolean parsing
  showArchived: z.enum(['true', 'false'])
    .transform(v => v === 'true')
    .default('false'),

  // Date parsing
  startDate: z.string()
    .transform(s => new Date(s))
    .optional(),
})
```

## URL State Sync Pattern

```tsx
// Custom hook for URL-synced state
function useSearchParam<T extends keyof TaskSearch>(key: T) {
  const search = Route.useSearch()
  const navigate = Route.useNavigate()

  const value = search[key]

  const setValue = useCallback((newValue: TaskSearch[T]) => {
    navigate({
      search: (prev) => ({ ...prev, [key]: newValue }),
    })
  }, [navigate, key])

  return [value, setValue] as const
}

// Kullanım
function FilterBar() {
  const [filter, setFilter] = useSearchParam('filter')

  return (
    <select value={filter} onChange={(e) => setFilter(e.target.value)}>
      ...
    </select>
  )
}
```

## İlgili Kurallar

- [router-navigation.md](router-navigation.md)
- [query-keys.md](query-keys.md)

# TanStack Router Navigation

**Kategori:** Router
**Etki:** HIGH
**Etiketler:** `navigation`, `link`, `type-safe`

## Link Component

```tsx
import { Link } from '@tanstack/react-router'

// Basit link
<Link to="/dashboard">Dashboard</Link>

// Params ile
<Link
  to="/dashboard/$projectId"
  params={{ projectId: '123' }}
>
  Project
</Link>

// Search params ile
<Link
  to="/tasks"
  search={{ filter: 'active', page: 1 }}
>
  Active Tasks
</Link>

// Active state styling
<Link
  to="/dashboard"
  className={({ isActive }) =>
    isActive ? 'text-primary font-bold' : 'text-muted-foreground'
  }
>
  Dashboard
</Link>

// Pending state (navigation sırasında)
<Link
  to="/dashboard"
  className={({ isActive, isPending }) =>
    isPending ? 'opacity-50' : isActive ? 'font-bold' : ''
  }
>
  Dashboard
</Link>
```

## Programmatic Navigation

```tsx
import { useNavigate } from '@tanstack/react-router'

function Component() {
  const navigate = useNavigate()

  // Basit navigation
  const goToDashboard = () => {
    navigate({ to: '/dashboard' })
  }

  // Params ile
  const goToProject = (projectId: string) => {
    navigate({
      to: '/dashboard/$projectId',
      params: { projectId },
    })
  }

  // Search params ile
  const goToFilteredTasks = () => {
    navigate({
      to: '/tasks',
      search: { filter: 'completed', page: 1 },
    })
  }

  // Relative navigation
  const updateSearch = () => {
    navigate({
      to: '.',  // Current route
      search: (prev) => ({ ...prev, page: prev.page + 1 }),
    })
  }

  // Replace (history'ye ekleme)
  const replaceRoute = () => {
    navigate({
      to: '/dashboard',
      replace: true,
    })
  }
}
```

## Route-Specific Navigation

```tsx
// routes/tasks.tsx
export const Route = createFileRoute('/tasks')({
  component: TasksPage,
})

function TasksPage() {
  // Route'a özgü navigate - type-safe
  const navigate = Route.useNavigate()

  const updateFilter = (filter: string) => {
    navigate({
      search: (prev) => ({ ...prev, filter }),
    })
  }

  return (...)
}
```

## Router Instance Navigation

```tsx
import { router } from '@/router'

// Component dışında navigation (API calls, utils)
export async function handleLogout() {
  await api.logout()
  router.navigate({ to: '/login' })
}

// Invalidate and navigate
export async function handleSave(data: FormData) {
  await api.save(data)
  router.invalidate()  // Loader'ları yeniden çalıştır
  router.navigate({ to: '/success' })
}
```

## Preloading

```tsx
// Hover'da preload
<Link to="/dashboard" preload="intent">
  Dashboard
</Link>

// Render'da preload
<Link to="/dashboard" preload="render">
  Dashboard
</Link>

// Preload disabled
<Link to="/dashboard" preload={false}>
  Dashboard
</Link>
```

## İlgili Kurallar

- [router-file-structure.md](router-file-structure.md)
- [router-search-params.md](router-search-params.md)

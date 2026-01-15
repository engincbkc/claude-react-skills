---
name: tanstack-patterns
description: TanStack Router ve TanStack Query (React Query) best practices. Routing, data fetching, caching, mutations veya server state yönetimi gerektiğinde kullan.
---

# TanStack Patterns

Bu skill TanStack Router ve TanStack Query kullanım kalıplarını içerir.

## TanStack Router

### File-Based Routing Yapısı

```
src/routes/
├── __root.tsx          # Root layout
├── index.tsx           # / route
├── _auth.tsx           # Auth layout (prefix _)
├── _auth/
│   ├── login.tsx       # /login
│   └── register.tsx    # /register
├── dashboard.tsx       # Dashboard layout
└── dashboard/
    ├── index.tsx       # /dashboard
    ├── $projectId.tsx  # /dashboard/:projectId (dynamic)
    └── settings.tsx    # /dashboard/settings
```

### Route Tanımlama

```tsx
// routes/dashboard/$projectId.tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/dashboard/$projectId')({
  // Route params validation
  parseParams: (params) => ({
    projectId: params.projectId,
  }),

  // Data loading
  loader: async ({ params }) => {
    return fetchProject(params.projectId)
  },

  // Loading UI
  pendingComponent: () => <ProjectSkeleton />,

  // Error UI
  errorComponent: ({ error }) => <ProjectError error={error} />,

  component: ProjectPage,
})

function ProjectPage() {
  const { projectId } = Route.useParams()
  const project = Route.useLoaderData()

  return <ProjectView project={project} />
}
```

### Search Params (Query String)

```tsx
// Type-safe search params
import { z } from 'zod'

const searchSchema = z.object({
  page: z.number().default(1),
  filter: z.enum(['all', 'active', 'completed']).default('all'),
  search: z.string().optional(),
})

export const Route = createFileRoute('/tasks')({
  validateSearch: searchSchema,
  component: TasksPage,
})

function TasksPage() {
  const { page, filter, search } = Route.useSearch()
  const navigate = Route.useNavigate()

  // Search params güncelleme
  const setFilter = (newFilter: string) => {
    navigate({
      search: (prev) => ({ ...prev, filter: newFilter, page: 1 }),
    })
  }

  return (...)
}
```

### Navigation

```tsx
import { Link, useNavigate } from '@tanstack/react-router'

// Declarative navigation
<Link
  to="/dashboard/$projectId"
  params={{ projectId: '123' }}
  search={{ tab: 'settings' }}
  className={({ isActive }) => isActive ? 'active' : ''}
>
  Project
</Link>

// Programmatic navigation
const navigate = useNavigate()

// Basit
navigate({ to: '/dashboard' })

// Params ile
navigate({
  to: '/dashboard/$projectId',
  params: { projectId: '123' },
})

// Search params ile
navigate({
  to: '/tasks',
  search: { filter: 'active', page: 1 },
})

// Relative navigation
navigate({ to: '.', search: (prev) => ({ ...prev, page: 2 }) })
```

---

## TanStack Query (React Query)

### Query Temel Kullanım

```tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'

// Query Keys - Tutarlı naming convention
export const queryKeys = {
  projects: ['projects'] as const,
  project: (id: string) => ['projects', id] as const,
  projectTasks: (id: string) => ['projects', id, 'tasks'] as const,
  user: ['user'] as const,
}

// Query Hook
function useProject(projectId: string) {
  return useQuery({
    queryKey: queryKeys.project(projectId),
    queryFn: () => api.getProject(projectId),
    staleTime: 5 * 60 * 1000, // 5 dakika
  })
}

// Component'de kullanım
function ProjectPage({ projectId }: { projectId: string }) {
  const { data, isLoading, error } = useProject(projectId)

  if (isLoading) return <Skeleton />
  if (error) return <Error error={error} />

  return <ProjectView project={data} />
}
```

### Mutation Pattern

```tsx
function useUpdateProject() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (data: UpdateProjectInput) => api.updateProject(data),

    // Optimistic update
    onMutate: async (newData) => {
      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: queryKeys.project(newData.id) })

      // Snapshot previous value
      const previousProject = queryClient.getQueryData(queryKeys.project(newData.id))

      // Optimistically update
      queryClient.setQueryData(queryKeys.project(newData.id), (old) => ({
        ...old,
        ...newData,
      }))

      return { previousProject }
    },

    // Rollback on error
    onError: (err, newData, context) => {
      queryClient.setQueryData(
        queryKeys.project(newData.id),
        context?.previousProject
      )
    },

    // Refetch after success
    onSettled: (data, error, variables) => {
      queryClient.invalidateQueries({ queryKey: queryKeys.project(variables.id) })
    },
  })
}

// Kullanım
function ProjectForm({ project }: { project: Project }) {
  const updateProject = useUpdateProject()

  const onSubmit = (data: FormData) => {
    updateProject.mutate({ id: project.id, ...data })
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {updateProject.isPending && <Spinner />}
      {/* form fields */}
    </form>
  )
}
```

### Parallel Queries

```tsx
// YANLIS - Sequential (waterfall)
const { data: user } = useQuery({ queryKey: ['user'], queryFn: fetchUser })
const { data: projects } = useQuery({
  queryKey: ['projects'],
  queryFn: fetchProjects,
  enabled: !!user, // user'a bağımlı değilse gereksiz
})

// DOGRU - Parallel
const userQuery = useQuery({ queryKey: ['user'], queryFn: fetchUser })
const projectsQuery = useQuery({ queryKey: ['projects'], queryFn: fetchProjects })

// Veya useQueries ile
const results = useQueries({
  queries: [
    { queryKey: ['user'], queryFn: fetchUser },
    { queryKey: ['projects'], queryFn: fetchProjects },
  ],
})
```

### Dependent Queries

```tsx
// User'a bağımlı projects query
const { data: user } = useQuery({
  queryKey: ['user'],
  queryFn: fetchUser,
})

const { data: projects } = useQuery({
  queryKey: ['projects', user?.id],
  queryFn: () => fetchUserProjects(user!.id),
  enabled: !!user?.id, // Sadece user varsa çalış
})
```

### Infinite Query (Pagination)

```tsx
function useInfiniteTasks() {
  return useInfiniteQuery({
    queryKey: ['tasks'],
    queryFn: ({ pageParam }) => api.getTasks({ cursor: pageParam }),
    initialPageParam: undefined as string | undefined,
    getNextPageParam: (lastPage) => lastPage.nextCursor,
    getPreviousPageParam: (firstPage) => firstPage.previousCursor,
  })
}

// Kullanım
function TaskList() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfiniteTasks()

  const allTasks = data?.pages.flatMap(page => page.items) ?? []

  return (
    <div>
      {allTasks.map(task => <TaskCard key={task.id} task={task} />)}

      {hasNextPage && (
        <button
          onClick={() => fetchNextPage()}
          disabled={isFetchingNextPage}
        >
          {isFetchingNextPage ? 'Loading...' : 'Load More'}
        </button>
      )}
    </div>
  )
}
```

### Query Prefetching

```tsx
// Router loader'da prefetch
export const Route = createFileRoute('/projects/$id')({
  loader: async ({ params, context }) => {
    // Ensure data is in cache
    await context.queryClient.ensureQueryData({
      queryKey: queryKeys.project(params.id),
      queryFn: () => api.getProject(params.id),
    })
  },
})

// Hover'da prefetch
function ProjectLink({ projectId }: { projectId: string }) {
  const queryClient = useQueryClient()

  const prefetch = () => {
    queryClient.prefetchQuery({
      queryKey: queryKeys.project(projectId),
      queryFn: () => api.getProject(projectId),
      staleTime: 60 * 1000,
    })
  }

  return (
    <Link
      to="/projects/$id"
      params={{ id: projectId }}
      onMouseEnter={prefetch}
    >
      View Project
    </Link>
  )
}
```

### Cache Configuration

```tsx
// QueryClient setup
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,        // 1 dakika
      gcTime: 5 * 60 * 1000,       // 5 dakika (eski cacheTime)
      retry: 1,
      refetchOnWindowFocus: false, // Production'da true olabilir
    },
  },
})
```

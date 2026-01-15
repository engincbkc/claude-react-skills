# TanStack Query Mutations

**Kategori:** Query
**Etki:** HIGH
**Etiketler:** `mutation`, `optimistic-update`, `cache`

## Temel Mutation

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function useCreateTask() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (data: CreateTaskInput) => api.createTask(data),

    onSuccess: () => {
      // İlgili query'leri invalidate et
      queryClient.invalidateQueries({ queryKey: queryKeys.tasks.lists() })
    },

    onError: (error) => {
      toast.error(`Failed to create task: ${error.message}`)
    },
  })
}

// Kullanım
function CreateTaskForm() {
  const createTask = useCreateTask()

  const onSubmit = (data: FormData) => {
    createTask.mutate(data)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {createTask.isPending && <Spinner />}
      <button type="submit" disabled={createTask.isPending}>
        Create
      </button>
    </form>
  )
}
```

## Optimistic Update Pattern

```tsx
function useUpdateTask() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (data: UpdateTaskInput) => api.updateTask(data),

    // Mutation başlamadan önce
    onMutate: async (newData) => {
      // Devam eden refetch'leri iptal et
      await queryClient.cancelQueries({
        queryKey: queryKeys.tasks.detail(newData.id)
      })

      // Mevcut veriyi snapshot al
      const previousTask = queryClient.getQueryData(
        queryKeys.tasks.detail(newData.id)
      )

      // Optimistic update
      queryClient.setQueryData(
        queryKeys.tasks.detail(newData.id),
        (old: Task) => ({ ...old, ...newData })
      )

      // Context olarak döndür (rollback için)
      return { previousTask }
    },

    // Hata durumunda rollback
    onError: (err, newData, context) => {
      if (context?.previousTask) {
        queryClient.setQueryData(
          queryKeys.tasks.detail(newData.id),
          context.previousTask
        )
      }
      toast.error('Update failed')
    },

    // Her durumda (success/error) refetch
    onSettled: (data, error, variables) => {
      queryClient.invalidateQueries({
        queryKey: queryKeys.tasks.detail(variables.id)
      })
    },
  })
}
```

## Liste Optimistic Update

```tsx
function useDeleteTask() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (taskId: string) => api.deleteTask(taskId),

    onMutate: async (taskId) => {
      await queryClient.cancelQueries({ queryKey: queryKeys.tasks.lists() })

      // Tüm liste cache'lerini bul ve güncelle
      const previousData = queryClient.getQueriesData({
        queryKey: queryKeys.tasks.lists()
      })

      queryClient.setQueriesData(
        { queryKey: queryKeys.tasks.lists() },
        (old: Task[] | undefined) => old?.filter(t => t.id !== taskId)
      )

      return { previousData }
    },

    onError: (err, taskId, context) => {
      // Tüm liste cache'lerini restore et
      context?.previousData.forEach(([queryKey, data]) => {
        queryClient.setQueryData(queryKey, data)
      })
    },

    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: queryKeys.tasks.lists() })
    },
  })
}
```

## Mutation with Async/Await

```tsx
function TaskActions({ task }: { task: Task }) {
  const updateTask = useUpdateTask()
  const deleteTask = useDeleteTask()

  const handleToggle = async () => {
    try {
      await updateTask.mutateAsync({
        id: task.id,
        completed: !task.completed,
      })
      toast.success('Task updated')
    } catch (error) {
      // Error handling (onError'da da yapılabilir)
    }
  }

  const handleDelete = async () => {
    if (!confirm('Delete this task?')) return

    try {
      await deleteTask.mutateAsync(task.id)
      toast.success('Task deleted')
    } catch (error) {
      // Error handling
    }
  }

  return (
    <div>
      <button onClick={handleToggle} disabled={updateTask.isPending}>
        {task.completed ? 'Mark Incomplete' : 'Mark Complete'}
      </button>
      <button onClick={handleDelete} disabled={deleteTask.isPending}>
        Delete
      </button>
    </div>
  )
}
```

## İlgili Kurallar

- [query-keys.md](query-keys.md)
- [query-prefetching.md](query-prefetching.md)

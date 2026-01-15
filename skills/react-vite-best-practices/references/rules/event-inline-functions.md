# Inline Function Anti-Pattern

**Kategori:** Event
**Etki:** MEDIUM
**Etiketler:** `inline-function`, `event-handler`, `re-render`

## Problem

Liste içinde inline arrow function kullanmak, her render'da yeni fonksiyon referansı oluşturur. Bu, memo'd child'ların gereksiz re-render'ına neden olur.

## Yanlış Kullanım

```tsx
// YANLIŞ - Her render'da yeni fonksiyon
function TaskList({ tasks, onDelete }: Props) {
  return (
    <ul>
      {tasks.map(task => (
        <TaskCard
          key={task.id}
          task={task}
          // Her render'da yeni fonksiyon referansı
          onDelete={() => onDelete(task.id)}
        />
      ))}
    </ul>
  )
}

// memo'lu TaskCard bile her render'da re-render olur
const TaskCard = memo(({ task, onDelete }: TaskCardProps) => (
  <div>
    {task.title}
    <button onClick={onDelete}>Delete</button>
  </div>
))
```

## Doğru Kullanım

### Pattern 1: Data Attribute

```tsx
function TaskList({ tasks, onDelete }: Props) {
  const handleDelete = (e: React.MouseEvent<HTMLButtonElement>) => {
    const taskId = e.currentTarget.dataset.taskId
    if (taskId) onDelete(taskId)
  }

  return (
    <ul>
      {tasks.map(task => (
        <TaskCard
          key={task.id}
          task={task}
          onDelete={handleDelete}  // Stable referans
        />
      ))}
    </ul>
  )
}

const TaskCard = memo(({ task, onDelete }: TaskCardProps) => (
  <div>
    {task.title}
    <button data-task-id={task.id} onClick={onDelete}>
      Delete
    </button>
  </div>
))
```

### Pattern 2: ID'yi Child'dan Geç

```tsx
function TaskList({ tasks, onDelete }: Props) {
  // useCallback ile stable referans
  const handleDelete = useCallback((taskId: string) => {
    onDelete(taskId)
  }, [onDelete])

  return (
    <ul>
      {tasks.map(task => (
        <TaskCard
          key={task.id}
          task={task}
          onDelete={handleDelete}
        />
      ))}
    </ul>
  )
}

const TaskCard = memo(({ task, onDelete }: TaskCardProps) => (
  <div>
    {task.title}
    <button onClick={() => onDelete(task.id)}>Delete</button>
    {/* Child içindeki inline OK - child zaten memo ile korunuyor */}
  </div>
))
```

### Pattern 3: Curried Function

```tsx
function TaskList({ tasks, onDelete }: Props) {
  const createDeleteHandler = useCallback(
    (taskId: string) => () => onDelete(taskId),
    [onDelete]
  )

  return (
    <ul>
      {tasks.map(task => (
        <TaskCard
          key={task.id}
          task={task}
          onDelete={createDeleteHandler(task.id)}
        />
      ))}
    </ul>
  )
}
```

## Ne Zaman Inline OK

```tsx
// ✅ Memo olmayan element'lerde OK
<button onClick={() => setCount(c => c + 1)}>+</button>

// ✅ Küçük liste (< 20 item) ve memo yok
{items.map(item => (
  <div key={item.id} onClick={() => select(item.id)}>
    {item.name}
  </div>
))}

// ✅ One-off event handler
<form onSubmit={(e) => {
  e.preventDefault()
  handleSubmit()
}}>
```

## İlgili Kurallar

- [render-usecallback.md](render-usecallback.md)
- [render-memoization.md](render-memoization.md)
- [event-data-attributes.md](event-data-attributes.md)

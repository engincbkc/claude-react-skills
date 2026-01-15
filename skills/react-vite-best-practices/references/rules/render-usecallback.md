# useCallback Kuralları

**Kategori:** Rendering
**Etki:** HIGH
**Etiketler:** `useCallback`, `referential-equality`, `memo`

## Problem

Fonksiyonlar her render'da yeni referans alır. Bu, memo'd child'ların gereksiz re-render'ına neden olur.

## Yanlış Kullanım

```tsx
// YANLIŞ - memo olmayan child'a useCallback
function Parent() {
  const handleClick = useCallback(() => {
    console.log('clicked')
  }, [])

  return <button onClick={handleClick}>Click</button>  // button memo değil, gereksiz
}

// YANLIŞ - Dependency'siz useCallback (useRef daha iyi)
const logMessage = useCallback(() => {
  console.log('Static message')
}, [])

// YANLIŞ - Her dependency değişiminde yenilenen
const handleSubmit = useCallback(() => {
  submitForm(formData)
}, [formData])  // formData her keystroke'da değişiyorsa anlamsız
```

## Doğru Kullanım

```tsx
// DOĞRU - memo'd child'a stable callback
const TaskCard = memo(({ task, onUpdate }: TaskCardProps) => (
  <div onClick={() => onUpdate(task.id)}>{task.title}</div>
))

function TaskList({ tasks }: TaskListProps) {
  const [, setTasks] = useState(tasks)

  // ✅ useCallback ile stable referans
  const handleUpdate = useCallback((taskId: string) => {
    setTasks(prev => prev.map(t =>
      t.id === taskId ? { ...t, updated: true } : t
    ))
  }, [])  // setTasks stable olduğu için dependency yok

  return (
    <div>
      {tasks.map(task => (
        <TaskCard
          key={task.id}
          task={task}
          onUpdate={handleUpdate}  // Stable referans
        />
      ))}
    </div>
  )
}
```

## useCallback vs Inline Function

```tsx
// Inline function OK - memo'd child yoksa
<button onClick={() => setCount(c => c + 1)}>
  Increment
</button>

// useCallback gerekli - memo'd child varsa
const increment = useCallback(() => setCount(c => c + 1), [])
<MemoizedButton onClick={increment}>Increment</MemoizedButton>
```

## useCallback + Dependency Patterns

```tsx
// Pattern 1: Functional update (dependency azaltma)
const handleAdd = useCallback((item: Item) => {
  setItems(prev => [...prev, item])  // prev kullanarak items'a bağımlılık yok
}, [])

// Pattern 2: useRef ile stable değerler
const latestValue = useRef(value)
latestValue.current = value

const handleSubmit = useCallback(() => {
  submitForm(latestValue.current)  // Dependency yok ama güncel değer
}, [])

// Pattern 3: Event handler factory
const createHandler = useCallback(
  (id: string) => () => {
    handleAction(id)
  },
  [handleAction]
)
```

## Ne Zaman useCallback Kullanılmalı

| Durum | useCallback Kullan |
|-------|-------------------|
| memo'd child'a geçen callback | ✅ Evet |
| useEffect dependency'si | ✅ Evet |
| Custom hook'tan dönen callback | ✅ Evet |
| Event handler (memo'd child yok) | ❌ Hayır |
| Inline JSX callback | ❌ Hayır |

## İlgili Kurallar

- [render-memoization.md](render-memoization.md)
- [render-usememo.md](render-usememo.md)
- [event-inline-functions.md](event-inline-functions.md)

# memo() Doğru Kullanımı

**Kategori:** Rendering
**Etki:** HIGH
**Etiketler:** `memo`, `re-render`, `performance`

## Problem

Gereksiz re-render'lar performansı düşürür, ancak yanlış memo() kullanımı da overhead yaratır.

## Yanlış Kullanım

```tsx
// YANLIŞ - Her component'i memo'lamak
const Title = memo(({ text }: { text: string }) => (
  <h1>{text}</h1>
))

// YANLIŞ - Her render'da değişen props ile memo
const Card = memo(({ style }: { style: object }) => (
  <div style={style}>...</div>  // style her render'da yeni object
))

// YANLIŞ - Children ile memo (children her zaman yeni referans)
const Container = memo(({ children }: { children: ReactNode }) => (
  <div>{children}</div>
))
```

## Doğru Kullanım

```tsx
// DOĞRU - Liste item'ları için memo
const TaskCard = memo(({ task, onUpdate }: TaskCardProps) => {
  return (
    <div className="task-card">
      <h3>{task.title}</h3>
      <p>{task.description}</p>
      <button onClick={() => onUpdate(task.id)}>Update</button>
    </div>
  )
})

// Kullanım
function TaskList({ tasks, onUpdate }: TaskListProps) {
  return (
    <div>
      {tasks.map(task => (
        <TaskCard
          key={task.id}
          task={task}
          onUpdate={onUpdate}  // useCallback ile stable olmalı
        />
      ))}
    </div>
  )
}
```

## Custom Comparison

```tsx
// Derin karşılaştırma gerektiğinde
const ExpensiveComponent = memo(
  ({ data, config }: Props) => {
    // Expensive rendering
    return <div>...</div>
  },
  (prevProps, nextProps) => {
    // true dönerse re-render OLMAZ
    return (
      prevProps.data.id === nextProps.data.id &&
      prevProps.config.theme === nextProps.config.theme
    )
  }
)
```

## Ne Zaman memo() Kullanılmalı

| Durum | memo() Kullan |
|-------|---------------|
| Liste item'ları (map içinde) | ✅ Evet |
| Sık re-render olan parent'ın child'ı | ✅ Evet |
| Expensive render logic | ✅ Evet |
| Pure presentational component | ✅ Evet |
| Primitive props alan küçük component | ❌ Hayır |
| Her render'da değişen props | ❌ Hayır |
| children prop alan component | ❌ Genelde hayır |

## memo() Çalışması için Gerekenler

```tsx
// Props'lar stable olmalı
function Parent() {
  // ❌ Her render'da yeni referans
  const handleClick = () => console.log('clicked')

  // ✅ Stable referans
  const handleClick = useCallback(() => console.log('clicked'), [])

  // ❌ Her render'da yeni object
  const style = { color: 'red' }

  // ✅ Stable object
  const style = useMemo(() => ({ color: 'red' }), [])

  return <MemoizedChild onClick={handleClick} style={style} />
}
```

## İlgili Kurallar

- [render-usecallback.md](render-usecallback.md)
- [render-usememo.md](render-usememo.md)

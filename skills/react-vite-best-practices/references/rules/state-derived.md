# Derived State vs Stored State

**Kategori:** State
**Etki:** MEDIUM
**Etiketler:** `derived-state`, `computed`, `single-source-of-truth`

## Problem

Hesaplanabilir değerleri state'te tutmak, senkronizasyon sorunlarına ve gereksiz karmaşıklığa yol açar.

## Yanlış Kullanım

```tsx
// YANLIŞ - Derived değerleri state'te tutmak
function ShoppingCart({ items }: { items: CartItem[] }) {
  const [subtotal, setSubtotal] = useState(0)
  const [tax, setTax] = useState(0)
  const [total, setTotal] = useState(0)

  // items değiştiğinde hepsini güncelle - senkronizasyon sorunu
  useEffect(() => {
    const newSubtotal = items.reduce((sum, item) => sum + item.price * item.qty, 0)
    setSubtotal(newSubtotal)
    setTax(newSubtotal * 0.18)
    setTotal(newSubtotal * 1.18)
  }, [items])

  return <div>Total: {total}</div>
}

// YANLIŞ - Filtered list'i state'te tutmak
function TaskList({ tasks }: { tasks: Task[] }) {
  const [filter, setFilter] = useState('all')
  const [filteredTasks, setFilteredTasks] = useState(tasks)

  useEffect(() => {
    setFilteredTasks(
      filter === 'all' ? tasks : tasks.filter(t => t.status === filter)
    )
  }, [tasks, filter])

  return <div>{filteredTasks.map(...)}</div>
}
```

## Doğru Kullanım

```tsx
// DOĞRU - Render sırasında hesapla
function ShoppingCart({ items }: { items: CartItem[] }) {
  // Derived values - state değil
  const subtotal = items.reduce((sum, item) => sum + item.price * item.qty, 0)
  const tax = subtotal * 0.18
  const total = subtotal + tax

  return <div>Total: {total}</div>
}

// DOĞRU - useMemo ile expensive hesaplama
function TaskList({ tasks }: { tasks: Task[] }) {
  const [filter, setFilter] = useState('all')

  // Derived - sadece tasks veya filter değişince hesapla
  const filteredTasks = useMemo(() => {
    if (filter === 'all') return tasks
    return tasks.filter(t => t.status === filter)
  }, [tasks, filter])

  return (
    <div>
      <FilterButtons value={filter} onChange={setFilter} />
      {filteredTasks.map(task => <TaskCard key={task.id} task={task} />)}
    </div>
  )
}
```

## State vs Derived Karar Kuralı

| Soru | Cevap | Yaklaşım |
|------|-------|----------|
| Değer mevcut state'ten hesaplanabilir mi? | Evet | Derived (hesapla) |
| Değer user input'tan mı geliyor? | Evet | State |
| Değer async fetch'ten mi geliyor? | Evet | React Query |
| Değer başka component'lerle paylaşılıyor mu? | Evet | Lift state / Context / Zustand |

## Single Source of Truth

```tsx
// YANLIŞ - Multiple sources of truth
function Form() {
  const [email, setEmail] = useState('')
  const [isValidEmail, setIsValidEmail] = useState(false)  // email'den derive edilebilir!

  useEffect(() => {
    setIsValidEmail(email.includes('@'))
  }, [email])
}

// DOĞRU - Single source of truth
function Form() {
  const [email, setEmail] = useState('')
  const isValidEmail = email.includes('@')  // Derived

  return (
    <div>
      <input value={email} onChange={e => setEmail(e.target.value)} />
      {!isValidEmail && <span>Invalid email</span>}
    </div>
  )
}
```

## Expensive Derived Values

```tsx
// Expensive hesaplama için useMemo kullan
function DataTable({ data, sortConfig }: Props) {
  const sortedData = useMemo(() => {
    return [...data].sort((a, b) => {
      // Complex sorting
      if (sortConfig.direction === 'asc') {
        return a[sortConfig.key] > b[sortConfig.key] ? 1 : -1
      }
      return a[sortConfig.key] < b[sortConfig.key] ? 1 : -1
    })
  }, [data, sortConfig])

  return <Table data={sortedData} />
}
```

## İlgili Kurallar

- [render-usememo.md](render-usememo.md)
- [state-colocation.md](state-colocation.md)

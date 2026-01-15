# Liste Key Best Practices

**Kategori:** Rendering
**Etki:** HIGH
**Etiketler:** `key`, `list`, `reconciliation`

## Problem

Yanlış key kullanımı React'in reconciliation algoritmasını bozar, gereksiz DOM manipülasyonlarına ve state kaybına yol açar.

## Yanlış Kullanım

```tsx
// YANLIŞ - Index as key (sıralama değişirse sorun)
{items.map((item, index) => (
  <TaskCard key={index} task={item} />
))}

// YANLIŞ - Unstable key (her render'da yeni)
{items.map(item => (
  <TaskCard key={Math.random()} task={item} />
))}
{items.map(item => (
  <TaskCard key={crypto.randomUUID()} task={item} />
))}

// YANLIŞ - Duplicate key (aynı key birden fazla)
{items.map(item => (
  <TaskCard key={item.category} task={item} />  // Aynı category'de birden fazla item
))}
```

## Doğru Kullanım

```tsx
// DOĞRU - Unique ve stable ID
{items.map(item => (
  <TaskCard key={item.id} task={item} />
))}

// DOĞRU - Composite key (unique ID yoksa)
{items.map(item => (
  <TaskCard key={`${item.category}-${item.name}`} task={item} />
))}

// DOĞRU - Database ID veya UUID
{users.map(user => (
  <UserCard key={user.uuid} user={user} />
))}
```

## Index Key Ne Zaman Kullanılabilir

```tsx
// ✅ Static liste (ekleme/silme/sıralama yok)
const menuItems = ['Home', 'About', 'Contact']
{menuItems.map((item, index) => (
  <MenuItem key={index}>{item}</MenuItem>
))}

// ✅ Render sırasında oluşturulan liste
{Array.from({ length: 5 }).map((_, index) => (
  <Skeleton key={index} />
))}
```

## Key ve State İlişkisi

```tsx
// Key değişince component unmount/remount olur
function Parent() {
  const [version, setVersion] = useState(0)

  return (
    // version değişince Form tamamen resetlenir
    <Form key={version} onReset={() => setVersion(v => v + 1)} />
  )
}

// Form içindeki state kaybolur ve initial state'e döner
function Form({ onReset }) {
  const [value, setValue] = useState('')  // Key değişince '' olur

  return (
    <div>
      <input value={value} onChange={e => setValue(e.target.value)} />
      <button onClick={onReset}>Reset</button>
    </div>
  )
}
```

## Fragment'larda Key

```tsx
// Fragment'a key verilmesi gerektiğinde
{items.map(item => (
  <Fragment key={item.id}>
    <dt>{item.term}</dt>
    <dd>{item.definition}</dd>
  </Fragment>
))}

// Short syntax (<>) key alamaz!
// YANLIŞ
{items.map(item => (
  <> {/* key prop'u verilemez */}
    <dt>{item.term}</dt>
    <dd>{item.definition}</dd>
  </>
))}
```

## Performans Etkisi

| Key Türü | Reconciliation | State | Performans |
|----------|---------------|-------|------------|
| Stable ID | ✅ Doğru | ✅ Korunur | ✅ Optimal |
| Index (static) | ✅ Doğru | ⚠️ Dikkat | ✅ OK |
| Index (dynamic) | ❌ Yanlış | ❌ Kaybolur | ❌ Kötü |
| Random | ❌ Yanlış | ❌ Kaybolur | ❌ Çok kötü |

## İlgili Kurallar

- [render-memoization.md](render-memoization.md)
- [state-lifting.md](state-lifting.md)

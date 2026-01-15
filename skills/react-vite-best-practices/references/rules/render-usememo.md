# useMemo Kuralları

**Kategori:** Rendering
**Etki:** HIGH
**Etiketler:** `useMemo`, `memoization`, `expensive-computation`

## Problem

useMemo'nun gereksiz kullanımı kod karmaşıklığı ve hafif overhead ekler. Eksik kullanımı ise gereksiz hesaplamalara yol açar.

## Yanlış Kullanım

```tsx
// YANLIŞ - Basit değerler için useMemo
const name = useMemo(() => `${firstName} ${lastName}`, [firstName, lastName])

// YANLIŞ - Dependency olmadan useMemo
const config = useMemo(() => ({ theme: 'dark' }), [])  // useRef veya module scope daha iyi

// YANLIŞ - Her render'da hesaplanan dependency
const filtered = useMemo(
  () => items.filter(i => i.active),
  [items.filter(i => i.active)]  // Bu her render'da yeni array!
)
```

## Doğru Kullanım

```tsx
// DOĞRU - Expensive hesaplama
const sortedItems = useMemo(() => {
  console.log('Sorting...') // Debug: Sadece items değişince çalışmalı
  return [...items].sort((a, b) => {
    // Complex sorting logic
    return a.order - b.order
  })
}, [items])

// DOĞRU - Filtering ve transformation
const filteredAndMapped = useMemo(() => {
  return items
    .filter(item => item.status === filter)
    .map(item => ({
      ...item,
      displayName: `${item.firstName} ${item.lastName}`
    }))
}, [items, filter])

// DOĞRU - Object referans stabilitesi (memo'd child'a geçerken)
const chartConfig = useMemo(() => ({
  colors: ['#ff0000', '#00ff00'],
  animate: true,
  data: processedData,
}), [processedData])
```

## Ne Zaman useMemo Kullanılmalı

| Durum | useMemo Kullan |
|-------|----------------|
| Array sort/filter/map (büyük listeler) | ✅ Evet |
| Complex hesaplamalar | ✅ Evet |
| memo'd child'a geçen object props | ✅ Evet |
| Derived state (computed values) | ✅ Evet |
| String concatenation | ❌ Hayır |
| Basit arithmetic | ❌ Hayır |
| Primitive değerler | ❌ Hayır |

## Benchmark Yaklaşımı

```tsx
// Gerçekten gerekli mi? Test et
function Component({ items }) {
  // Önce useMemo olmadan dene
  const sorted = items.sort((a, b) => a.order - b.order)

  // Eğer performans sorunu varsa, useMemo ekle
  const sorted = useMemo(
    () => items.sort((a, b) => a.order - b.order),
    [items]
  )
}
```

## React Compiler Notu

React 19+ Compiler otomatik memoization yapabilir. Manuel useMemo'ya daha az ihtiyaç olacak.

```tsx
// React Compiler aktifse, bu otomatik optimize edilir
function Component({ items }) {
  const sorted = items.sort((a, b) => a.order - b.order)
  return <List items={sorted} />
}
```

## İlgili Kurallar

- [render-usecallback.md](render-usecallback.md)
- [render-memoization.md](render-memoization.md)
- [state-derived.md](state-derived.md)

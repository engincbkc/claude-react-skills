---
name: react-vite-best-practices
description: React 19 + Vite performance optimizasyonları ve best practices. Component yazarken, bundle optimizasyonu yaparken, lazy loading veya code splitting gerektiğinde kullan.
---

# React + Vite Best Practices

Bu skill React + Vite projeleri için performance ve best practice kurallarını içerir.

## Quick Reference

| Kategori | Öncelik | Etki |
|----------|---------|------|
| Bundle Size | CRITICAL | Initial load, TTI |
| Re-render Prevention | HIGH | Runtime performance |
| State Management | MEDIUM | Memory, UX |
| Code Style | LOW | Maintainability |

## 1. Bundle Optimizasyonu

### Dynamic Imports (Lazy Loading)

```tsx
// YANLIS - Buyuk componenti direkt import
import { HeavyChart } from '@/components/charts/heavy-chart'

// DOGRU - Lazy loading ile
import { lazy, Suspense } from 'react'
const HeavyChart = lazy(() => import('@/components/charts/heavy-chart'))

// Kullanim
<Suspense fallback={<ChartSkeleton />}>
  <HeavyChart data={data} />
</Suspense>
```

**Ne zaman lazy load:**
- Route components (sayfa bazlı)
- Modal/Dialog içerikleri
- Büyük kütüphaneler (chart, editor, map)
- Conditional olarak gösterilen büyük componentler

### Barrel File Anti-Pattern

```tsx
// YANLIS - Barrel import (tree shaking bozulur)
import { Button, Input, Card } from '@/components/ui'

// DOGRU - Direkt import
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Card } from '@/components/ui/card'
```

### Vite Chunk Splitting

```ts
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendor': ['react', 'react-dom'],
          'router': ['@tanstack/react-router'],
          'query': ['@tanstack/react-query'],
          'ui': ['@radix-ui/react-dialog', '@radix-ui/react-dropdown-menu'],
        }
      }
    }
  }
})
```

## 2. Component Performance

### Memoization Kuralları

```tsx
// memo() NE ZAMAN KULLANILMALI:
// 1. Liste itemları (map içinde render edilen)
// 2. Sık re-render olan parent'ın child'ı
// 3. Expensive render logic içeren componentler

const TaskCard = memo(({ task, onUpdate }: TaskCardProps) => {
  return (
    <div className="task-card">
      {/* Complex rendering */}
    </div>
  )
})

// memo() NE ZAMAN KULLANILMAMALI:
// 1. Primitive props alan basit componentler
// 2. Her render'da zaten değişen props
// 3. Çok küçük componentler
```

### useMemo vs useCallback

```tsx
// useMemo: Expensive hesaplamalar için
const sortedItems = useMemo(
  () => items.sort((a, b) => a.order - b.order),
  [items]
)

const filteredData = useMemo(
  () => data.filter(item => item.status === filter),
  [data, filter]
)

// useCallback: Referans stabilitesi için (memo'd child'a geçerken)
const handleClick = useCallback((id: string) => {
  updateTask(id)
}, [updateTask])

// YANLIS - Her render'da yeni fonksiyon
<MemoizedChild onClick={() => doSomething(id)} />

// DOGRU
const handleClick = useCallback(() => doSomething(id), [id])
<MemoizedChild onClick={handleClick} />
```

### State Colocation

```tsx
// YANLIS - State çok yukarıda (prop drilling)
function App() {
  const [searchQuery, setSearchQuery] = useState('')
  return (
    <Layout>
      <Sidebar>
        <SearchBox value={searchQuery} onChange={setSearchQuery} />
      </Sidebar>
    </Layout>
  )
}

// DOGRU - State kullanıldığı yerde
function SearchBox() {
  const [searchQuery, setSearchQuery] = useState('')
  return <input value={searchQuery} onChange={e => setSearchQuery(e.target.value)} />
}
```

## 3. Event Handler Best Practices

```tsx
// YANLIS - Arrow function in render (her render'da yeni referans)
{items.map(item => (
  <button onClick={() => handleClick(item.id)}>Click</button>
))}

// DOGRU - Data attribute kullan
{items.map(item => (
  <button data-id={item.id} onClick={handleClick}>Click</button>
))}

const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
  const id = e.currentTarget.dataset.id
  // ...
}

// ALTERNATIF - Curried function (memo ile birlikte)
const createClickHandler = useCallback(
  (id: string) => () => handleClick(id),
  [handleClick]
)
```

## 4. Conditional Rendering

```tsx
// YANLIS - && ile falsy değer sorunu
{count && <Badge count={count} />}  // count=0 ise "0" render edilir!

// DOGRU
{count > 0 && <Badge count={count} />}
// veya
{count ? <Badge count={count} /> : null}

// YANLIS - Nested ternary (okunabilirlik)
{isLoading ? <Spinner /> : error ? <Error /> : data ? <Content /> : null}

// DOGRU - Early return pattern
if (isLoading) return <Spinner />
if (error) return <Error error={error} />
if (!data) return null
return <Content data={data} />
```

## 5. Key Best Practices

```tsx
// YANLIS - Index as key
{items.map((item, index) => <Item key={index} {...item} />)}

// DOGRU - Unique ve stable key
{items.map(item => <Item key={item.id} {...item} />)}

// YANLIS - Unstable key (her render'da değişir)
{items.map(item => <Item key={Math.random()} {...item} />)}
{items.map(item => <Item key={crypto.randomUUID()} {...item} />)}
```

## 6. Import Alias Kullanımı

```tsx
// DOGRU - Alias kullan
import { Button } from '@/components/ui/button'
import { useAuth } from '@/hooks/use-auth'
import { api } from '@/lib/api'

// YANLIS - Relative path
import { Button } from '../../../components/ui/button'
```

## 7. CSS-in-JS vs Tailwind

```tsx
// YANLIS - Inline style object (her render'da yeni referans)
<div style={{ display: 'flex', gap: '8px' }}>

// DOGRU - Tailwind class
<div className="flex gap-2">

// Style object gerekiyorsa memoize et
const containerStyle = useMemo(() => ({
  display: 'flex',
  gap: dynamicGap,
}), [dynamicGap])
```

Detaylı kurallar için [references/rules/](references/rules/) klasörüne bak.

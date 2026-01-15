# Dynamic Imports ile Lazy Loading

**Kategori:** Bundle
**Etki:** CRITICAL
**Etiketler:** `lazy`, `suspense`, `code-splitting`, `TTI`, `LCP`

## Problem

Büyük component'leri direkt import etmek, tüm kodu initial bundle'a dahil eder. Bu durum:
- Initial load time'ı artırır
- Time to Interactive (TTI) gecikir
- Kullanıcı hiç görmeyeceği kodu indirir

## Yanlış Kullanım

```tsx
// YANLIŞ - Büyük component direkt import edilmiş
import { RoadmapBuilder } from '@/components/roadmap-builder/roadmap-builder'
import { HeavyChart } from '@/components/charts/heavy-chart'
import MonacoEditor from '@monaco-editor/react'

function App() {
  const [showEditor, setShowEditor] = useState(false)

  return (
    <div>
      {showEditor && <MonacoEditor />}  {/* ~300KB her zaman yüklenir */}
    </div>
  )
}
```

## Doğru Kullanım

```tsx
// DOĞRU - Lazy loading ile
import { lazy, Suspense } from 'react'

const RoadmapBuilder = lazy(() => import('@/components/roadmap-builder/roadmap-builder'))
const HeavyChart = lazy(() => import('@/components/charts/heavy-chart'))
const MonacoEditor = lazy(() => import('@monaco-editor/react'))

function App() {
  const [showEditor, setShowEditor] = useState(false)

  return (
    <div>
      {showEditor && (
        <Suspense fallback={<EditorSkeleton />}>
          <MonacoEditor />  {/* Sadece gerektiğinde yüklenir */}
        </Suspense>
      )}
    </div>
  )
}
```

## Named Export ile Lazy Loading

```tsx
// Named export için
const MyComponent = lazy(() =>
  import('@/components/my-component').then(module => ({
    default: module.MyComponent
  }))
)
```

## Ne Zaman Uygulanmalı

- Route/sayfa component'leri
- Modal ve dialog içerikleri
- Büyük kütüphaneler (chart, editor, map, PDF viewer)
- Conditional olarak gösterilen büyük component'ler
- Admin paneli gibi az kullanılan bölümler

## Ne Zaman Uygulanmamalı

- Küçük, sık kullanılan component'ler (Button, Input)
- Initial render'da kesinlikle görünecek içerik
- <5KB altındaki component'ler

## Suspense Fallback Patterns

```tsx
// Skeleton kullan
<Suspense fallback={<ChartSkeleton />}>
  <HeavyChart />
</Suspense>

// Veya basit loading
<Suspense fallback={<div className="animate-pulse h-64 bg-muted rounded" />}>
  <HeavyChart />
</Suspense>

// Nested Suspense boundaries
<Suspense fallback={<PageSkeleton />}>
  <Header />
  <Suspense fallback={<ContentSkeleton />}>
    <MainContent />
  </Suspense>
</Suspense>
```

## İlgili Kurallar

- [bundle-chunk-splitting.md](bundle-chunk-splitting.md)
- [bundle-barrel-files.md](bundle-barrel-files.md)

# Tree Shaking Optimizasyonu

**Kategori:** Bundle
**Etki:** CRITICAL
**Etiketler:** `tree-shaking`, `dead-code`, `bundle-size`

## Problem

Kullanılmayan kod bundle'a dahil olduğunda gereksiz yere dosya boyutu artar.

## Yanlış Kullanım

```tsx
// YANLIŞ - Tüm lodash import edilir (~70KB)
import _ from 'lodash'
const result = _.debounce(fn, 300)

// YANLIŞ - Namespace import
import * as utils from '@/lib/utils'
const formatted = utils.formatDate(date)

// YANLIŞ - Side effect'li import
import '@/lib/analytics'  // Her zaman bundle'a dahil
```

## Doğru Kullanım

```tsx
// DOĞRU - Named import (tree-shakeable)
import { debounce } from 'lodash-es'  // veya lodash/debounce
const result = debounce(fn, 300)

// DOĞRU - Direkt import
import { formatDate } from '@/lib/utils/format-date'
const formatted = formatDate(date)

// DOĞRU - Conditional side effect
if (process.env.NODE_ENV === 'production') {
  import('@/lib/analytics')
}
```

## ESM vs CJS

```tsx
// CJS - Tree shake OLMAZ
const { debounce } = require('lodash')

// ESM - Tree shake OLUR
import { debounce } from 'lodash-es'
```

## Package.json sideEffects

```json
// package.json - Kütüphaneler için
{
  "sideEffects": false
}

// Veya belirli dosyalar için
{
  "sideEffects": [
    "*.css",
    "./src/polyfills.ts"
  ]
}
```

## Vite Yapılandırması

```ts
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      treeshake: {
        preset: 'recommended',
        manualPureFunctions: ['console.log', 'console.info'],
      }
    }
  },
  // Development'da da tree shaking için
  optimizeDeps: {
    include: ['lodash-es']
  }
})
```

## Icon Libraries

```tsx
// YANLIŞ - Tüm iconlar import edilir
import * as Icons from 'lucide-react'
<Icons.Home />

// DOĞRU - Sadece kullanılanlar
import { Home, Settings, User } from 'lucide-react'
<Home />
```

## Ne Zaman Kontrol Edilmeli

- Yeni dependency eklendiğinde
- Bundle boyutu beklenenden büyükse
- Build süresi uzunsa

## Analiz Araçları

```bash
# Bundle içeriğini analiz et
pnpm dlx vite-bundle-visualizer

# Kullanılmayan exports'ları bul
pnpm dlx knip
```

## İlgili Kurallar

- [bundle-barrel-files.md](bundle-barrel-files.md)
- [bundle-chunk-splitting.md](bundle-chunk-splitting.md)

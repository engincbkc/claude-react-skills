# Barrel File Anti-Pattern

**Kategori:** Bundle
**Etki:** CRITICAL
**Etiketler:** `imports`, `tree-shaking`, `bundle-size`

## Problem

Barrel files (index.ts ile re-export), tree shaking'i bozar ve kullanılmayan kodun bundle'a dahil olmasına neden olur.

## Yanlış Kullanım

```tsx
// components/ui/index.ts (barrel file)
export { Button } from './button'
export { Input } from './input'
export { Card } from './card'
export { Dialog } from './dialog'
export { DatePicker } from './date-picker'  // Büyük component
export { DataTable } from './data-table'    // Büyük component

// Kullanım - YANLIŞ
import { Button, Input } from '@/components/ui'
// Sadece Button ve Input kullanılsa bile,
// tüm barrel file parse edilir ve potansiyel olarak bundle'a dahil olur
```

## Doğru Kullanım

```tsx
// DOĞRU - Direkt import
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Card } from '@/components/ui/card'

// Her component kendi dosyasından import edilir
// Tree shaking düzgün çalışır
```

## Vite Özel Durumu

Vite varsayılan olarak iyi tree shaking yapar, ancak:
- Development modunda barrel files sorun yaratmaz
- Production build'de bazı edge case'lerde sorun olabilir
- Side effects içeren modüller tree shake edilmez

```ts
// vite.config.ts - Optimizasyon
export default defineConfig({
  build: {
    rollupOptions: {
      treeshake: {
        moduleSideEffects: false,  // Dikkatli kullan
      }
    }
  }
})
```

## Ne Zaman Barrel File Kullanılabilir

```tsx
// ✅ Küçük, sık kullanılan utility'ler için OK
// lib/utils/index.ts
export { cn } from './cn'
export { formatDate } from './format-date'
export { formatCurrency } from './format-currency'

// ✅ Type-only exports için OK
// types/index.ts
export type { User } from './user'
export type { Project } from './project'
```

## Ne Zaman Kaçınılmalı

- UI component library'leri
- Büyük modüller içeren klasörler
- Lazy load edilmesi gereken component'ler
- Third-party library wrapper'ları

## ESLint Kuralı

```js
// .eslintrc.js
module.exports = {
  rules: {
    'no-restricted-imports': ['error', {
      patterns: [{
        group: ['@/components/ui'],
        message: 'Import directly from component file, e.g., @/components/ui/button'
      }]
    }]
  }
}
```

## İlgili Kurallar

- [bundle-dynamic-imports.md](bundle-dynamic-imports.md)
- [bundle-tree-shaking.md](bundle-tree-shaking.md)

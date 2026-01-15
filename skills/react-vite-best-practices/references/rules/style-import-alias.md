# Import Alias Kullanımı

**Kategori:** Style
**Etki:** LOW
**Etiketler:** `imports`, `alias`, `vite`, `tsconfig`

## Problem

Relative path'ler (`../../../`) okunabilirliği düşürür ve refactoring'i zorlaştırır.

## Yanlış Kullanım

```tsx
// YANLIŞ - Relative paths
import { Button } from '../../../components/ui/button'
import { useAuth } from '../../../../hooks/use-auth'
import { formatDate } from '../../../lib/utils/format-date'
import type { User } from '../../../../types/user'
```

## Doğru Kullanım

```tsx
// DOĞRU - Alias kullanımı
import { Button } from '@/components/ui/button'
import { useAuth } from '@/hooks/use-auth'
import { formatDate } from '@/lib/utils/format-date'
import type { User } from '@/types/user'
```

## Vite Yapılandırması

```ts
// vite.config.ts
import path from 'path'
import { defineConfig } from 'vite'

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```

## TypeScript Yapılandırması

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

## Çoklu Alias

```ts
// vite.config.ts
export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@hooks': path.resolve(__dirname, './src/hooks'),
      '@lib': path.resolve(__dirname, './src/lib'),
      '@types': path.resolve(__dirname, './src/types'),
    },
  },
})
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"],
      "@hooks/*": ["./src/hooks/*"],
      "@lib/*": ["./src/lib/*"],
      "@types/*": ["./src/types/*"]
    }
  }
}
```

## Import Sıralaması

```tsx
// Önerilen import sırası
// 1. React
import { useState, useEffect } from 'react'

// 2. Third-party libraries
import { useQuery } from '@tanstack/react-query'
import { useForm } from 'react-hook-form'

// 3. Internal aliases
import { Button } from '@/components/ui/button'
import { useAuth } from '@/hooks/use-auth'
import { api } from '@/lib/api'

// 4. Types
import type { User } from '@/types/user'

// 5. Relative imports (same module)
import { TaskCard } from './task-card'
import { useTaskStore } from './store'
```

## ESLint ile Import Sorting

```js
// .eslintrc.js
module.exports = {
  plugins: ['import'],
  rules: {
    'import/order': ['error', {
      groups: [
        'builtin',
        'external',
        'internal',
        'parent',
        'sibling',
        'index',
        'type',
      ],
      'newlines-between': 'always',
      alphabetize: { order: 'asc' },
    }],
  },
}
```

## İlgili Kurallar

- [bundle-barrel-files.md](bundle-barrel-files.md)
- [style-component-structure.md](style-component-structure.md)

# Vite Chunk Splitting Yapılandırması

**Kategori:** Bundle
**Etki:** CRITICAL
**Etiketler:** `vite`, `rollup`, `chunks`, `caching`

## Problem

Varsayılan Vite build'i tek veya az sayıda chunk üretir. Bu durum:
- Küçük değişikliklerde tüm cache'in invalidate olmasına
- Parallel download'dan yararlanamamaya
- Vendor kodunun tekrar tekrar indirilmesine neden olur

## Yanlış Kullanım

```ts
// vite.config.ts - YANLIŞ (varsayılan, yapılandırma yok)
export default defineConfig({
  plugins: [react()],
})
// Sonuç: Tek büyük bundle, her deploy'da tüm cache geçersiz
```

## Doğru Kullanım

```ts
// vite.config.ts - DOĞRU
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react-swc'

export default defineConfig({
  plugins: [react()],
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          // React core - nadiren değişir
          'react-vendor': ['react', 'react-dom'],

          // Router - orta sıklıkta değişir
          'router': ['@tanstack/react-router'],

          // Data fetching
          'query': ['@tanstack/react-query'],

          // UI kütüphaneleri - nadiren değişir
          'ui-vendor': [
            '@radix-ui/react-dialog',
            '@radix-ui/react-dropdown-menu',
            '@radix-ui/react-select',
            '@radix-ui/react-tooltip',
          ],

          // Utility kütüphaneleri
          'utils': ['date-fns', 'clsx', 'tailwind-merge'],

          // Büyük kütüphaneler ayrı chunk'ta
          'charts': ['recharts'],
        }
      }
    }
  }
})
```

## Gelişmiş Chunk Stratejisi

```ts
// Dinamik chunk splitting
manualChunks(id) {
  // node_modules'daki her paket ayrı chunk'ta
  if (id.includes('node_modules')) {
    const packageName = id.split('node_modules/')[1].split('/')[0]

    // Büyük paketler kendi chunk'ında
    if (['recharts', '@monaco-editor', 'framer-motion'].includes(packageName)) {
      return packageName
    }

    // Radix UI tek chunk'ta
    if (packageName.startsWith('@radix-ui')) {
      return 'radix-ui'
    }

    // Diğer vendor'lar
    return 'vendor'
  }
}
```

## Chunk Boyutu Uyarıları

```ts
// vite.config.ts
export default defineConfig({
  build: {
    chunkSizeWarningLimit: 500,  // 500KB üzeri için uyarı
    rollupOptions: {
      output: {
        // Chunk isimlerinde hash
        chunkFileNames: 'assets/[name]-[hash].js',
        entryFileNames: 'assets/[name]-[hash].js',
        assetFileNames: 'assets/[name]-[hash].[ext]',
      }
    }
  }
})
```

## Ne Zaman Uygulanmalı

- Production build'lerde her zaman
- 3+ vendor dependency olduğunda
- Sık deploy edilen projelerde
- CDN cache kullanan projelerde

## Analiz Etme

```bash
# Bundle analizi için
pnpm add -D rollup-plugin-visualizer

# vite.config.ts
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    react(),
    visualizer({
      filename: 'dist/stats.html',
      open: true,
      gzipSize: true,
    })
  ]
})
```

## İlgili Kurallar

- [bundle-dynamic-imports.md](bundle-dynamic-imports.md)
- [bundle-tree-shaking.md](bundle-tree-shaking.md)

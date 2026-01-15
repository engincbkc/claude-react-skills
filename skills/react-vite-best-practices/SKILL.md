---
name: react-vite-best-practices
description: React 19 + Vite performance optimizasyonları ve best practices. Component yazarken, bundle optimizasyonu yaparken, lazy loading, code splitting veya performance iyileştirmesi gerektiğinde kullan.
---

# React + Vite Best Practices

Vercel Engineering'den adapte edilmiş, React + Vite projeleri için 20+ performans kuralı.

## Kural Kategorileri

| # | Kategori | Etki | Kural Sayısı |
|---|----------|------|--------------|
| 1 | Bundle Optimization | CRITICAL | 4 kural |
| 2 | Rendering Performance | HIGH | 5 kural |
| 3 | State & Props | MEDIUM | 4 kural |
| 4 | Event Handling | MEDIUM | 3 kural |
| 5 | Code Style | LOW | 4 kural |

## Hızlı Başvuru

**CRITICAL - Mutlaka uygula:**
- Dynamic imports ile lazy loading
- Barrel file anti-pattern'den kaçın
- Vite chunk splitting yapılandır

**HIGH - Önemli:**
- memo() doğru kullan
- useMemo/useCallback sadece gerektiğinde
- Key'lerde unique ID kullan

**MEDIUM - Tavsiye:**
- State colocation
- Event handler optimizasyonu
- Conditional rendering patterns

## Kullanım

Detaylı kurallar ve kod örnekleri için [references/rules/](references/rules/) klasörüne bak.

Her kural dosyası şunları içerir:
- Problem açıklaması
- Yanlış kullanım örneği
- Doğru kullanım örneği
- Ne zaman uygulanmalı

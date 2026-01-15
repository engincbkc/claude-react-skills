# React + Vite Performance Kuralları - Organizasyon

## Öncelik Sıralaması

Kurallar etki seviyesine göre sıralanmıştır. Üstteki kategoriler daha kritik performans etkisine sahiptir.

---

## 1. Bundle Optimization (CRITICAL)

Initial load time ve Time to Interactive (TTI) üzerinde doğrudan etki.

| Dosya | Kural |
|-------|-------|
| `bundle-dynamic-imports.md` | Lazy loading ile code splitting |
| `bundle-barrel-files.md` | Barrel import anti-pattern |
| `bundle-chunk-splitting.md` | Vite manuel chunk yapılandırması |
| `bundle-tree-shaking.md` | Tree shaking optimizasyonu |

---

## 2. Rendering Performance (HIGH)

Runtime performansı ve kullanıcı deneyimi üzerinde etki.

| Dosya | Kural |
|-------|-------|
| `render-memoization.md` | memo() doğru kullanımı |
| `render-usememo.md` | useMemo için kurallar |
| `render-usecallback.md` | useCallback için kurallar |
| `render-keys.md` | Liste key best practices |
| `render-conditional.md` | Conditional rendering patterns |

---

## 3. State & Props (MEDIUM)

Memory kullanımı ve component architecture üzerinde etki.

| Dosya | Kural |
|-------|-------|
| `state-colocation.md` | State'i doğru yerde tutma |
| `state-derived.md` | Derived state vs stored state |
| `state-lifting.md` | State lifting patterns |
| `props-spreading.md` | Props spreading kuralları |

---

## 4. Event Handling (MEDIUM)

Re-render optimizasyonu ve memory üzerinde etki.

| Dosya | Kural |
|-------|-------|
| `event-inline-functions.md` | Inline function anti-pattern |
| `event-data-attributes.md` | Data attribute pattern |
| `event-delegation.md` | Event delegation |

---

## 5. Code Style (LOW)

Maintainability ve kod kalitesi üzerinde etki.

| Dosya | Kural |
|-------|-------|
| `style-import-alias.md` | Import alias kullanımı |
| `style-tailwind.md` | Tailwind vs inline styles |
| `style-component-structure.md` | Component dosya yapısı |
| `style-naming.md` | Naming conventions |

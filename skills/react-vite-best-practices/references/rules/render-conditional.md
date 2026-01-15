# Conditional Rendering Patterns

**Kategori:** Rendering
**Etki:** HIGH
**Etiketler:** `conditional`, `ternary`, `early-return`

## Problem

Yanlış conditional rendering pattern'leri okunabilirliği düşürür ve beklenmeyen render sonuçlarına yol açar.

## Yanlış Kullanım

```tsx
// YANLIŞ - && ile falsy değer sorunu
function Badge({ count }: { count: number }) {
  return (
    <div>
      {count && <span className="badge">{count}</span>}
      {/* count=0 ise "0" string olarak render edilir! */}
    </div>
  )
}

// YANLIŞ - Nested ternary (okunabilirlik)
function Status({ isLoading, error, data }) {
  return (
    <div>
      {isLoading ? <Spinner /> : error ? <Error /> : data ? <Content data={data} /> : null}
    </div>
  )
}

// YANLIŞ - JSX içinde complex logic
function List({ items, filter, sort }) {
  return (
    <div>
      {items
        .filter(i => filter ? i.status === filter : true)
        .sort((a, b) => sort === 'asc' ? a.order - b.order : b.order - a.order)
        .map(item => <Item key={item.id} {...item} />)}
    </div>
  )
}
```

## Doğru Kullanım

```tsx
// DOĞRU - && için boolean dönüşümü
function Badge({ count }: { count: number }) {
  return (
    <div>
      {count > 0 && <span className="badge">{count}</span>}
      {/* veya */}
      {Boolean(count) && <span className="badge">{count}</span>}
      {/* veya */}
      {count ? <span className="badge">{count}</span> : null}
    </div>
  )
}

// DOĞRU - Early return pattern
function Status({ isLoading, error, data }: StatusProps) {
  if (isLoading) {
    return <Spinner />
  }

  if (error) {
    return <ErrorMessage error={error} />
  }

  if (!data) {
    return null
  }

  return <Content data={data} />
}

// DOĞRU - Logic'i JSX dışına çıkar
function List({ items, filter, sort }: ListProps) {
  const processedItems = useMemo(() => {
    let result = [...items]

    if (filter) {
      result = result.filter(i => i.status === filter)
    }

    result.sort((a, b) =>
      sort === 'asc' ? a.order - b.order : b.order - a.order
    )

    return result
  }, [items, filter, sort])

  return (
    <div>
      {processedItems.map(item => (
        <Item key={item.id} {...item} />
      ))}
    </div>
  )
}
```

## Pattern Karşılaştırması

```tsx
// 1. Simple condition - && kullan
{isVisible && <Modal />}

// 2. Boolean toggle - ternary kullan
{isOpen ? <OpenIcon /> : <ClosedIcon />}

// 3. Multiple conditions - early return kullan
if (isLoading) return <Loading />
if (error) return <Error />
return <Content />

// 4. Enum/status - object mapping kullan
const statusComponents = {
  loading: <Loading />,
  error: <Error />,
  success: <Success />,
  idle: null,
}
return statusComponents[status]
```

## && Operatörü Dikkat Noktaları

```tsx
// Falsy değerler: 0, '', null, undefined, false, NaN

// ❌ Tehlikeli
{count && <Badge />}        // 0 render edilir
{text && <Text />}          // '' render edilmez ama kafa karıştırır
{items.length && <List />}  // 0 render edilir

// ✅ Güvenli
{count > 0 && <Badge />}
{text.length > 0 && <Text />}
{items.length > 0 && <List />}
{Boolean(value) && <Component />}
```

## İlgili Kurallar

- [render-usememo.md](render-usememo.md)
- [style-component-structure.md](style-component-structure.md)

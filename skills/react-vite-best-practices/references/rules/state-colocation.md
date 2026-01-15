# State Colocation

**Kategori:** State
**Etki:** MEDIUM
**Etiketler:** `state`, `colocation`, `prop-drilling`

## Problem

State'in yanlış yerde tutulması prop drilling'e, gereksiz re-render'lara ve karmaşık kod yapısına yol açar.

## Yanlış Kullanım

```tsx
// YANLIŞ - State çok yukarıda
function App() {
  // Bu state sadece SearchBox'ta kullanılıyor
  const [searchQuery, setSearchQuery] = useState('')
  // Bu state sadece Form'da kullanılıyor
  const [formData, setFormData] = useState({})

  return (
    <Layout>
      <Header>
        <SearchBox value={searchQuery} onChange={setSearchQuery} />
      </Header>
      <Main>
        <Form data={formData} onChange={setFormData} />
      </Main>
    </Layout>
  )
}
```

## Doğru Kullanım

```tsx
// DOĞRU - State kullanıldığı component'te
function App() {
  return (
    <Layout>
      <Header>
        <SearchBox />  {/* Kendi state'ini yönetir */}
      </Header>
      <Main>
        <Form />  {/* Kendi state'ini yönetir */}
      </Main>
    </Layout>
  )
}

function SearchBox() {
  const [searchQuery, setSearchQuery] = useState('')

  return (
    <input
      value={searchQuery}
      onChange={e => setSearchQuery(e.target.value)}
      placeholder="Search..."
    />
  )
}

function Form() {
  const [formData, setFormData] = useState({})

  return (
    <form>
      {/* Form fields */}
    </form>
  )
}
```

## State Colocation Karar Ağacı

```
State nerede tutulmalı?
│
├─ Sadece bir component kullanıyor mu?
│  └─ EVET → O component'te tut (colocation)
│
├─ Birden fazla sibling component kullanıyor mu?
│  └─ EVET → En yakın ortak parent'a lift et
│
├─ Uzak component'ler kullanıyor mu?
│  └─ EVET → Context veya state management (Zustand)
│
└─ Server state mi?
   └─ EVET → React Query / TanStack Query
```

## Lifting State (Doğru Kullanım)

```tsx
// Sibling'ler aynı state'i kullanıyorsa, parent'a lift et
function FilterableList() {
  // Filter hem FilterBar hem List tarafından kullanılıyor
  const [filter, setFilter] = useState('all')

  return (
    <div>
      <FilterBar filter={filter} onFilterChange={setFilter} />
      <List filter={filter} />
    </div>
  )
}
```

## Composed Components Pattern

```tsx
// State'i component composition ile yönet
function Dialog({ children }: { children: ReactNode }) {
  const [open, setOpen] = useState(false)

  return (
    <DialogContext.Provider value={{ open, setOpen }}>
      {children}
    </DialogContext.Provider>
  )
}

// Kullanım - state Dialog içinde kapsüllü
<Dialog>
  <Dialog.Trigger>Open</Dialog.Trigger>
  <Dialog.Content>
    <Dialog.Title>Hello</Dialog.Title>
    <Dialog.Close>Close</Dialog.Close>
  </Dialog.Content>
</Dialog>
```

## İlgili Kurallar

- [state-lifting.md](state-lifting.md)
- [state-derived.md](state-derived.md)

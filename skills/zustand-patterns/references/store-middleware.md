# Zustand Middleware

**Kategori:** Middleware
**Etki:** MEDIUM
**Etiketler:** `persist`, `devtools`, `immer`

## Persist Middleware

```tsx
import { create } from 'zustand'
import { persist, createJSONStorage } from 'zustand/middleware'

interface SettingsStore {
  theme: 'light' | 'dark'
  language: string
  fontSize: number
  setTheme: (theme: 'light' | 'dark') => void
  setLanguage: (lang: string) => void
  setFontSize: (size: number) => void
}

export const useSettingsStore = create<SettingsStore>()(
  persist(
    (set) => ({
      theme: 'light',
      language: 'tr',
      fontSize: 14,
      setTheme: (theme) => set({ theme }),
      setLanguage: (language) => set({ language }),
      setFontSize: (fontSize) => set({ fontSize }),
    }),
    {
      name: 'settings-storage',  // localStorage key

      // Sadece belirli alanları persist et
      partialize: (state) => ({
        theme: state.theme,
        language: state.language,
        fontSize: state.fontSize,
      }),

      // Custom storage (default: localStorage)
      storage: createJSONStorage(() => localStorage),

      // Version migration
      version: 1,
      migrate: (persistedState, version) => {
        if (version === 0) {
          // v0'dan v1'e migration
          return {
            ...persistedState,
            fontSize: 14,  // Yeni alan
          }
        }
        return persistedState as SettingsStore
      },
    }
  )
)
```

## DevTools Middleware

```tsx
import { create } from 'zustand'
import { devtools } from 'zustand/middleware'

export const useTaskStore = create<TaskStore>()(
  devtools(
    (set) => ({
      tasks: [],
      addTask: (task) => set(
        (state) => ({ tasks: [...state.tasks, task] }),
        false,  // replace: false
        'addTask'  // Action name for devtools
      ),
      removeTask: (id) => set(
        (state) => ({ tasks: state.tasks.filter(t => t.id !== id) }),
        false,
        'removeTask'
      ),
    }),
    {
      name: 'TaskStore',
      enabled: process.env.NODE_ENV === 'development',
    }
  )
)
```

## Immer Middleware

```tsx
import { create } from 'zustand'
import { immer } from 'zustand/middleware/immer'

interface TaskStore {
  tasks: Task[]
  addTask: (title: string) => void
  toggleTask: (id: string) => void
  updateTask: (id: string, updates: Partial<Task>) => void
  reorderTasks: (fromIndex: number, toIndex: number) => void
}

export const useTaskStore = create<TaskStore>()(
  immer((set) => ({
    tasks: [],

    // Immer ile mutable syntax
    addTask: (title) => set((state) => {
      state.tasks.push({
        id: crypto.randomUUID(),
        title,
        completed: false,
      })
    }),

    toggleTask: (id) => set((state) => {
      const task = state.tasks.find(t => t.id === id)
      if (task) {
        task.completed = !task.completed
      }
    }),

    updateTask: (id, updates) => set((state) => {
      const task = state.tasks.find(t => t.id === id)
      if (task) {
        Object.assign(task, updates)
      }
    }),

    reorderTasks: (fromIndex, toIndex) => set((state) => {
      const [removed] = state.tasks.splice(fromIndex, 1)
      state.tasks.splice(toIndex, 0, removed)
    }),
  }))
)
```

## Middleware Kombinasyonu

```tsx
import { create } from 'zustand'
import { devtools, persist } from 'zustand/middleware'
import { immer } from 'zustand/middleware/immer'

// Middleware sırası önemli: içten dışa
export const useStore = create<Store>()(
  devtools(
    persist(
      immer((set) => ({
        // Store implementation
      })),
      { name: 'store-storage' }
    ),
    { name: 'Store' }
  )
)
```

## Custom Middleware

```tsx
import { StateCreator, StoreMutatorIdentifier } from 'zustand'

// Logging middleware
type Logger = <
  T,
  Mps extends [StoreMutatorIdentifier, unknown][] = [],
  Mcs extends [StoreMutatorIdentifier, unknown][] = []
>(
  f: StateCreator<T, Mps, Mcs>,
  name?: string
) => StateCreator<T, Mps, Mcs>

const logger: Logger = (f, name) => (set, get, store) => {
  const loggedSet: typeof set = (...args) => {
    console.log(`[${name}] applying`, args)
    set(...args)
    console.log(`[${name}] new state`, get())
  }
  return f(loggedSet, get, store)
}

// Kullanım
const useStore = create<Store>()(
  logger(
    (set) => ({
      count: 0,
      increment: () => set((state) => ({ count: state.count + 1 })),
    }),
    'CounterStore'
  )
)
```

## İlgili Kurallar

- [store-basics.md](store-basics.md)
- [store-slices.md](store-slices.md)

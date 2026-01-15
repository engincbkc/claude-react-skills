---
name: zustand-patterns
description: Zustand state management best practices. Global state, store tasarımı, slice pattern veya persist middleware gerektiğinde kullan.
---

# Zustand Patterns

Bu skill Zustand state management kullanım kalıplarını içerir.

## Temel Store Yapısı

### Basit Store

```tsx
import { create } from 'zustand'

interface CounterState {
  count: number
  increment: () => void
  decrement: () => void
  reset: () => void
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}))

// Kullanım
function Counter() {
  const count = useCounterStore((state) => state.count)
  const increment = useCounterStore((state) => state.increment)

  return (
    <button onClick={increment}>{count}</button>
  )
}
```

### TypeScript ile Güçlü Typing

```tsx
import { create } from 'zustand'

// State ve Actions'ı ayır
interface TimerState {
  seconds: number
  isRunning: boolean
  mode: 'work' | 'break'
}

interface TimerActions {
  start: () => void
  pause: () => void
  reset: () => void
  tick: () => void
  setMode: (mode: TimerState['mode']) => void
}

type TimerStore = TimerState & TimerActions

const initialState: TimerState = {
  seconds: 25 * 60,
  isRunning: false,
  mode: 'work',
}

export const useTimerStore = create<TimerStore>((set) => ({
  ...initialState,

  start: () => set({ isRunning: true }),
  pause: () => set({ isRunning: false }),
  reset: () => set(initialState),
  tick: () => set((state) => ({ seconds: Math.max(0, state.seconds - 1) })),
  setMode: (mode) => set({ mode }),
}))
```

## Selector Pattern (Performance)

### YANLIS - Tüm store'u subscribe etmek

```tsx
// Her state değişiminde component re-render olur!
function Timer() {
  const store = useTimerStore()
  return <div>{store.seconds}</div>
}
```

### DOGRU - Granular selectors

```tsx
// Sadece seconds değişince re-render
function TimerDisplay() {
  const seconds = useTimerStore((state) => state.seconds)
  return <div>{formatTime(seconds)}</div>
}

// Sadece isRunning değişince re-render
function TimerControls() {
  const isRunning = useTimerStore((state) => state.isRunning)
  const start = useTimerStore((state) => state.start)
  const pause = useTimerStore((state) => state.pause)

  return (
    <button onClick={isRunning ? pause : start}>
      {isRunning ? 'Pause' : 'Start'}
    </button>
  )
}
```

### Multiple Values ile Selector

```tsx
import { useShallow } from 'zustand/react/shallow'

// YANLIS - Her seferinde yeni object reference
function Timer() {
  const { seconds, isRunning } = useTimerStore((state) => ({
    seconds: state.seconds,
    isRunning: state.isRunning,
  }))
  // Her render'da re-render (referans değişiyor)
}

// DOGRU - useShallow ile
function Timer() {
  const { seconds, isRunning } = useTimerStore(
    useShallow((state) => ({
      seconds: state.seconds,
      isRunning: state.isRunning,
    }))
  )
}

// ALTERNATIF - Ayrı selectors
function Timer() {
  const seconds = useTimerStore((state) => state.seconds)
  const isRunning = useTimerStore((state) => state.isRunning)
}
```

## Slice Pattern (Büyük Store'lar)

```tsx
import { create, StateCreator } from 'zustand'

// User slice
interface UserSlice {
  user: User | null
  login: (credentials: Credentials) => Promise<void>
  logout: () => void
}

const createUserSlice: StateCreator<
  UserSlice & SettingsSlice,
  [],
  [],
  UserSlice
> = (set) => ({
  user: null,
  login: async (credentials) => {
    const user = await api.login(credentials)
    set({ user })
  },
  logout: () => set({ user: null }),
})

// Settings slice
interface SettingsSlice {
  theme: 'light' | 'dark'
  language: string
  setTheme: (theme: 'light' | 'dark') => void
  setLanguage: (lang: string) => void
}

const createSettingsSlice: StateCreator<
  UserSlice & SettingsSlice,
  [],
  [],
  SettingsSlice
> = (set) => ({
  theme: 'light',
  language: 'tr',
  setTheme: (theme) => set({ theme }),
  setLanguage: (language) => set({ language }),
})

// Combined store
type AppStore = UserSlice & SettingsSlice

export const useAppStore = create<AppStore>()((...args) => ({
  ...createUserSlice(...args),
  ...createSettingsSlice(...args),
}))
```

## Persist Middleware

```tsx
import { create } from 'zustand'
import { persist, createJSONStorage } from 'zustand/middleware'

interface SettingsStore {
  theme: 'light' | 'dark'
  language: string
  setTheme: (theme: 'light' | 'dark') => void
}

export const useSettingsStore = create<SettingsStore>()(
  persist(
    (set) => ({
      theme: 'light',
      language: 'tr',
      setTheme: (theme) => set({ theme }),
    }),
    {
      name: 'settings-storage', // localStorage key
      storage: createJSONStorage(() => localStorage),

      // Sadece belirli alanları persist et
      partialize: (state) => ({
        theme: state.theme,
        language: state.language,
      }),
    }
  )
)
```

## Immer Middleware (Immutable Updates)

```tsx
import { create } from 'zustand'
import { immer } from 'zustand/middleware/immer'

interface Task {
  id: string
  title: string
  completed: boolean
}

interface TaskStore {
  tasks: Task[]
  addTask: (title: string) => void
  toggleTask: (id: string) => void
  updateTask: (id: string, updates: Partial<Task>) => void
}

export const useTaskStore = create<TaskStore>()(
  immer((set) => ({
    tasks: [],

    addTask: (title) => set((state) => {
      state.tasks.push({
        id: crypto.randomUUID(),
        title,
        completed: false,
      })
    }),

    toggleTask: (id) => set((state) => {
      const task = state.tasks.find(t => t.id === id)
      if (task) task.completed = !task.completed
    }),

    updateTask: (id, updates) => set((state) => {
      const task = state.tasks.find(t => t.id === id)
      if (task) Object.assign(task, updates)
    }),
  }))
)
```

## Store Outside React

```tsx
// API calls veya utilities'de kullanım
import { useTaskStore } from '@/stores/task-store'

// getState() ile mevcut state'i oku
export async function syncTasks() {
  const tasks = useTaskStore.getState().tasks
  await api.syncTasks(tasks)
}

// setState() ile dışarıdan güncelle
export function resetAllStores() {
  useTaskStore.setState({ tasks: [] })
  useSettingsStore.setState({ theme: 'light' })
}

// subscribe() ile değişiklikleri dinle
const unsubscribe = useTaskStore.subscribe(
  (state) => console.log('Tasks changed:', state.tasks)
)
```

## DevTools Integration

```tsx
import { create } from 'zustand'
import { devtools } from 'zustand/middleware'

export const useStore = create<StoreState>()(
  devtools(
    (set) => ({
      // ... store implementation
    }),
    {
      name: 'MyStore', // Redux DevTools'da görünecek isim
      enabled: process.env.NODE_ENV === 'development',
    }
  )
)
```

## Best Practices Özet

| Pattern | Ne Zaman |
|---------|----------|
| Granular selectors | Her zaman - default pattern |
| useShallow | Birden fazla değer seçerken |
| Slice pattern | Store büyüdüğünde (5+ actions) |
| Persist | User preferences, auth token |
| Immer | Nested state updates |
| DevTools | Development ortamında |

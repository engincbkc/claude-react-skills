# Zustand Store Basics

**Kategori:** Store
**Etki:** HIGH
**Etiketler:** `zustand`, `store`, `typescript`

## Temel Store Yapısı

```tsx
import { create } from 'zustand'

// State ve Actions ayrı interface'ler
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

// Initial state ayrı tanımla
const initialState: TimerState = {
  seconds: 25 * 60,
  isRunning: false,
  mode: 'work',
}

// Store oluştur
export const useTimerStore = create<TimerStore>((set) => ({
  ...initialState,

  start: () => set({ isRunning: true }),
  pause: () => set({ isRunning: false }),
  reset: () => set(initialState),
  tick: () => set((state) => ({
    seconds: Math.max(0, state.seconds - 1)
  })),
  setMode: (mode) => set({ mode }),
}))
```

## Functional Updates

```tsx
// YANLIŞ - State'e doğrudan erişim
const useStore = create((set) => ({
  count: 0,
  increment: () => set({ count: useStore.getState().count + 1 }),
}))

// DOĞRU - Functional update
const useStore = create<Store>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  incrementBy: (amount: number) => set((state) => ({
    count: state.count + amount
  })),
}))
```

## Get ile Async Actions

```tsx
interface AuthStore {
  user: User | null
  isLoading: boolean
  error: string | null
  login: (credentials: Credentials) => Promise<void>
  logout: () => void
}

export const useAuthStore = create<AuthStore>((set, get) => ({
  user: null,
  isLoading: false,
  error: null,

  login: async (credentials) => {
    set({ isLoading: true, error: null })

    try {
      const user = await api.login(credentials)
      set({ user, isLoading: false })
    } catch (error) {
      set({
        error: error instanceof Error ? error.message : 'Login failed',
        isLoading: false
      })
    }
  },

  logout: () => {
    // get() ile mevcut state'e eriş
    const currentUser = get().user
    if (currentUser) {
      api.logout(currentUser.id)
    }
    set({ user: null })
  },
}))
```

## Store Dışında Kullanım

```tsx
// Component dışında state okuma
export function getCurrentUser() {
  return useAuthStore.getState().user
}

// Component dışında state güncelleme
export function forceLogout() {
  useAuthStore.setState({ user: null })
}

// Subscribe ile değişiklikleri dinleme
const unsubscribe = useAuthStore.subscribe((state) => {
  console.log('Auth state changed:', state.user)
})
```

## İlgili Kurallar

- [store-selectors.md](store-selectors.md)
- [store-slices.md](store-slices.md)

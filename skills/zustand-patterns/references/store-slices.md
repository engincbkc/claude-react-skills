# Zustand Slice Pattern

**Kategori:** Slices
**Etki:** MEDIUM
**Etiketler:** `slices`, `modular`, `scalability`

## Problem

Tek bir büyük store, bakımı zorlaştırır ve kod organizasyonunu bozar.

## Slice Pattern

```tsx
import { create, StateCreator } from 'zustand'

// ===== User Slice =====
interface UserSlice {
  user: User | null
  isAuthenticated: boolean
  login: (credentials: Credentials) => Promise<void>
  logout: () => void
}

const createUserSlice: StateCreator<
  AppStore,
  [],
  [],
  UserSlice
> = (set) => ({
  user: null,
  isAuthenticated: false,

  login: async (credentials) => {
    const user = await api.login(credentials)
    set({ user, isAuthenticated: true })
  },

  logout: () => set({ user: null, isAuthenticated: false }),
})

// ===== Settings Slice =====
interface SettingsSlice {
  theme: 'light' | 'dark'
  language: string
  setTheme: (theme: 'light' | 'dark') => void
  setLanguage: (lang: string) => void
}

const createSettingsSlice: StateCreator<
  AppStore,
  [],
  [],
  SettingsSlice
> = (set) => ({
  theme: 'light',
  language: 'tr',

  setTheme: (theme) => set({ theme }),
  setLanguage: (language) => set({ language }),
})

// ===== UI Slice =====
interface UISlice {
  sidebarOpen: boolean
  modalOpen: boolean
  toggleSidebar: () => void
  setModalOpen: (open: boolean) => void
}

const createUISlice: StateCreator<
  AppStore,
  [],
  [],
  UISlice
> = (set) => ({
  sidebarOpen: true,
  modalOpen: false,

  toggleSidebar: () => set((state) => ({ sidebarOpen: !state.sidebarOpen })),
  setModalOpen: (modalOpen) => set({ modalOpen }),
})

// ===== Combined Store =====
type AppStore = UserSlice & SettingsSlice & UISlice

export const useAppStore = create<AppStore>()((...args) => ({
  ...createUserSlice(...args),
  ...createSettingsSlice(...args),
  ...createUISlice(...args),
}))
```

## Slice'lar Arası İletişim

```tsx
// Bir slice başka slice'ın state'ine erişebilir
const createNotificationSlice: StateCreator<
  AppStore,
  [],
  [],
  NotificationSlice
> = (set, get) => ({
  notifications: [],

  addNotification: (message) => {
    // Başka slice'ın state'ine eriş
    const { user } = get()

    set((state) => ({
      notifications: [
        ...state.notifications,
        {
          id: crypto.randomUUID(),
          message,
          userId: user?.id,
          timestamp: Date.now(),
        },
      ],
    }))
  },
})
```

## Middleware ile Slice Pattern

```tsx
import { devtools, persist } from 'zustand/middleware'

type AppStore = UserSlice & SettingsSlice

export const useAppStore = create<AppStore>()(
  devtools(
    persist(
      (...args) => ({
        ...createUserSlice(...args),
        ...createSettingsSlice(...args),
      }),
      {
        name: 'app-storage',
        // Sadece belirli alanları persist et
        partialize: (state) => ({
          theme: state.theme,
          language: state.language,
        }),
      }
    ),
    { name: 'AppStore' }
  )
)
```

## Dosya Organizasyonu

```
src/stores/
├── index.ts              # Combined store export
├── slices/
│   ├── user-slice.ts
│   ├── settings-slice.ts
│   ├── ui-slice.ts
│   └── notification-slice.ts
└── types.ts              # Shared types
```

```tsx
// stores/index.ts
import { create } from 'zustand'
import { createUserSlice, UserSlice } from './slices/user-slice'
import { createSettingsSlice, SettingsSlice } from './slices/settings-slice'

export type AppStore = UserSlice & SettingsSlice

export const useAppStore = create<AppStore>()((...args) => ({
  ...createUserSlice(...args),
  ...createSettingsSlice(...args),
}))
```

## Ne Zaman Slice Pattern Kullanılmalı

| Store Boyutu | Slice Pattern |
|--------------|---------------|
| < 5 state + 5 action | ❌ Gereksiz |
| 5-15 state + actions | ⚠️ Değerlendir |
| > 15 state + actions | ✅ Önerilir |
| Birden fazla domain | ✅ Önerilir |

## İlgili Kurallar

- [store-basics.md](store-basics.md)
- [store-middleware.md](store-middleware.md)

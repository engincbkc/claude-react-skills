# Zustand Selectors

**Kategori:** Selectors
**Etki:** HIGH
**Etiketler:** `selectors`, `performance`, `re-render`

## Problem

Tüm store'u subscribe etmek, herhangi bir state değişiminde component'in re-render olmasına neden olur.

## Yanlış Kullanım

```tsx
// YANLIŞ - Tüm store'u subscribe
function Timer() {
  const store = useTimerStore()  // Her state değişiminde re-render!

  return <div>{store.seconds}</div>
}

// YANLIŞ - Destructuring ile tüm store
function Timer() {
  const { seconds, isRunning, mode, start, pause } = useTimerStore()
  // Yine tüm state'e subscribe

  return <div>{seconds}</div>
}
```

## Doğru Kullanım - Granular Selectors

```tsx
// DOĞRU - Sadece ihtiyaç duyulan state
function TimerDisplay() {
  // Sadece seconds değişince re-render
  const seconds = useTimerStore((state) => state.seconds)

  return <div>{formatTime(seconds)}</div>
}

function TimerControls() {
  // Sadece isRunning değişince re-render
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

## useShallow ile Multiple Selectors

```tsx
import { useShallow } from 'zustand/react/shallow'

// YANLIŞ - Her render'da yeni object reference
function Timer() {
  const { seconds, isRunning } = useTimerStore((state) => ({
    seconds: state.seconds,
    isRunning: state.isRunning,
  }))
  // Her render'da re-render çünkü object reference değişiyor
}

// DOĞRU - useShallow ile shallow comparison
function Timer() {
  const { seconds, isRunning } = useTimerStore(
    useShallow((state) => ({
      seconds: state.seconds,
      isRunning: state.isRunning,
    }))
  )
}

// ALTERNATIF - Ayrı selectors (daha basit)
function Timer() {
  const seconds = useTimerStore((state) => state.seconds)
  const isRunning = useTimerStore((state) => state.isRunning)
}
```

## Selector Functions

```tsx
// Reusable selector functions
const selectSeconds = (state: TimerStore) => state.seconds
const selectIsRunning = (state: TimerStore) => state.isRunning
const selectMode = (state: TimerStore) => state.mode

// Computed selectors
const selectFormattedTime = (state: TimerStore) => {
  const minutes = Math.floor(state.seconds / 60)
  const secs = state.seconds % 60
  return `${minutes}:${secs.toString().padStart(2, '0')}`
}

// Kullanım
function Timer() {
  const formattedTime = useTimerStore(selectFormattedTime)
  return <div>{formattedTime}</div>
}
```

## Actions için Selectors

```tsx
// Actions stable olduğu için tek seferde alınabilir
function TimerControls() {
  // Bu OK - actions hiç değişmez
  const { start, pause, reset } = useTimerStore(
    useShallow((state) => ({
      start: state.start,
      pause: state.pause,
      reset: state.reset,
    }))
  )

  // Veya ayrı ayrı (overhead minimal)
  const start = useTimerStore((state) => state.start)
  const pause = useTimerStore((state) => state.pause)

  return (...)
}
```

## Performans Karşılaştırması

| Pattern | Re-render Tetikleme | Önerilen |
|---------|---------------------|----------|
| `useStore()` | Her state değişimi | ❌ Hayır |
| `useStore(state => state.x)` | Sadece x değişince | ✅ Evet |
| `useStore(useShallow(...))` | Shallow compare | ✅ Evet |
| Ayrı selectors | Her biri bağımsız | ✅ Evet |

## İlgili Kurallar

- [store-basics.md](store-basics.md)
- [store-slices.md](store-slices.md)

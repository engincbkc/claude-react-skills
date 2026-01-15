# Tailwind cn() Utility

**Kategori:** Tailwind
**Etki:** HIGH
**Etiketler:** `tailwind`, `cn`, `class-merge`

## cn() Utility Setup

```tsx
// lib/utils.ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

## Temel Kullanım

```tsx
// String class'ları birleştir
<div className={cn('p-4', 'bg-white', 'rounded')}>

// Conditional class
<div className={cn(
  'p-4',
  isActive && 'bg-blue-500',
  isDisabled && 'opacity-50 pointer-events-none'
)}>

// Object syntax
<div className={cn('p-4', {
  'bg-blue-500': isActive,
  'bg-gray-500': !isActive,
  'opacity-50': isDisabled,
})}>
```

## Class Override

```tsx
// twMerge sayesinde çakışan class'lar override edilir
<div className={cn('p-4', 'p-6')}>  {/* p-6 kazanır */}
<div className={cn('text-red-500', 'text-blue-500')}>  {/* text-blue-500 kazanır */}

// Component prop ile override
function Button({ className, ...props }: ButtonProps) {
  return (
    <button
      className={cn(
        'bg-primary text-white px-4 py-2',  // Default
        className  // User override (sonda olmalı)
      )}
      {...props}
    />
  )
}

// Kullanım
<Button className="bg-red-500">  {/* bg-red-500 kazanır */}
```

## Yanlış vs Doğru

```tsx
// YANLIŞ - Template literal
<div className={`p-4 ${isActive ? 'bg-blue-500' : 'bg-gray-500'}`}>

// YANLIŞ - Array join
<div className={['p-4', isActive && 'bg-blue-500'].filter(Boolean).join(' ')}>

// DOĞRU - cn()
<div className={cn('p-4', isActive ? 'bg-blue-500' : 'bg-gray-500')}>
```

## Responsive ve State Class'ları

```tsx
<div className={cn(
  // Base
  'p-4 rounded-lg',

  // Responsive
  'md:p-6 lg:p-8',

  // Hover/Focus states
  'hover:bg-gray-100 focus:ring-2',

  // Dark mode
  'dark:bg-gray-800 dark:text-white',

  // Conditional
  isActive && 'ring-2 ring-blue-500'
)}>
```

## Array Destructuring Pattern

```tsx
// Multiple conditional classes
const stateClasses = [
  isLoading && 'animate-pulse',
  isError && 'border-red-500',
  isSuccess && 'border-green-500',
]

<div className={cn('border rounded p-4', ...stateClasses)}>
```

## İlgili Kurallar

- [tailwind-cva.md](tailwind-cva.md)
- [component-structure.md](component-structure.md)

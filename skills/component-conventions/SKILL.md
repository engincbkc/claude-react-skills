---
name: component-conventions
description: React component yazım kuralları, Radix UI + Tailwind CSS patterns, form handling ve accessibility. Yeni component yazarken veya mevcut component'i refactor ederken kullan.
---

# Component Conventions

Bu skill React component yazım kurallarını, UI patterns ve accessibility pratiklerini içerir.

## Component Yapısı

### Dosya Organizasyonu

```
src/components/
├── ui/                    # Primitive UI components (button, input, etc.)
│   ├── button.tsx
│   ├── input.tsx
│   └── dialog.tsx
├── layout/                # Layout components
│   ├── app-layout.tsx
│   ├── app-sidebar.tsx
│   └── app-header.tsx
├── [feature]/             # Feature-specific components
│   ├── [feature]-card.tsx
│   ├── [feature]-form.tsx
│   ├── [feature]-list.tsx
│   └── store.ts           # Feature-specific store (zustand)
└── hooks/                 # Shared hooks
    └── use-[hook-name].ts
```

### Component Template

```tsx
import { forwardRef, type ComponentPropsWithoutRef } from 'react'
import { cn } from '@/lib/utils'

// Types at the top
interface CardProps extends ComponentPropsWithoutRef<'div'> {
  variant?: 'default' | 'outlined'
  size?: 'sm' | 'md' | 'lg'
}

// Component with forwardRef for composability
export const Card = forwardRef<HTMLDivElement, CardProps>(
  ({ className, variant = 'default', size = 'md', children, ...props }, ref) => {
    return (
      <div
        ref={ref}
        className={cn(
          // Base styles
          'rounded-lg border bg-card text-card-foreground shadow-sm',
          // Variant styles
          variant === 'outlined' && 'border-2',
          // Size styles
          size === 'sm' && 'p-3',
          size === 'md' && 'p-4',
          size === 'lg' && 'p-6',
          className
        )}
        {...props}
      >
        {children}
      </div>
    )
  }
)

Card.displayName = 'Card'
```

## Tailwind CSS Patterns

### cn() Utility ile Class Merging

```tsx
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

// Kullanım
<div className={cn(
  'base-class',
  condition && 'conditional-class',
  className // prop olarak gelen class'ı override için sona koy
)}>
```

### Conditional Styling

```tsx
// YANLIS - String concatenation
<div className={`p-4 ${isActive ? 'bg-blue-500' : 'bg-gray-500'}`}>

// DOGRU - cn() ile
<div className={cn(
  'p-4',
  isActive ? 'bg-blue-500' : 'bg-gray-500'
)}>

// DOGRU - Object syntax
<div className={cn('p-4', {
  'bg-blue-500': isActive,
  'bg-gray-500': !isActive,
  'opacity-50': isDisabled,
})}>
```

### Class Variance Authority (CVA)

```tsx
import { cva, type VariantProps } from 'class-variance-authority'

const buttonVariants = cva(
  // Base styles
  'inline-flex items-center justify-center rounded-md font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
        outline: 'border border-input bg-background hover:bg-accent',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
      },
      size: {
        sm: 'h-8 px-3 text-xs',
        md: 'h-10 px-4 text-sm',
        lg: 'h-12 px-6 text-base',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'md',
    },
  }
)

interface ButtonProps
  extends ComponentPropsWithoutRef<'button'>,
    VariantProps<typeof buttonVariants> {}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, ...props }, ref) => (
    <button
      ref={ref}
      className={cn(buttonVariants({ variant, size }), className)}
      {...props}
    />
  )
)
```

## Radix UI Patterns

### Dialog/Modal Pattern

```tsx
import * as Dialog from '@radix-ui/react-dialog'
import { X } from 'lucide-react'

interface ModalProps {
  open: boolean
  onOpenChange: (open: boolean) => void
  title: string
  children: React.ReactNode
}

export function Modal({ open, onOpenChange, title, children }: ModalProps) {
  return (
    <Dialog.Root open={open} onOpenChange={onOpenChange}>
      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50 data-[state=open]:animate-in data-[state=closed]:animate-out" />
        <Dialog.Content className="fixed left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 rounded-lg bg-background p-6 shadow-lg">
          <Dialog.Title className="text-lg font-semibold">
            {title}
          </Dialog.Title>

          {children}

          <Dialog.Close asChild>
            <button className="absolute right-4 top-4" aria-label="Close">
              <X className="h-4 w-4" />
            </button>
          </Dialog.Close>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  )
}
```

### Controlled vs Uncontrolled

```tsx
// Uncontrolled - Radix kendi state'ini yönetir
<Dialog.Root>
  <Dialog.Trigger>Open</Dialog.Trigger>
  {/* ... */}
</Dialog.Root>

// Controlled - Siz state'i yönetirsiniz
const [open, setOpen] = useState(false)

<Dialog.Root open={open} onOpenChange={setOpen}>
  {/* ... */}
</Dialog.Root>

// Programmatic close
const handleSubmit = async (data: FormData) => {
  await saveData(data)
  setOpen(false) // Modal'ı kapat
}
```

## Form Patterns (React Hook Form + Zod)

### Form Setup

```tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const taskSchema = z.object({
  title: z.string().min(1, 'Title is required').max(100),
  description: z.string().optional(),
  priority: z.enum(['low', 'medium', 'high']),
  dueDate: z.date().optional(),
})

type TaskFormData = z.infer<typeof taskSchema>

export function TaskForm({ onSubmit }: { onSubmit: (data: TaskFormData) => void }) {
  const form = useForm<TaskFormData>({
    resolver: zodResolver(taskSchema),
    defaultValues: {
      title: '',
      description: '',
      priority: 'medium',
    },
  })

  return (
    <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <Label htmlFor="title">Title</Label>
        <Input
          id="title"
          {...form.register('title')}
          aria-invalid={!!form.formState.errors.title}
        />
        {form.formState.errors.title && (
          <p className="text-sm text-destructive">
            {form.formState.errors.title.message}
          </p>
        )}
      </div>

      <Button type="submit" disabled={form.formState.isSubmitting}>
        {form.formState.isSubmitting ? 'Saving...' : 'Save'}
      </Button>
    </form>
  )
}
```

### Form Field Component

```tsx
interface FormFieldProps {
  label: string
  error?: string
  children: React.ReactNode
}

export function FormField({ label, error, children }: FormFieldProps) {
  return (
    <div className="space-y-2">
      <Label>{label}</Label>
      {children}
      {error && (
        <p className="text-sm text-destructive" role="alert">
          {error}
        </p>
      )}
    </div>
  )
}
```

## Accessibility (a11y)

### Temel Kurallar

```tsx
// YANLIS - div as button
<div onClick={handleClick}>Click me</div>

// DOGRU - semantic button
<button onClick={handleClick}>Click me</button>

// YANLIS - image without alt
<img src="/logo.png" />

// DOGRU
<img src="/logo.png" alt="Company Logo" />
// Decorative image
<img src="/decorative.png" alt="" aria-hidden="true" />

// YANLIS - click handler on non-interactive element
<span onClick={handleClick}>Delete</span>

// DOGRU - button with aria-label
<button onClick={handleClick} aria-label="Delete item">
  <TrashIcon />
</button>
```

### Focus Management

```tsx
// Dialog açıldığında focus
const inputRef = useRef<HTMLInputElement>(null)

useEffect(() => {
  if (open) {
    inputRef.current?.focus()
  }
}, [open])

// Keyboard navigation
const handleKeyDown = (e: React.KeyboardEvent) => {
  if (e.key === 'Escape') {
    onClose()
  }
}
```

### Loading States

```tsx
// DOGRU - aria-busy ile
<button disabled={isLoading} aria-busy={isLoading}>
  {isLoading ? 'Loading...' : 'Submit'}
</button>

// Screen reader announcements
<div role="status" aria-live="polite">
  {isLoading && 'Loading data...'}
  {error && `Error: ${error.message}`}
</div>
```

## Animation Patterns (Framer Motion)

```tsx
import { motion, AnimatePresence } from 'framer-motion'

// List animations
<AnimatePresence>
  {items.map(item => (
    <motion.div
      key={item.id}
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: -20 }}
      layout // Layout animasyonu
    >
      <ItemCard item={item} />
    </motion.div>
  ))}
</AnimatePresence>

// Page transitions
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.3 }}
>
  <PageContent />
</motion.div>
```

## Best Practices Özet

| Kural | Açıklama |
|-------|----------|
| forwardRef | Tüm UI components'da kullan |
| cn() | Class merging için |
| CVA | Variant-based styling |
| Controlled components | Form ve modal state için |
| Semantic HTML | Accessibility için |
| aria attributes | Screen reader support |
| Error boundaries | Component-level error handling |

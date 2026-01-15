# Component Structure

**Kategori:** Component
**Etki:** HIGH
**Etiketler:** `structure`, `typescript`, `forwardRef`

## Temel Component Template

```tsx
import { forwardRef, type ComponentPropsWithoutRef } from 'react'
import { cn } from '@/lib/utils'

// 1. Types/Interfaces
interface CardProps extends ComponentPropsWithoutRef<'div'> {
  variant?: 'default' | 'outlined' | 'ghost'
  size?: 'sm' | 'md' | 'lg'
}

// 2. Component with forwardRef
export const Card = forwardRef<HTMLDivElement, CardProps>(
  ({ className, variant = 'default', size = 'md', children, ...props }, ref) => {
    return (
      <div
        ref={ref}
        className={cn(
          // Base styles
          'rounded-lg border bg-card text-card-foreground',
          // Variant styles
          variant === 'default' && 'shadow-sm',
          variant === 'outlined' && 'border-2 shadow-none',
          variant === 'ghost' && 'border-transparent shadow-none',
          // Size styles
          size === 'sm' && 'p-3',
          size === 'md' && 'p-4',
          size === 'lg' && 'p-6',
          // User className (override için sonda)
          className
        )}
        {...props}
      >
        {children}
      </div>
    )
  }
)

// 3. Display name
Card.displayName = 'Card'
```

## Dosya Organizasyonu

```
src/components/
├── ui/                         # Primitive components
│   ├── button.tsx
│   ├── input.tsx
│   ├── card.tsx
│   └── dialog.tsx
├── layout/                     # Layout components
│   ├── app-layout.tsx
│   ├── app-sidebar.tsx
│   └── app-header.tsx
├── [feature]/                  # Feature components
│   ├── [feature]-card.tsx
│   ├── [feature]-form.tsx
│   ├── [feature]-list.tsx
│   ├── store.ts               # Feature store
│   └── types.ts               # Feature types
└── hooks/                      # Shared hooks
    └── use-[name].ts
```

## Compound Components

```tsx
// Compound component pattern
interface AccordionContextValue {
  openItems: string[]
  toggleItem: (id: string) => void
}

const AccordionContext = createContext<AccordionContextValue | null>(null)

// Root component
export function Accordion({ children }: { children: ReactNode }) {
  const [openItems, setOpenItems] = useState<string[]>([])

  const toggleItem = useCallback((id: string) => {
    setOpenItems((prev) =>
      prev.includes(id)
        ? prev.filter((item) => item !== id)
        : [...prev, id]
    )
  }, [])

  return (
    <AccordionContext.Provider value={{ openItems, toggleItem }}>
      <div className="space-y-2">{children}</div>
    </AccordionContext.Provider>
  )
}

// Sub-components
Accordion.Item = function AccordionItem({ id, children }: AccordionItemProps) {
  const context = useContext(AccordionContext)
  if (!context) throw new Error('AccordionItem must be used within Accordion')

  const isOpen = context.openItems.includes(id)

  return (
    <div className="border rounded">
      {children}
      {isOpen && <div className="p-4">{/* content */}</div>}
    </div>
  )
}

// Kullanım
<Accordion>
  <Accordion.Item id="1">Item 1</Accordion.Item>
  <Accordion.Item id="2">Item 2</Accordion.Item>
</Accordion>
```

## Props Pattern

```tsx
// Polymorphic component
interface ButtonProps<T extends ElementType = 'button'> {
  as?: T
  variant?: 'default' | 'outline'
}

type PolymorphicProps<T extends ElementType> = ButtonProps<T> &
  Omit<ComponentPropsWithoutRef<T>, keyof ButtonProps<T>>

export function Button<T extends ElementType = 'button'>({
  as,
  variant = 'default',
  className,
  ...props
}: PolymorphicProps<T>) {
  const Component = as || 'button'

  return (
    <Component
      className={cn(
        'inline-flex items-center justify-center',
        variant === 'default' && 'bg-primary text-primary-foreground',
        variant === 'outline' && 'border bg-background',
        className
      )}
      {...props}
    />
  )
}

// Kullanım
<Button>Click me</Button>
<Button as="a" href="/link">Link</Button>
<Button as={Link} to="/route">Router Link</Button>
```

## İlgili Kurallar

- [tailwind-cn.md](tailwind-cn.md)
- [tailwind-cva.md](tailwind-cva.md)

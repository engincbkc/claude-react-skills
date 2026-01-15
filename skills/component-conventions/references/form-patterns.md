# Form Patterns (React Hook Form + Zod)

**Kategori:** Forms
**Etki:** HIGH
**Etiketler:** `form`, `validation`, `zod`

## Form Setup

```tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

// 1. Schema tanımla
const taskSchema = z.object({
  title: z.string()
    .min(1, 'Title is required')
    .max(100, 'Title must be less than 100 characters'),
  description: z.string().optional(),
  priority: z.enum(['low', 'medium', 'high']),
  dueDate: z.date().optional(),
  assigneeId: z.string().nullable(),
})

// 2. Type inference
type TaskFormData = z.infer<typeof taskSchema>

// 3. Form component
export function TaskForm({ onSubmit }: { onSubmit: (data: TaskFormData) => void }) {
  const form = useForm<TaskFormData>({
    resolver: zodResolver(taskSchema),
    defaultValues: {
      title: '',
      description: '',
      priority: 'medium',
      dueDate: undefined,
      assigneeId: null,
    },
  })

  return (
    <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
      {/* Title field */}
      <div className="space-y-2">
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

      {/* Priority select */}
      <div className="space-y-2">
        <Label htmlFor="priority">Priority</Label>
        <Controller
          name="priority"
          control={form.control}
          render={({ field }) => (
            <Select value={field.value} onValueChange={field.onChange}>
              <SelectTrigger>
                <SelectValue />
              </SelectTrigger>
              <SelectContent>
                <SelectItem value="low">Low</SelectItem>
                <SelectItem value="medium">Medium</SelectItem>
                <SelectItem value="high">High</SelectItem>
              </SelectContent>
            </Select>
          )}
        />
      </div>

      <Button type="submit" disabled={form.formState.isSubmitting}>
        {form.formState.isSubmitting ? 'Saving...' : 'Save'}
      </Button>
    </form>
  )
}
```

## Form Field Component

```tsx
// Reusable form field wrapper
interface FormFieldProps {
  label: string
  error?: string
  required?: boolean
  children: React.ReactNode
}

export function FormField({ label, error, required, children }: FormFieldProps) {
  return (
    <div className="space-y-2">
      <Label>
        {label}
        {required && <span className="text-destructive ml-1">*</span>}
      </Label>
      {children}
      {error && (
        <p className="text-sm text-destructive" role="alert">
          {error}
        </p>
      )}
    </div>
  )
}

// Kullanım
<FormField
  label="Title"
  required
  error={form.formState.errors.title?.message}
>
  <Input {...form.register('title')} />
</FormField>
```

## Edit Form Pattern

```tsx
interface EditTaskFormProps {
  task: Task
  onSubmit: (data: TaskFormData) => void
  onCancel: () => void
}

export function EditTaskForm({ task, onSubmit, onCancel }: EditTaskFormProps) {
  const form = useForm<TaskFormData>({
    resolver: zodResolver(taskSchema),
    defaultValues: {
      title: task.title,
      description: task.description ?? '',
      priority: task.priority,
      dueDate: task.dueDate ? new Date(task.dueDate) : undefined,
      assigneeId: task.assigneeId,
    },
  })

  // Form değişikliklerini izle
  const isDirty = form.formState.isDirty

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      {/* ... fields */}

      <div className="flex gap-2">
        <Button type="button" variant="outline" onClick={onCancel}>
          Cancel
        </Button>
        <Button type="submit" disabled={!isDirty || form.formState.isSubmitting}>
          Save Changes
        </Button>
      </div>
    </form>
  )
}
```

## Form ile Mutation

```tsx
function TaskForm() {
  const createTask = useCreateTask()
  const form = useForm<TaskFormData>({
    resolver: zodResolver(taskSchema),
  })

  const onSubmit = async (data: TaskFormData) => {
    try {
      await createTask.mutateAsync(data)
      form.reset()
      toast.success('Task created')
    } catch (error) {
      toast.error('Failed to create task')
    }
  }

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      {/* fields */}
    </form>
  )
}
```

## İlgili Kurallar

- [radix-dialog.md](radix-dialog.md)
- [accessibility-forms.md](accessibility-forms.md)

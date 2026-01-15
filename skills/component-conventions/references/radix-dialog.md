# Radix UI Dialog/Modal Pattern

**Kategori:** Radix
**Etki:** HIGH
**Etiketler:** `radix`, `dialog`, `modal`

## Temel Dialog Component

```tsx
import * as Dialog from '@radix-ui/react-dialog'
import { X } from 'lucide-react'
import { cn } from '@/lib/utils'

interface ModalProps {
  open: boolean
  onOpenChange: (open: boolean) => void
  title: string
  description?: string
  children: React.ReactNode
}

export function Modal({
  open,
  onOpenChange,
  title,
  description,
  children,
}: ModalProps) {
  return (
    <Dialog.Root open={open} onOpenChange={onOpenChange}>
      <Dialog.Portal>
        {/* Overlay */}
        <Dialog.Overlay className={cn(
          'fixed inset-0 z-50 bg-black/50',
          'data-[state=open]:animate-in data-[state=closed]:animate-out',
          'data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0'
        )} />

        {/* Content */}
        <Dialog.Content className={cn(
          'fixed left-1/2 top-1/2 z-50 -translate-x-1/2 -translate-y-1/2',
          'w-full max-w-lg rounded-lg bg-background p-6 shadow-lg',
          'data-[state=open]:animate-in data-[state=closed]:animate-out',
          'data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0',
          'data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95'
        )}>
          {/* Header */}
          <Dialog.Title className="text-lg font-semibold">
            {title}
          </Dialog.Title>

          {description && (
            <Dialog.Description className="mt-2 text-sm text-muted-foreground">
              {description}
            </Dialog.Description>
          )}

          {/* Body */}
          <div className="mt-4">
            {children}
          </div>

          {/* Close button */}
          <Dialog.Close asChild>
            <button
              className="absolute right-4 top-4 rounded-sm opacity-70 hover:opacity-100"
              aria-label="Close"
            >
              <X className="h-4 w-4" />
            </button>
          </Dialog.Close>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  )
}
```

## Controlled Dialog

```tsx
function TaskManager() {
  const [isCreateOpen, setIsCreateOpen] = useState(false)
  const [editingTask, setEditingTask] = useState<Task | null>(null)

  const handleCreate = async (data: TaskFormData) => {
    await createTask(data)
    setIsCreateOpen(false)  // Modal'ı kapat
  }

  const handleEdit = async (data: TaskFormData) => {
    if (!editingTask) return
    await updateTask({ ...data, id: editingTask.id })
    setEditingTask(null)  // Modal'ı kapat
  }

  return (
    <div>
      <Button onClick={() => setIsCreateOpen(true)}>
        New Task
      </Button>

      {/* Create Modal */}
      <Modal
        open={isCreateOpen}
        onOpenChange={setIsCreateOpen}
        title="Create Task"
      >
        <TaskForm onSubmit={handleCreate} />
      </Modal>

      {/* Edit Modal */}
      <Modal
        open={!!editingTask}
        onOpenChange={(open) => !open && setEditingTask(null)}
        title="Edit Task"
      >
        {editingTask && (
          <TaskForm task={editingTask} onSubmit={handleEdit} />
        )}
      </Modal>

      {/* Task list */}
      {tasks.map(task => (
        <TaskCard
          key={task.id}
          task={task}
          onEdit={() => setEditingTask(task)}
        />
      ))}
    </div>
  )
}
```

## Confirmation Dialog

```tsx
interface ConfirmDialogProps {
  open: boolean
  onOpenChange: (open: boolean) => void
  title: string
  description: string
  onConfirm: () => void
  confirmText?: string
  cancelText?: string
  variant?: 'default' | 'destructive'
}

export function ConfirmDialog({
  open,
  onOpenChange,
  title,
  description,
  onConfirm,
  confirmText = 'Confirm',
  cancelText = 'Cancel',
  variant = 'default',
}: ConfirmDialogProps) {
  return (
    <Modal open={open} onOpenChange={onOpenChange} title={title}>
      <p className="text-sm text-muted-foreground">{description}</p>

      <div className="mt-4 flex justify-end gap-2">
        <Button variant="outline" onClick={() => onOpenChange(false)}>
          {cancelText}
        </Button>
        <Button
          variant={variant === 'destructive' ? 'destructive' : 'default'}
          onClick={() => {
            onConfirm()
            onOpenChange(false)
          }}
        >
          {confirmText}
        </Button>
      </div>
    </Modal>
  )
}

// Kullanım
const [deleteConfirm, setDeleteConfirm] = useState<Task | null>(null)

<ConfirmDialog
  open={!!deleteConfirm}
  onOpenChange={(open) => !open && setDeleteConfirm(null)}
  title="Delete Task"
  description="Are you sure you want to delete this task? This action cannot be undone."
  variant="destructive"
  confirmText="Delete"
  onConfirm={() => deleteTask(deleteConfirm!.id)}
/>
```

## İlgili Kurallar

- [form-patterns.md](form-patterns.md)
- [accessibility-focus.md](accessibility-focus.md)

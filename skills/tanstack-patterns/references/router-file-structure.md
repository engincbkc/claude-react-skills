# TanStack Router File Structure

**Kategori:** Router
**Etki:** HIGH
**Etiketler:** `routing`, `file-based`, `structure`

## File-Based Routing Yapısı

```
src/routes/
├── __root.tsx              # Root layout (tüm route'ların parent'ı)
├── index.tsx               # / (ana sayfa)
├── _auth.tsx               # Auth layout (login/register için)
├── _auth/
│   ├── login.tsx           # /login
│   └── register.tsx        # /register
├── dashboard.tsx           # Dashboard layout
├── dashboard/
│   ├── index.tsx           # /dashboard
│   ├── $projectId.tsx      # /dashboard/:projectId (dynamic)
│   ├── $projectId/
│   │   └── settings.tsx    # /dashboard/:projectId/settings
│   └── settings.tsx        # /dashboard/settings
└── _public/
    └── about.tsx           # /about (public layout'suz)
```

## Naming Conventions

| Pattern | Örnek | URL | Açıklama |
|---------|-------|-----|----------|
| `index.tsx` | `dashboard/index.tsx` | `/dashboard` | Index route |
| `$param.tsx` | `$projectId.tsx` | `/dashboard/:projectId` | Dynamic segment |
| `_layout.tsx` | `_auth.tsx` | - | Layout (URL'de görünmez) |
| `_layout/` | `_auth/login.tsx` | `/login` | Layout children |
| `$.tsx` | `$.tsx` | `/*` | Catch-all/splat |

## Root Layout

```tsx
// routes/__root.tsx
import { createRootRoute, Outlet } from '@tanstack/react-router'
import { TanStackRouterDevtools } from '@tanstack/router-devtools'

export const Route = createRootRoute({
  component: RootLayout,
})

function RootLayout() {
  return (
    <>
      <Outlet />
      {import.meta.env.DEV && <TanStackRouterDevtools />}
    </>
  )
}
```

## Layout Route

```tsx
// routes/dashboard.tsx
import { createFileRoute, Outlet } from '@tanstack/react-router'

export const Route = createFileRoute('/dashboard')({
  component: DashboardLayout,
})

function DashboardLayout() {
  return (
    <div className="flex">
      <Sidebar />
      <main className="flex-1">
        <Outlet />  {/* Child routes render edilir */}
      </main>
    </div>
  )
}
```

## Pathless Layout (_prefix)

```tsx
// routes/_auth.tsx - URL'de görünmez
import { createFileRoute, Outlet, redirect } from '@tanstack/react-router'

export const Route = createFileRoute('/_auth')({
  beforeLoad: async ({ context }) => {
    // Zaten giriş yapmışsa dashboard'a yönlendir
    if (context.auth.isAuthenticated) {
      throw redirect({ to: '/dashboard' })
    }
  },
  component: AuthLayout,
})

function AuthLayout() {
  return (
    <div className="auth-container">
      <Outlet />
    </div>
  )
}
```

## Dynamic Route

```tsx
// routes/dashboard/$projectId.tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/dashboard/$projectId')({
  component: ProjectPage,
})

function ProjectPage() {
  const { projectId } = Route.useParams()

  return <div>Project: {projectId}</div>
}
```

## İlgili Kurallar

- [router-navigation.md](router-navigation.md)
- [router-loaders.md](router-loaders.md)

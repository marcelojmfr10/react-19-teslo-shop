# AGENTS.md — teslo-shop

Frontend de tienda Teslo: catálogo, filtros, autenticación y administración.

## Stack

- React 19.0.0
- Vite 6.1.0
- TypeScript 5.7.2
- Tailwind CSS 4.3.0
- Zustand 5.1.0
- TanStack Query 5.100.11
- React Router 7.15.1
- Axios 1.16.1
- shadcn/ui 4.7.0
- React Hook Form 7.92.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `vite` |
| `pnpm run build` | `tsc -b && vite build` |
| `pnpm run lint` | `eslint .` |
| `pnpm run preview` | `vite preview` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/shop/` | Páginas, componentes, hooks, actions |
| `src/admin/` | Dashboard y edición de productos |
| `src/auth/` | Login/registro y store Zustand |
| `src/api/tesloApi.ts` | Axios con interceptor de token |
| `src/components/` | ui, custom, rutas protegidas |
| `src/app.router.tsx` | Rutas |

## Arquitectura

- página → hook (React Query) → action → `tesloApi`.
- Sesión en Zustand, revalidada periódicamente.

## Convenciones

- Alias `@/`.
- Formularios con react-hook-form.
- Tailwind 4 + shadcn.

## Precauciones

- Backend `Nest/04-teslo-shop` en puerto 3000.
- Variables de entorno: `VITE_API_URL`. No versionar valores reales.

Más detalle en [README.md](./README.md).

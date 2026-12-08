# teslo-shop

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

## Arquitectura

- página → hook (React Query) → action → `tesloApi`.
- Sesión en Zustand, revalidada periódicamente.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/shop/` | Páginas, componentes, hooks, actions |
| `src/admin/` | Dashboard y edición de productos |
| `src/auth/` | Login/registro y store Zustand |
| `src/api/tesloApi.ts` | Axios con interceptor de token |
| `src/components/` | ui, custom, rutas protegidas |
| `src/app.router.tsx` | Rutas |

## Puesta en marcha

```bash
pnpm install
cp .env.template .env   # completar valores
pnpm run dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `VITE_API_URL`

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `vite` |
| `pnpm run build` | `tsc -b && vite build` |
| `pnpm run lint` | `eslint .` |
| `pnpm run preview` | `vite preview` |

## Notas

- Backend `Nest/04-teslo-shop` en puerto 3000.

# Liga Barrial de Pinsha

App web oficial de la Liga Barrial de Pinsha para gestionar posiciones, equipos, calendario, tarjetas y chat de dirigentes.

## Run & Operate

- `pnpm --filter @workspace/liga-pinsha run dev` — correr la app frontend (puerto asignado por workflow)
- `pnpm --filter @workspace/api-server run dev` — correr el API server (puerto 8080)
- `pnpm run typecheck` — verificar tipos en todos los paquetes
- Required env secrets: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Wouter (router) + Tailwind CSS v4
- Auth & DB: Supabase (auth, Postgres, Realtime para el chat)
- UI: Shadcn/UI components
- API: Express 5 (para health check)

## Where things live

- `artifacts/liga-pinsha/src/` — app React principal
  - `pages/Auth.tsx` — pantalla de login/registro
  - `pages/Home.tsx` — app principal (posiciones, equipos, calendario, tarjetas, chat)
  - `components/ChatDirigentes.tsx` — chat en tiempo real con Supabase Realtime
  - `hooks/useAuth.ts` — hook de autenticación con Supabase
  - `lib/supabase.ts` — cliente Supabase
  - `lib/liga-data.ts` — tipos y datos de la liga (equipos, jugadores, partidos)

## Architecture decisions

- Supabase se usa directamente desde el frontend (no pasa por el API server) para auth, roles y chat realtime
- Los datos de la liga (equipos, partidos) son estáticos en `liga-data.ts` — se pueden migrar a Supabase en el futuro
- Roles de usuario: `usuario`, `dirigente`, `directivo`, `tesorera`, `presidente`
- El chat solo es visible para dirigentes y directiva (RLS en Supabase)

## Product

- Tabla de posiciones por categoría (Señor, Femenino, Sub-40)
- Vista de equipos con plantilla de 18 jugadores por equipo
- Calendario de partidos y resultados
- Control de tarjetas amarillas/rojas con regla automática (3 amarillas = roja)
- Chat privado para dirigentes con moderación (silenciar, borrar mensajes)

## Supabase SQL Migrations

Las migraciones están en `attached_assets/liga-pinsha-extracted/supabase/migrations/`. Deben aplicarse en orden en el proyecto Supabase:
1. `20260523151705_...sql` — tablas profiles, user_roles, chat_messages, funciones RLS
2. `20260523151724_...sql` — migración adicional
3. `20260525010557_...sql` — tabla silenciados
4. `20260525020000_role_codes.sql` — tabla role_codes + función RPC `reclamar_rol` (NUEVA — necesaria para el registro con código de rol)

## User preferences

- App en español
- Proyecto basado en zip `liga-pinsha-v2_1779680003065.zip`

## Gotchas

- `VITE_SUPABASE_URL` puede ir con o sin `https://` — el cliente lo normaliza automáticamente
- Las migraciones de Supabase deben aplicarse antes de que el login/chat funcionen
- El chat realtime requiere que la tabla `chat_messages` tenga `REPLICA IDENTITY FULL` y esté en `supabase_realtime` publication

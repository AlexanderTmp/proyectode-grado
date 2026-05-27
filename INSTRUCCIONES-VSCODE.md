# Liga Barrial de Pinsha — Guía de instalación local en VS Code

## Requisitos previos

Instala estas herramientas **en este orden** antes de continuar:

1. **Node.js 20+** → https://nodejs.org (descarga la versión LTS)
2. **pnpm** → abre una terminal y ejecuta:
   ```
   npm install -g pnpm
   ```
3. **Visual Studio Code** → https://code.visualstudio.com

---

## Paso 1 — Extraer y abrir el proyecto

1. Extrae el archivo `liga-barrial-pinsha.tar.gz`  
   - En Windows: usa 7-Zip o WinRAR  
   - En Mac/Linux: `tar -xzf liga-barrial-pinsha.tar.gz`
2. Abre VS Code → **File > Open Folder** → selecciona la carpeta extraída

---

## Paso 2 — Variables de entorno (Supabase)

Crea un archivo llamado **`.env`** dentro de `artifacts/liga-pinsha/` con este contenido:

```
VITE_SUPABASE_URL=https://TUPROYECTO.supabase.co
VITE_SUPABASE_ANON_KEY="sb_publishable_367j2_ZluBacWd7iQ0LOGA_f5QsIrS6"
```

> Consigue estos valores en tu proyecto Supabase:  
> **Settings → API → Project URL** y **anon public key**

---

## Paso 3 — Instalar dependencias

Abre la terminal integrada de VS Code (**Ctrl+`**) y ejecuta:

```bash
pnpm install
```

Esto instala todas las dependencias del monorepo automáticamente.

---

## Paso 4 — Aplicar migraciones de Supabase

Si aún no las aplicaste, ve a tu proyecto Supabase → **SQL Editor** y ejecuta los archivos en este orden:

```
supabase/migrations/20260523151705_...sql
supabase/migrations/20260523151724_...sql
supabase/migrations/20260525010557_...sql
supabase/migrations/20260525020000_role_codes.sql
```

Los archivos están en la carpeta `attached_assets/liga-pinsha-extracted/supabase/migrations/`  
(si no están incluidos en el zip, están en el proyecto original de Replit)

---

## Paso 5 — Ejecutar la app

Necesitas **dos terminales** abiertas al mismo tiempo:

### Terminal 1 — Frontend (la app principal)
```bash
pnpm --filter @workspace/liga-pinsha run dev
```
→ Abre en el navegador: **http://localhost:5173**

### Terminal 2 — API Server (backend)
```bash
pnpm --filter @workspace/api-server run dev
```
→ Corre en: **http://localhost:8080**

---

## Códigos de acceso iniciales

| Rol | Código |
|-----|--------|
| 👑 Presidente (editor completo) | `presidente2026` |
| 💰 Tesorera | `tesorera2026` |
| 📋 Directivo | `directivo2026` |
| 🏆 Dirigente | `dirigente2026` |

Para ingresar: usa la pestaña **Código** en la pantalla de acceso.

---

## Estructura del proyecto

```
liga-barrial-pinsha/
├── artifacts/
│   ├── liga-pinsha/          ← App principal (React + Vite)
│   │   ├── src/
│   │   │   ├── pages/        ← Auth.tsx, Home.tsx
│   │   │   ├── components/   ← ChatDirigentes.tsx
│   │   │   ├── hooks/        ← useAuth.ts, useAdminSession.ts
│   │   │   └── lib/          ← supabase.ts, liga-data.ts, admin-store.ts
│   │   └── .env              ← ← CREAR ESTE ARCHIVO (ver Paso 2)
│   └── api-server/           ← Backend Express (healthcheck)
├── pnpm-workspace.yaml
└── package.json
```

---

## Solución de problemas comunes

| Problema | Solución |
|---------|---------|
| `pnpm: command not found` | Ejecuta `npm install -g pnpm` primero |
| Pantalla en blanco / error CORS | Verifica que `VITE_SUPABASE_URL` en `.env` sea correcto |
| "Email not confirmed" al registrarse | En Supabase: Authentication → Providers → Email → desactiva "Confirm email" |
| El chat no funciona | Aplica las 4 migraciones SQL en Supabase |
| Puerto en uso | Cambia el puerto en `artifacts/liga-pinsha/vite.config.ts` |

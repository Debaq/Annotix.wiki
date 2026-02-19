# 03 · Arquitectura moderna

## Stack principal
- React 19 + TypeScript
- Vite
- Tailwind CSS + Shadcn/ui
- Zustand
- Dexie.js
- i18next

## Arquitectura por features
Cada módulo encapsula componentes, hooks, servicios y tipos:
- `core`
- `projects`
- `gallery`
- `canvas`
- `classification`
- `timeseries`
- `import`
- `export`
- `inference` (iterativo)
- `training` (iterativo)

## Capas transversales
- `src/lib`: db, i18n, utilidades
- `src/components/ui`: componentes base Shadcn
- `public/locales`: traducciones

## Ventajas
- Escalabilidad funcional.
- Menor acoplamiento entre áreas.
- Mejor testabilidad y mantenimiento.

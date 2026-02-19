# 02 · Instalación y setup

## Requisitos
- Node.js >= 18
- npm >= 9
- Navegador moderno

## Instalación
```bash
git clone <repo-url>
cd Annotix
npm install
npm run dev
```

## Desarrollo
```bash
npm run dev
npm run build
npm run preview
```

## URL local
- `http://localhost:3000` (configurado en Vite)

## Notas
- La app usa IndexedDB (Dexie), por lo que los datos quedan en el navegador.
- Para reset local de datos, se debe limpiar almacenamiento del sitio.

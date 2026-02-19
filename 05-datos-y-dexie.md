# 05 · Datos y Dexie

## Persistencia
La app persiste datos en IndexedDB usando Dexie.

## Tablas principales
- `projects`
- `images`
- `inferenceCache`
- `trainingJobs`
- `timeseries`

## Modelo de anotaciones
Las anotaciones se guardan con tipado discriminado según tipo:
- bbox
- mask
- polygon
- keypoints
- landmarks
- obb
- classification

## Compatibilidad
Se aplica normalización para importar/exportar datos con estructuras legacy y modernas.

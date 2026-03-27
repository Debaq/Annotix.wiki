# 10 · Roadmap y fases

Esta página resume el avance del proyecto Annotix por fases, alineado con el documento técnico principal (`CLAUDE.md`).

---

## Estado general

- ✅ Fase 1: Completada
- ✅ Fase 2: Completada
- ✅ Fase 3: Completada
- 🔄 Fase 4: Iterativa / en progreso
- 🔄 Fase 5: Iterativa / en progreso

---

## Fase 1 · Core + BBox/Mask + YOLO (MVP)

### Objetivo
Base funcional para crear proyectos, cargar imágenes y anotar.

### Entregado
- Setup React + TypeScript + Vite + Tailwind + Shadcn
- Dexie con tablas base
- Gestión de proyectos/clases
- Galería de imágenes
- Canvas con BBox y Mask
- Exportación YOLO
- Atajos principales

### Resultado
MVP funcional y estable para anotación de imágenes.

---

## Fase 2 · Herramientas avanzadas + nuevos exportadores

### Objetivo
Expandir tipos de anotación y formatos de salida.

### Entregado
- Tools: Polygon, Keypoints, Landmarks, OBB
- Renderers específicos por tipo
- Exportadores: COCO, Pascal VOC, CSV, U-Net, Folders by class
- Utilidades de conversión (ej. mask → polygon)

### Resultado
Cobertura avanzada para workflows CV reales.

---

## Fase 3 · Classification + Time Series

### Objetivo
Soportar clasificación y anotación de series temporales.

### Entregado
- Clasificación single-label y multi-label
- Esquema Dexie para series temporales
- Importación CSV robusta
- Canvas/chart interactivo para TS
- Herramientas TS (point/range/event/anomaly/select)

### Resultado
Soporte integral para datasets no solo de imagen.

---

## Fase 4 · ONNX Inference

### Objetivo
Auto-anotación y asistencia por modelos ONNX en navegador.

### Alcance
- Carga de modelos ONNX
- Pipeline de pre/post procesamiento
- Predicción y conversión a anotaciones
- Caché de inferencia por imagen/modelo

### Estado
Implementación iterativa, sujeta a ajustes por tipo de modelo y performance.

---

## Fase 5 · Conector de entrenamiento

### Objetivo
Entrenamiento local con seguimiento de progreso.

### Alcance
- Backend con FastAPI (opcional por despliegue)
- Jobs de entrenamiento y métricas
- Progreso en tiempo real (WebSocket)
- Generación de código de entrenamiento

### Estado
Implementación iterativa y modular.

---

## Dependencias entre fases

- Fase 4 depende de estabilidad de anotaciones y formatos (Fase 1–3)
- Fase 5 depende de exportación y tipado de datos confiable

---

## Criterios de avance recomendados

Antes de cerrar una fase:
- Build TypeScript sin errores
- Validación manual del flujo end-to-end
- Compatibilidad import/export verificada
- Documentación (README/Wiki/CLAUDE) sincronizada

---

## Referencia principal

Para detalle técnico exhaustivo (archivos, decisiones, changelog):
- `CLAUDE.md`

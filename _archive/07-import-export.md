# 07 · Import / Export

## Importadores soportados
- TIX
- COCO
- CSV
- U-Net masks
- Otros formatos configurados por mapping

## Exportadores soportados
- YOLO
- COCO
- Pascal VOC
- CSV
- U-Net
- Folders by class

## Normalización
La app normaliza anotaciones para reducir incompatibilidades entre esquemas:
- aliases de tipos
- class/classId
- variantes de keypoints/landmarks/obb
- máscaras legacy

## Recomendación
Mantener validadores y normalizadores centralizados para evitar regresiones por formato.

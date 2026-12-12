# Dataset de automóviles rojos

Dataset de detección derivado de la copia local de Cars’ Color Detection v1. La clase `0`, `automovil_rojo`, incluye sedanes, hatchbacks y familiares rojos. Se revisaron los recuadros `Red-Car` por grupo de imagen original y se descartaron los casos ambiguos. Los automóviles de otros colores y los vehículos fuera de la clase seleccionados tienen archivos de etiqueta vacíos.

| Partición | Imágenes | Positivas | Negativas |
| --- | ---: | ---: | ---: |
| Entrenamiento | 231 | 87 | 144 |
| Validación | 72 | 8 | 64 |
| Prueba | 55 | 11 | 44 |

Para ampliar la prueba, se reservaron nueve grupos positivos del entrenamiento original de Roboflow. Se tomó una variante por grupo para la prueba y se excluyeron sus otras variantes. `fuentes.json` registra la imagen de origen, el grupo, la partición y el tipo de cada ejemplo.

Test publicó Cars’ Color Detection v1 en Roboflow con licencia CC BY 4.0. [Dataset original](https://universe.roboflow.com/test-0dyma/cars-color-detection/dataset/1)

# Detección de automóviles rojos con YOLO y cámara

El detector YOLO11n localiza sedanes, hatchbacks y familiares rojos en el video de una cámara. OpenCV muestra cada detección con su recuadro, la etiqueta `automovil_rojo` y su confianza.

## Ejecutar la detección

Se requiere Python 3.14, una cámara y una sesión gráfica para abrir la ventana de OpenCV. Ejecuta estos comandos desde la carpeta que contiene este README.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python runs/detectar_camara.py
```

En Windows, activa el entorno con `.\.venv\Scripts\Activate.ps1` en PowerShell. El script abre la cámara con índice `0` y carga `runs/detect/red_cars/weights/best.pt` con un umbral de confianza de 0,70. Usa `--camara 1` para elegir otro dispositivo. La opción `--modelo ruta/al/modelo.pt` permite seleccionar otros pesos. Pulsa **Q** para cerrar la ventana y liberar la cámara.

## Datos de entrenamiento

La clase `automovil_rojo` tiene el identificador `0`. Se usaron vehículos de otros colores y vehículos fuera de la clase como ejemplos negativos para el entrenamiento. El conjunto preparado a partir de Cars’ Color Detection v1 tiene 231 imágenes de entrenamiento, 72 de validación y 55 de prueba. [Preparación y atribución del dataset](dataset_automovil_rojo/README.md)

## Evaluación

Con el umbral de confianza de 0,70, el detector identificó 9 de los 11 automóviles rojos anotados y obtuvo 0 falsos positivos en las 44 imágenes negativas del conjunto de prueba. El registro de evaluación incluye el desempeño con otros umbrales. [Evaluación](runs/detect/red_cars/evaluacion.json) · [Resultados de entrenamiento](runs/detect/red_cars/results.png)

## Documentación

[Informe técnico](docs/informe-tecnico.docx)

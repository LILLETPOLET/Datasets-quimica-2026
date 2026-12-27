# Visión artificial aplicada a espumas EVA

Material complementario del Anexo K del libro **ELASTÓMEROS 4.0: INTELIGENCIA ARTIFICIAL Y FABRICACIÓN INTELIGENTE**.

## Objetivo
Desarrollar un ejemplo docente de clasificación de imágenes sintéticas de espumas EVA mediante OpenCV, Random Forest y una red neuronal convolucional (CNN).

## Archivos
- `EVA_vision_artificial_REVISADO.ipynb`: notebook revisado con el código y los resultados.
- `requirements.txt`: bibliotecas Python necesarias.

## Cómo ejecutar el ejercicio
1. Descargar el notebook y el archivo `requirements.txt` en una misma carpeta.
2. Instalar las dependencias con `pip install -r requirements.txt` en un entorno Python compatible.
3. Abrir el notebook en Jupyter.
4. Ejecutar las celdas en orden, desde el principio. El código genera las imágenes sintéticas en `dataset_EVA_vision_limpio`.
5. Revisar la extracción de características con OpenCV y los resultados de Random Forest y CNN.

## Resultados de referencia
- Dataset sintético: 300 imágenes OK y 300 NO_OK.
- Random Forest: exactitud de prueba del 99,17 %.
- CNN: mejor exactitud de validación del 90,00 %; exactitud final del 88,33 % en la ejecución revisada.

## Limitaciones
Los datos son sintéticos y los resultados no representan una validación industrial. Las métricas pueden variar entre ejecuciones y entornos. Random Forest y CNN utilizan convenciones de etiquetas distintas, definidas en el notebook.

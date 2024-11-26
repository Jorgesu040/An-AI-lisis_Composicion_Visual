# AN-AI-LISIS DE LA COMPOSICION VISUAL

Este proyecto extrae fotogramas de un archivo de video, los analiza usando los modelos de vision y lenguaje de OpenAI y genera un informe PDF.

[Informe de ejemplo](https://github.com/Jorgesu040/An-AI-lisis_Composicion_Visual/blob/main/Ejemplo_salida.pdf)

![Informe de composición visual](docs/media/report-preview.png)

## Estructura del Proyecto

- **Archivo** [`Main.py`](Main.py): Script principal que coordina la extracción de fotogramas, análisis y generación de informes.
- **Carpeta** [`py_functions/`](py_functions/): Carpeta que contiene funciones auxiliares usadas por el script principal.

- **Carpeta** [`video_input/`](video_input/): Carpeta que contiene el archivo a analizar. El programa preguntará por el nombre del archivo en esa carpeta.

- **Carpetas** `frames/` y `analized_frames/`: Guardan, respectivamente, los fotogramas extraídos y los fotogramas con transformaciones que son enviados como 'input' al modelo para análisis.

- **Carpeta** [`fine-tunning_files`](fine-tunning_files): Contiene los archivos encargados de guiar al modelo en el análisis de la composición visual.

## Requisitos Previos

- Python 3.x
- Biblioteca `openai`
- OpenCV y fpdf2. [Módulos y dependencias](py_functions/readme.md)

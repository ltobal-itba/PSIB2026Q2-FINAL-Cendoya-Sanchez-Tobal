# Clasificación de melanoma en imágenes dermatoscópicas

**PSIB 2026Q2 – Examen final – Grupo 3**
Instituto Tecnológico de Buenos Aires

Integrantes: Lola Cendoya, Camila Sanchez y Luana Tobal

## Objetivo

Clasificar automáticamente lesiones de piel en melanoma o lesión benigna (nevus y queratosis seborreica) a partir de imágenes dermatoscópicas. El trabajo mejora el TPI del cuatrimestre ([repositorio del TPI](https://github.com/gintonic06/PSIB2026Q2-TPI-Grupo03-Cendoya-Sanchez-Tobal)): se amplía la muestra, se normaliza el color, se agregan características wavelet y se combinan las características con dos clasificadores.

## Base de datos

Se usa el dataset del desafío ISIC 2017 (https://challenge.isic-archive.com/data/#2017). No se sube al repositorio: el notebook descarga los diagnósticos, las máscaras y las imágenes en la carpeta `data/`, que está ignorada por git. Solo se usan imágenes grandes (lado mayor superior a 2000 píxeles), para que ninguna tenga que agrandarse al llevarlas a un tamaño común.

| Partición | Conjunto oficial de origen | Imágenes | Melanoma | Nevus | Queratosis seborreica |
|---|---|---|---|---|---|
| Ajuste | Validación | 148 | 30 | 76 | 42 |
| Entrenamiento | Entrenamiento | 1000 | 209 | 591 | 200 |
| Prueba | Test | 300 | 58 | 197 | 45 |

## Método

1. **Reducción del tamaño:** cada imagen se reduce a 1024 píxeles de lado mayor con interpolación por área.
2. **Segmentación automática:** umbral de Otsu sobre el canal S (HSV), quedándose con la región más cercana al centro. Se evalúa con Dice y Jaccard contra la máscara de los especialistas. La eliminación de pelos se evaluó en ajuste y se descartó.
3. **Normalización de color:** Shades of Gray con p = 6.
4. **Características**, elegidas según la regla ABCD:
   - Forma: circularidad, solidez, convexidad, relación de ejes y asimetría.
   - Color: medias y desvíos RGB, saturación, heterogeneidad en CIELAB y contraste lesión–piel.
   - Textura: GLCM y wavelet Haar de 3 niveles (energía y entropía).

   Se calculan con la máscara automática y con la de referencia.
5. **Análisis univariado:** AUC de cada característica, con intervalo de confianza del 95 % por bootstrap.
6. **Clasificación:**
   - Modelos: Random Forest y Gradient Boosting.
   - Validación cruzada estratificada de 5 pliegues.
   - Cuatro variantes acumulativas: TPI, color normalizado, + wavelets y + PCA.
   - Umbral: se elige para alcanzar una sensibilidad de al menos 0,80 en validación cruzada.
7. **Evaluación en prueba:** se aplica solo el modelo final, con el umbral elegido en entrenamiento.

## Resultados principales

- **Segmentación:** Dice medio de 0,69 en entrenamiento (mediano 0,84) y de 0,69 en prueba (mediano 0,82).
- **Modelo final:** Random Forest con color normalizado y características wavelet.
- **AUC:** 0,726 con las predicciones de validación cruzada y 0,639 (IC 95 %: 0,547 a 0,722) en las 300 imágenes de prueba.
- **Con el umbral de 0,223:**
  - Sensibilidad: 75,9 % (44 de 58 melanomas).
  - Especificidad: 36,4 % (88 de 242 lesiones benignas).

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `notebook.ipynb` | Todo el trabajo ejecutado: descarga, ajuste, entrenamiento, modelos, prueba, discusión y conclusiones |
| `requirements.txt` | Librerías necesarias |
| `resultados/muestras.csv` | Las 1448 imágenes elegidas, con su diagnóstico, conjunto oficial, tamaño y partición |
| `resultados/comparacion_interpolacion.csv` | Ajuste: error de la GLCM y tiempo de cada método de interpolación |
| `resultados/comparacion_segmentacion.csv` | Ajuste: Dice, Jaccard y tiempo de los cinco métodos de segmentación |
| `resultados/comparacion_pelos.csv` | Ajuste: segmentación con y sin eliminación de pelos |
| `resultados/segmentacion_entrenamiento.csv` | Dice, Jaccard y área de la máscara automática en entrenamiento |
| `resultados/color_piel_entrenamiento.csv` | Color de la piel antes y después de la normalización con Shades of Gray |
| `resultados/caracteristicas_entrenamiento.csv` | Características de entrenamiento con las dos máscaras |
| `resultados/auc_univariado.csv` | AUC de cada característica con su intervalo de confianza, para cada máscara |
| `resultados/resultados_validacion_cruzada.csv` | AUC de cada modelo y variante, con los mejores hiperparámetros |
| `resultados/importancia_caracteristicas.csv` | Importancia por permutación de las características del modelo final |
| `resultados/modelo_final.json` | Modelo, variante, umbral, hiperparámetros y columnas del modelo final |
| `resultados/segmentacion_prueba.csv` | Dice, Jaccard y área de la máscara automática en prueba |
| `resultados/caracteristicas_prueba.csv` | Características de prueba con las dos máscaras |
| `resultados/predicciones_prueba.csv` | Puntaje y predicción del modelo final para cada imagen de prueba |
| `resultados/falsos_negativos_contornos.png` | Contornos automático y de referencia de dos melanomas no detectados |

La carpeta `data/` no se sube. Contiene los archivos de ISIC, las imágenes originales (`imagenes/`), las imágenes reducidas con sus máscaras (`procesadas/`) y el modelo entrenado (`modelo_final.joblib`).

## Cómo ejecutarlo

1. Usar Python 3.13, la versión con la que se ejecutó el notebook.
2. Instalar las librerías con `pip install -r requirements.txt`.
3. Abrir `notebook.ipynb` y ejecutar todas las celdas en orden. Se necesita conexión a internet.

Algunas aclaraciones:

- **Tiempo:** la primera ejecución tarda bastante porque descarga y procesa 1448 imágenes. En las siguientes se reutiliza lo que ya está en `data/`.
- **Tamaño de las particiones:** la cantidad de imágenes de cada partición se define en la primera celda de código (`N_AJUSTE`, `N_ENTRENAMIENTO` y `N_PRUEBA`).
- **Error de certificados en macOS:** si aparece `CERTIFICATE_VERIFY_FAILED`, hay que ejecutar `Install Certificates.command` desde la carpeta de Python y reiniciar el kernel.
- **Reproducibilidad:** la semilla está fija en 42. Aun así, en otra computadora o con otras versiones de las librerías los valores pueden cambiar levemente. Los resultados informados son los de la ejecución guardada en el notebook.
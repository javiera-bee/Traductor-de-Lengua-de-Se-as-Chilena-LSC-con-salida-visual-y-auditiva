# Traductor de Lengua de Señas Chilena (LSC) con salida visual y auditiva

Prototipo en Python que reconoce, a través de la cámara web, las letras del abecedario manual de la Lengua de Señas Chilena (LSC), las muestra en pantalla y las pronuncia en voz alta en español.

Proyecto desarrollado para el curso **Análisis y Procesamiento de Señales** (Facultad de Ingeniería, Universidad Finis Terrae). El proyecto parte de una primera versión que solo mostraba la letra en pantalla y la amplía con síntesis de voz, para que el resultado también se pueda escuchar.

## Cómo funciona

1. **Captura:** OpenCV lee el video de la cámara y lo invierte horizontalmente, como un espejo.
2. **Detección de la mano:** MediaPipe Hands localiza una mano y entrega 21 puntos clave (muñeca, articulaciones y puntas de los dedos).
3. **Reconocimiento:** un conjunto de reglas geométricas evalúa qué dedos están extendidos o doblados y qué tan separados están entre sí. Las distancias se normalizan con el tamaño de la mano (muñeca a base del índice), por lo que el reconocimiento no depende de qué tan lejos esté la mano de la cámara.
4. **Estabilización:** una letra solo se acepta si se repite durante 5 fotogramas consecutivos, lo que evita el parpadeo entre señas.
5. **Voz:** la letra debe mantenerse 0,6 segundos antes de pronunciarse. Una letra sostenida no se repite; se vuelve a decir si cambia la seña o si la mano deja de mostrar una seña durante 1 segundo. La síntesis (pyttsx3) corre en un hilo aparte con una cola de mensajes, así que no congela el video.

## Estructura del repositorio

```
.
├── gestos/                      Imágenes de referencia de cada letra (A a Z)
├── traductor_lsc/
│   ├── main.py                  Ciclo principal: cámara, pantalla y coordinación
│   ├── detector.py              Detección de la mano y extracción de puntos (MediaPipe)
│   ├── reconocedor.py           Reglas geométricas y estabilización de la letra
│   ├── utils.py                 Funciones auxiliares (distancias, dedo extendido o doblado)
│   └── voz.py                   Síntesis de voz con confirmación y control de repeticiones
└── Proytecto_Analisis_y_procesamiento_de_señales_Pequeño.pdf   Informe del proyecto
```

## Requisitos

* Python 3.9 o superior
* Cámara web y altavoces
* Bibliotecas: `opencv-python`, `mediapipe` y `pyttsx3`

En Windows, `pyttsx3` usa las voces instaladas en el sistema. Si hay una voz en español disponible, el programa la selecciona automáticamente.

## Instalación y uso

```bash
git clone https://github.com/<tu-usuario>/<nombre-del-repositorio>.git
cd <nombre-del-repositorio>/traductor_lsc

pip install opencv-python mediapipe pyttsx3

python main.py
```

Muestra una mano a la cámara y haz la seña de una letra (puedes guiarte con las imágenes de la carpeta `gestos`). La letra aparece en la esquina superior derecha y se pronuncia tras mantenerla un instante. Presiona **ESC** para salir.

## Limitaciones

* Reconoce **letras individuales**. No interpreta palabras ni conversaciones, y no traduce la LSC completa.
* El reconocimiento se basa en reglas geométricas, por lo que puede fallar con poca luz, con orientaciones distintas de la mano o con señas muy parecidas entre sí.
* Las letras que requieren movimiento (como la Z) se aproximan con la posición inicial de la mano.
* Detecta una sola mano a la vez.
* No se midió formalmente la precisión por letra ni la latencia del audio. Esas mediciones quedan como trabajo futuro.

## Posibles mejoras

* Medir la precisión por letra y la latencia hasta la voz.
* Reemplazar o complementar las reglas con un modelo de clasificación entrenado.
* Reconocer señas con movimiento y formar palabras.
* Probar con más personas, cámaras y condiciones de iluminación.

## Tecnologías

Python, OpenCV, MediaPipe Hands, pyttsx3, `threading` y `queue`.

## Autores

Dilan Neida, Ian Ben-Hour y Javiera Coloma.

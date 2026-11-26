# Contexto y Objetivo del Proyecto
Necesito desarrollar una aplicación completa en Python para la detección e identificación automática de fauna silvestre a partir de imágenes de cámaras trampa. El objetivo principal es clasificar si el animal capturado en una nueva fotografía es una **güiña** (*Leopardus guigna*) o **otro animal** (clase negativa/fondo).

# Fuente de Datos (Google Drive)
El conjunto de datos de entrenamiento se encuentra almacenado en Google Drive, dentro de una carpeta llamada exactamente: `Base datos_Banco fotos Güiña`.
- Dentro de esta carpeta se encuentran las imágenes etiquetadas/organizadas (asume que pueden estar divididas en subcarpetas por especie/clase o requerir un script de organización inicial).

# Requerimientos Técnicos y Arquitectura del Repositorio

Por favor, genera la estructura de archivos, el código fuente completo y la documentación necesaria siguiendo estas especificaciones:

1. **Estructura del Proyecto:**
   - `src/drive_connector.py`: Módulo para autenticarse con la API de Google Drive (usando `google-api-python-client` y `google-auth` mediante credenciales de cuenta de servicio o OAuth2), buscar la carpeta `Base datos_Banco fotos Güiña` por su nombre, obtener su ID y descargar/sincronizar las imágenes localmente en una carpeta `data/raw/`.
   - `src/preprocess.py`: Pipeline de preprocesamiento de imágenes (redimensionamiento, normalización, manejo de imágenes nocturnas en escala de grises/infrarrojo típicas de cámaras trampa, y *data augmentation* para evitar sobreajuste).
   - `src/train.py`: Script de entrenamiento utilizando Transfer Learning (preferiblemente con PyTorch o TensorFlow/Keras usando una arquitectura eficiente como `ResNet50`, `EfficientNetB0` o `MobileNetV3`) adaptado a clasificación binaria (`Guina` vs `Otro_Animal`). Debe guardar los pesos del mejor modelo (`models/guina_classifier.pt` o `.h5`) y generar métricas de evaluación (matriz de confusión, precisión, recall y F1-score).
   - `src/predict.py`: Script de inferencia que reciba la ruta de una nueva imagen enviada desde una cámara trampa, ejecute el modelo entrenado y devuelva:
     - La predicción (`Güiña` o `Otro animal`).
     - El porcentaje de confianza/probabilidad.
   - `app.py`: Una API REST ligera (usando FastAPI) con un endpoint `/predict` que permita recibir una imagen vía petición HTTP POST (simulando el envío desde una cámara trampa conectada o un webhook) y retorne el resultado en formato JSON.
   - `requirements.txt`: Todas las dependencias necesarias con versiones compatibles.
   - `.gitignore`: Configurado para ignorar credenciales (`credentials.json`, `token.json`), la carpeta `data/` y entornos virtuales.
   - `README.md`: Instrucciones paso a paso sobre cómo habilitar la API de Google Drive en Google Cloud Console, dónde colocar el archivo `credentials.json`, cómo entrenar el modelo y cómo levantar la API.

# Consideraciones Especiales
- **Imágenes de cámaras trampa:** El código debe contemplar que las fotos pueden ser tanto a color (diurnas) como en blanco y negro/infrarrojo (nocturnas), asegurando que los canales de entrada del modelo (RGB de 3 canales) procesen correctamente ambos formatos sin errores.
- **Manejo de errores:** Incluye validaciones claras en caso de que no se encuentre la carpeta `Base datos_Banco fotos Güiña` en Google Drive o si una imagen recibida está corrupta.
- **Modularidad y buenas prácticas:** Escribe código limpio, tipado (type hints), comentado en español y listo para ejecutarse.
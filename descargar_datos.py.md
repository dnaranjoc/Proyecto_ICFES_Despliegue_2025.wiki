# Guía de uso: `descargar_datos.py`

## 🧩 Descripción

El archivo **`descargar_datos.py`** permite automatizar la descarga de conjuntos de datos públicos desde [datos.gov.co](https://www.datos.gov.co) mediante la API de **Socrata**.  
Su objetivo es consolidar distintos periodos o versiones de los datos en un único archivo `datos.csv`, asegurando un proceso reproducible y controlado por **DVC**.

## ⚙️ Dependencias

Antes de ejecutar el script, asegúrate de tener instalado el entorno virtual y las librerías requeridas desde el archivo `requirements.txt`:

```bash
pip install -r requirements.txt
```

## 📂 Estructura de salida

Por defecto, el script guarda los datos combinados en la carpeta data/ con el nombre datos.csv:

```kotlin 
data/ └── datos.csv 
```
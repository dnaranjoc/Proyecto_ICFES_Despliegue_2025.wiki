# 📥 Script: `descargar_datos.py`

El archivo **`descargar_datos.py`** permite automatizar la descarga de conjuntos de datos públicos desde [datos.gov.co](https://www.datos.gov.co) mediante la API de **Socrata**.  
Su objetivo es consolidar distintos periodos o versiones de los datos en un único archivo `datos.csv`, asegurando un proceso reproducible y controlado por **DVC**.

---

## ⚙️ Dependencias

El script requiere las siguientes librerías:

- `sodapy` – conexión con la API de Socrata  
- `pandas`, `numpy`

Antes de ejecutar el script, instala las dependencias usando:

```bash
pip install -r requirements.txt

## 🚀 Ejecución

Ejecuta el script desde tu entorno virtual o directamente en el servidor Ubuntu/EC2 donde tengas configurado el proyecto:


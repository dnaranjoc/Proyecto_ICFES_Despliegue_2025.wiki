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
data/ 
└── datos.csv 
```

## 🚀 Ejecución

Ejecuta el script desde la terminal indicando los códigos de los conjuntos de datos que deseas descargar.
Cada código se pasa como un argumento con el formato:

[periodo]=[codigo_dataset]

Ejemplo:

```bash
python descargar_datos.py 2020-1=a8xr-en99 2020-2=rnvb-vnyh
```

En este caso:

* `2020-1` y `2020-2` son etiquetas de periodo personalizadas (puedes usar cualquier texto).

* `a8xr-en99` y `rnvb-vnyh` son los códigos de los conjuntos de datos en datos.gov.co.

## 🧠 Lógica del script

**1. Lectura de argumentos:**
Convierte los argumentos del formato `periodo=codigo` en un diccionario.
Ejemplo:
```python
{'2020-1': 'a8xr-en99', '2020-2': 'rnvb-vnyh'}
```
**2. Descarga de datos:**
Se conecta al portal datos.gov.co mediante la librería `sodapy` y descarga los datos de cada código especificado, con un límite por defecto de **40.000 filas** por conjunto.

**3. Combinación de periodos:**
Identifica las columnas comunes entre todos los periodos y las combina en un solo DataFrame, añadiendo una columna adicional llamada periodo que indica la fuente de cada registro.

**4. Exportación:**
Crea (si no existe) una carpeta data/ y guarda el archivo datos.csv con todos los periodos unificados.

## 🧩 Ejemplo de salida
Después de ejecutar:
```bash
python descargar_datos.py 2020-1=a8xr-en99 2020-2=rnvb-vnyh
```
Verás en consola:
```bash
=== Descarga de datos desde datos.gov.co ===

Conectando a datos.gov.co ...
Descargando periodo 2020-1 (código a8xr-en99) ...
  -> 39999 registros descargados.
Descargando periodo 2020-2 (código rnvb-vnyh) ...
  -> 39876 registros descargados.
Combinando los periodos...
Columnas comunes encontradas: ['cod_municipio', 'punt_global', 'punt_ingles', ...]
DataFrame final con 79875 filas y 35 columnas.
Datos guardados en data/datos.csv

Proceso completado exitosamente ✅
```

## 🧱 Parámetros personalizables
Puedes modificar los siguientes valores dentro del script:
* `LIMIT` (Número máximo de filas descargadas por conjunto): 40000 por default.
* `OUTPUT_DIR` (Carpeta donde se guardará el archivo CSV): "data" por default.
* `OUTPUT_FILE` (Nombre del archivo de salida): "datos.csv" por default.

## ⚠️ Notas

* Si algún argumento no tiene el formato correcto (periodo=codigo), el script lo ignora y muestra una advertencia.
* Es necesario contar con una conexión activa a internet para conectarse al portal de datos.
* Los conjuntos de datos deben compartir las mismas columnas para que la unificación sea coherente.



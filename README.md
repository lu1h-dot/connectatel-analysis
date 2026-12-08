# Análisis de clientes de ConnectaTel

Análisis exploratorio del comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, con datos registrados hasta 2024.

## Objetivo

Perfilar a los clientes, detectar comportamientos atípicos y segmentarlos por nivel de uso y por edad, para orientar estrategias de retención y mejoras en los planes.

## Datos

| Archivo | Contenido |
|---|---|
| `plans.csv` | Catálogo de planes (2 registros): precio, mensajes, GB y minutos incluidos, costo por excedente |
| `users_latam.csv` | Clientes (4000 registros): edad, ciudad, fecha de registro, plan y fecha de baja |
| `usage.csv` | Eventos de uso (40000 registros): llamadas y mensajes, con fecha |

## Contenido del análisis

1. Carga y exploración de los tres datasets.
2. Revisión de calidad de datos: nulos, valores centinela y fechas fuera de rango.
3. Limpieza de datos.
4. Métricas de uso por usuario en 2024: mensajes, llamadas y minutos.
5. Distribuciones por plan y detección de valores atípicos (método IQR).
6. Segmentación por nivel de uso (bajo, medio, alto) y por edad (joven, adulto, adulto mayor).
7. Conclusiones y recomendaciones.

## Resultados principales

- El 73.5 % de los clientes tiene uso medio y solo el 7 % uso alto.
- Los planes Básico y Premium tienen un consumo casi idéntico, aunque sus condiciones comerciales son muy distintas.
- Se recomienda evaluar un plan intermedio, paquetes para alto uso, una opción económica para bajo uso y revisar la diferencia entre Básico y Premium.

## Cómo ejecutarlo

**En Google Colab**

1. Entra a [colab.research.google.com](https://colab.research.google.com), elige la pestaña GitHub y pega el link de este repositorio.
2. Abre `ConnectaTel_Analisis_Clientes.ipynb`.
3. Sube los tres CSV al panel de archivos de la izquierda.
4. Ejecuta todo desde el menú Entorno de ejecución, opción Ejecutar todo.

**En Jupyter local**

1. Descarga o clona este repositorio.
2. Instala las dependencias: `pip install -r requirements.txt`
3. Abre el notebook con `jupyter notebook` y ejecuta todas las celdas.

## Reproducción

- Los CSV deben estar en la misma carpeta que el notebook, o en una carpeta `data/`.
- Requiere Python 3.9 o superior, con pandas, numpy, seaborn y matplotlib.
- Ejecuta las celdas en orden, de arriba hacia abajo.
- Resultado final: una tabla `user_profile` de 4000 filas, con las columnas `cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`, `grupo_uso` y `grupo_edad`.

## Archivos del repositorio

```
README.md
requirements.txt
data/
    plans.csv
    users_latam.csv
    usage.csv
notebooks/
    ConnectaTel_Analisis_Clientes.ipynb
```

## Autor

lu1h-dot

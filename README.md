# sprint7-final-project

# Análisis de uso de clientes: ConnectaTel

Proyecto de análisis de datos sobre el comportamiento de uso (llamadas y mensajes) de los clientes de **ConnectaTel**, una empresa de telecomunicaciones con operaciones en México y Colombia. El uso analizado cubre del 1 de enero al 30 de junio de 2024.

## Objetivo

Identificar patrones de uso, detectar comportamientos atípicos y entender qué segmentos de clientes tienen necesidades diferenciadas, para optimizar la oferta comercial y mejorar la experiencia del usuario.

### Preguntas del negocio

1. ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
2. ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
3. ¿Cómo varía el uso según la edad y el tipo de plan contratado?
4. ¿Qué patrones pueden ayudar a diseñar mejores planes y optimizar la oferta?

## Datos

| Archivo | Contenido | Filas |
|---|---|---|
| `plans.csv` | Catálogo de planes: precio, minutos, mensajes y GB incluidos, costo por extra | 2 |
| `users_latam.csv` | Clientes: edad, ciudad, fecha de registro, plan, fecha de churn | 4,000 |
| `usage.csv` | Detalle de uso: llamadas (duración) y mensajes (longitud) | 40,000 |

**Cómo obtener los CSV.** Los tres archivos se descargan desde la lección del Proyecto 6 de TripleTen (enlaces "Descárgalo aquí") y no se incluyen en este repositorio.

**Rutas de los archivos.** El notebook lee los datos desde la ruta absoluta `/datasets/` (por ejemplo, `/datasets/plans.csv`), que existe en el entorno de Jupyter del curso. Esa ruta es distinta de la carpeta `datasets/` del repositorio, que se usa al trabajar de forma local (ver abajo).

## Herramientas

- Python 3
- pandas, numpy
- seaborn, matplotlib
- Jupyter Notebook

## Cómo reproducir el análisis

### Opción A: en el entorno del curso

1. Abre el notebook en el entorno de Jupyter de TripleTen, donde ya existe la carpeta `/datasets/`.
2. Ejecuta **Kernel → Restart & Run All**.

### Opción B: en tu computadora

```bash
# 1. Clonar el repositorio
git clone https://github.com/Cori2019/sprint7-final-project
cd sprint7-final-project

# 2. Instalar dependencias
pip install pandas numpy seaborn matplotlib jupyter

# 3. Crear la carpeta datasets/ y copiar ahí los tres CSV
mkdir datasets

# 4. Abrir Jupyter y seleccionar el archivo .ipynb de la raíz del repositorio
jupyter notebook
```

En el notebook, cambia las rutas de la celda de carga de `/datasets/...` a `datasets/...`:

```python
plans = pd.read_csv('datasets/plans.csv')
users = pd.read_csv('datasets/users_latam.csv')
usage = pd.read_csv('datasets/usage.csv')
```

Después ejecuta **Kernel → Restart & Run All**. Las celdas dependen del orden de ejecución: `user_profile` se construye una sola vez en la sección 3.3 y todo lo posterior usa esa misma tabla.

## Flujo del análisis

1. **Cargar y explorar:** estructura, tipos de datos y vista previa de los tres datasets.
2. **Problemas de calidad:** nulos (incluido `plans`), sentinels y fechas fuera de rango.
3. **Limpieza y construcción de `user_profile`:**
   - Reemplazo de sentinels y marcado de fechas imposibles como nulas.
   - Suma de `duration` solo en llamadas y de `length` solo en mensajes.
   - Agregación del uso por usuario y unión con `users` (4,000 filas), con 0 en las métricas de uso de quien no tiene actividad.
4. **Resumen estadístico y segmentación:** estadísticas del perfil y creación de `grupo_uso` y `grupo_edad`.
5. **Visualización y outliers:** histogramas y boxplots, con límites por método IQR.
6. **Visualización de segmentos y cruces:** `countplot` y tablas cruzadas por plan y edad.
7. **Insight ejecutivo:** conclusiones y recomendaciones.

## Problemas de calidad encontrados y tratamiento

| Columna | Problema | Cantidad | Tratamiento |
|---|---|---|---|
| `users.age` | Sentinel `-999` | 55 (1.4%) | Reemplazado por la mediana de edades válidas (48) |
| `users.city` | Nulos y sentinel `?` | 469 + 96 = 565 (~14%) | `?` convertido a nulo |
| `users.reg_date` | Fechas con año 2026 | 40 (1%) | Marcadas como nulas |
| `users.churn_date` | Nulos | 3,534 (88.35%) | Se conservan: clientes que no han cancelado |
| `usage.duration` / `usage.length` | Nulos estructurales | 55.19% / 44.74% | Se dejan como nulos (solo aplican a llamadas / mensajes) |
| `usage.duration` / `usage.length` | Valor en ambas columnas | 28 filas (16 mensajes con duración y 12 llamadas con longitud) | Se conserva solo la columna que corresponde al `type` |
| `usage.date` | Nulos | 50 (0.12%) | Impacto mínimo; se dejan como nulos |
| `plans` | Sin nulos | 0 de 2 filas | Sin acción |

## Segmentación

**Por uso** (según llamadas y mensajes acumulados en el periodo):

- `Bajo uso`: llamadas < 5 y mensajes < 5
- `Uso medio`: llamadas < 10 y mensajes < 10
- `Alto uso`: el resto

**Por edad:**

- `Joven`: menos de 30 años
- `Adulto`: de 30 a 59 años
- `Adulto Mayor`: 60 años o más

## Principales hallazgos

- **Uso bajo y sesgado a la derecha:** mediana de 4 llamadas, 5 mensajes y ~20 minutos por usuario en seis meses (en promedio, menos de 1 llamada, 1 mensaje y 4 minutos al mes).
- **Segmentos de uso:** Uso medio 73.6% (2,943 usuarios), Bajo uso 19.5% (779) y Alto uso 6.9% (278).
- **Segmentos de edad:** Adulto 50.5% (2,018), Adulto Mayor 30.6% (1,222) y Joven 19% (760). La edad es casi uniforme entre 18 y 79 años.
- **El plan no cambia el comportamiento de uso:** Basico y Premium tienen distribuciones casi idénticas (por ejemplo, 3.76 vs. 3.88 minutos al mes y 0.74 vs. 0.75 llamadas al mes) y un churn parecido (11.48% vs. 11.96%).
- **Premium aporta ~53% de los ingresos por cuota** con el 35% de los usuarios. Es una estimación a partir de plan × cuota mensual, no ingresos reales observados.
- **Outliers:** 46 usuarios en mensajes (> 11.5), 30 en llamadas (> 10.5) y 96 en minutos (> 61.32, máximo ~156). Son plausibles y se conservaron; los de 130 a 155 minutos son los más separados del resto y conviene validarlos (uso real o error de registro).

## Recomendaciones

Las acciones son hipótesis a validar con más datos, no consecuencias demostradas.

1. Revisar la propuesta de valor de Premium: cuesta más del doble que Basico, pero su uso de llamadas y mensajes es el mismo. Antes de ajustar el precio, medir si el cliente valora los datos móviles (20 GB vs. 5), que este dataset no incluye.
2. Evaluar un plan intermedio o límites más ajustados de minutos y mensajes, que sobran para el uso típico.
3. Validar si Bajo uso se asocia con mayor churn y, de ser así, diseñar campañas de retención para ese segmento.
4. Ofrecer beneficios dirigidos al segmento de Alto uso.
5. Revisar los usuarios con minutos extremos para descartar errores de registro o uso inusual.
6. Mejorar la captura de datos (ciudad, fechas y sentinels como `-999` y `?`).

## Limitaciones

- El periodo cubre seis meses (enero a junio de 2024).
- Los datos no incluyen consumo de datos móviles (GB) ni ingresos reales por usuario; la comparación de ingresos es una estimación por cuota de plan.
- Se asume que los minutos y mensajes incluidos en los planes son mensuales.
- Un promedio mensual no descarta que un cliente haya superado el límite de su plan en un mes particular; para confirmarlo habría que agregar el uso por usuario y por mes.
- Los 55 usuarios con edad imputada quedan en el grupo `Adulto`.

## Estructura del repositorio

```
.
├── README.md
├── <notebook>.ipynb      # notebook del análisis
└── datasets/             # CSV (no incluidos; ver "Datos")
    ├── plans.csv
    ├── users_latam.csv
    └── usage.csv
```

## Autora

Corinna Méndes 
Proyecto 6 del curso de análisis de datos

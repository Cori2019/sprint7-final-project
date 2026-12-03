# sprint7-final-project

# Análisis de uso de clientes: ConnectaTel

Proyecto de análisis de datos sobre el comportamiento de uso (llamadas y mensajes) de los clientes de **ConnectaTel**, una empresa de telecomunicaciones con operaciones en México y Colombia. Datos registrados hasta 2024 (uso del 1 de enero al 30 de junio de 2024).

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

> Los archivos CSV no se incluyen en este repositorio. Colócalos en la carpeta `datasets/` (o ajusta las rutas en el notebook, que usa `/datasets/plans.csv`, `/datasets/users_latam.csv` y `/datasets/usage.csv`).

## Herramientas

- Python 3
- pandas, numpy
- seaborn, matplotlib
- Jupyter Notebook

## Cómo reproducir el análisis

```bash
# 1. Clonar el repositorio
git clone <URL-DEL-REPOSITORIO>
cd <NOMBRE-DEL-REPOSITORIO>

# 2. Instalar dependencias
pip install pandas numpy seaborn matplotlib jupyter

# 3. Colocar los CSV en la carpeta datasets/ y abrir el notebook
jupyter notebook <NOMBRE-DEL-NOTEBOOK>.ipynb
```

Ejecuta el notebook **de arriba hacia abajo** (Kernel → Restart & Run All). Las celdas dependen del orden de ejecución.

## Flujo del análisis

1. **Cargar y explorar:** estructura, tipos de datos y vista previa de los tres datasets.
2. **Problemas de calidad:** nulos, sentinels y fechas fuera de rango.
3. **Limpieza básica:** reemplazo de sentinels y marcado de fechas imposibles como nulas.
4. **Integración y estadísticas:** agregación del uso por usuario y unión con `users` (`user_profile`); resumen estadístico.
5. **Visualización y outliers:** histogramas y boxplots, con método IQR.
6. **Segmentación:** grupos por nivel de uso (`grupo_uso`) y por edad (`grupo_edad`).
7. **Insight ejecutivo:** conclusiones y recomendaciones.

## Problemas de calidad encontrados y tratamiento

| Columna | Problema | Cantidad | Tratamiento |
|---|---|---|---|
| `users.age` | Sentinel `-999` | 55 (1.4%) | Reemplazado por la mediana de edades válidas |
| `users.city` | Nulos y sentinel `?` | 469 + 96 = 565 (~14%) | `?` convertido a nulo |
| `users.reg_date` | Fechas con año 2026 | 40 (1%) | Marcadas como nulas |
| `users.churn_date` | Nulos | 3,534 (88.35%) | Se conservan: clientes que no han cancelado |
| `usage.duration` / `usage.length` | Nulos estructurales | 55.19% / 44.74% | Se dejan como nulos (solo aplican a llamadas / mensajes) |
| `usage.date` | Nulos | 50 (0.12%) | Impacto mínimo |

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

- **Uso bajo y sesgado a la derecha:** mediana de 4 llamadas, 5 mensajes y ~20 minutos por usuario en seis meses (~4 minutos y ~1 mensaje al mes).
- **Distribución de segmentos de uso:** Uso medio 73.6%, Bajo uso 19.5%, Alto uso 6.9%.
- **Distribución por edad:** Adulto 50.5%, Adulto Mayor 30.6%, Joven 19%. La edad es casi uniforme entre 18 y 79 años.
- **El plan no cambia el comportamiento:** Basico y Premium tienen distribuciones de uso casi idénticas (por ejemplo, ~3.8 vs. ~4.0 minutos al mes) y churn parecido (11.48% vs. 11.96%).
- **Premium aporta ~53% de los ingresos por cuota** con el 35% de los usuarios (estimación a partir de plan × cuota mensual).
- **Outliers:** 46 usuarios en mensajes, 30 en llamadas y 109 en minutos (máximo ~156). Son plausibles y se conservaron; los de 130 a 155 minutos conviene revisarlos por posible fraude o error de registro.

## Recomendaciones

1. Revisar la propuesta de valor de Premium: cuesta más del doble que Basico pero su uso de llamadas y mensajes es el mismo.
2. Crear un plan intermedio o ajustar los límites de minutos y mensajes, que sobran incluso para el usuario más activo.
3. Diseñar campañas de retención por segmento, empezando por Bajo uso.
4. Ofrecer beneficios dirigidos al segmento de Alto uso.
5. Monitorear los outliers de minutos.
6. Mejorar la captura de datos (ciudad, fechas y sentinels como `-999` y `?`).

## Limitaciones

- El periodo cubre seis meses (enero a junio de 2024).
- Los datos no incluyen consumo de datos móviles (GB) ni ingresos reales por usuario; la comparación de ingresos es una estimación por cuota de plan.
- Se asume que los minutos y mensajes incluidos en los planes son mensuales.
- Los 55 usuarios con edad imputada quedan en el grupo `Adulto`.

## Estructura del repositorio

```
.
├── README.md
├── <NOMBRE-DEL-NOTEBOOK>.ipynb
└── datasets/            # CSV (no incluidos)
    ├── plans.csv
    ├── users_latam.csv
    └── usage.csv
```

## Autor

Corinna Méndez

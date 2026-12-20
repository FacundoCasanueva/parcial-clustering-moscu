# Segmentación del mercado inmobiliario de Moscú (clustering)

Tercer parcial de Análisis de Datos. Se agrupan los 129 distritos de Moscú en segmentos de inversión para responder la pregunta de un inversor: **¿en qué zona me conviene comprar, si busco valor patrimonial o renta mensual?** Todo el proceso está registrado en MLflow.

## Resultado

**Modelo elegido: K-Means con K = 5** sobre tres variables por distrito: precio por m² (en logaritmo), rentabilidad bruta del alquiler y porcentaje de avisos con el metro a pie.

| Segmento | Distritos | Precio (₽/m²) | Rentabilidad | Metro a pie |
| --- | --- | --- | --- | --- |
| Premium, centro | 20 | 386 mil | 5,2 % | 40 % |
| Medio-alto, anillo interior (metro a pie) | 16 | 250 mil | 5,8 % | 62 % |
| Medio, anillo interior | 37 | 222 mil | 5,5 % | 16 % |
| Medio-bajo, periferia | 34 | 160 mil | 6,0 % | 0 % |
| Muy económico, afueras y Nueva Moscú | 22 | 91 mil | 6,5 % | 0 % |

Valores: medianas de los distritos de cada segmento.

Se eligió entre tres modelos contendientes con una regla explícita: estabilidad ante el ruido real de los avisos (bootstrap, ARI ≥ 0,70), segmentos que se diferencien en rentabilidad y, después, el orden de métricas de la teoría (codo, estabilidad, silueta). El detalle está en las secciones 7 a 9 del notebook.

## Contenido del repositorio

```
.
├── clustering_moscu.ipynb   # Notebook completo, ya ejecutado (se puede leer sin correrlo)
├── data/                    # Datos de entrada
│   ├── secondary_market.csv        # 50.000 avisos de venta
│   ├── rentals.csv                 # 20.000 avisos de alquiler
│   ├── new_builds.csv              # 8.000 avisos de obra nueva
│   ├── district_prices_monthly.csv # Panel mensual por distrito (2020–2026)
│   ├── metro_stations.csv          # 104 estaciones de metro
│   ├── limites_moscu_osm.geojson   # Límites de distritos y okrugs (OpenStreetMap)
│   └── rio_moskva_osm.geojson      # Traza del río Moscova (OpenStreetMap)
├── mlflow.db                # Base de MLflow (metadatos de las corridas)
├── mlruns/                  # Artefactos de MLflow (gráficos, tablas, mapas)
├── requirements.txt
└── README.md
```

El notebook está organizado en: 1) objetivo y configuración, 2) calidad de datos, 3) EDA y mapa, 4) preparación de variables, 5) prueba del río Moscova, 6) comparación de algoritmos y métricas, 7) modelos contendientes, 8) elección y caracterización del modelo, 9) conclusiones.

## Cómo ejecutarlo

Requisitos: **Python 3.12 o posterior** (se ejecutó con Python 3.14) y Git. No hace falta conexión a internet para correr el notebook: los límites de OpenStreetMap ya están en `data/`.

### 1. Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd <nombre-del-repositorio>
```

### 2. Crear el entorno e instalar las dependencias

Linux o macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 3. Abrir y ejecutar el notebook

```bash
jupyter lab clustering_moscu.ipynb
```

Elegir el kernel del entorno creado y ejecutar todo (**Run → Run All Cells**). Tarda unos minutos; la sección 6 es la más larga, porque compara 5 algoritmos × 4 conjuntos de variables × 8 valores de K, con réplicas de estabilidad y el estadístico gap.

Todo el notebook usa una semilla fija (42), así que los resultados son los mismos en cada ejecución.

**Importante:** el notebook se ejecuta desde la carpeta del repositorio (ahí busca `data/`, `mlflow.db` y `mlruns/`).

### 4. Ver los resultados en MLflow

Desde la carpeta del repositorio, con el entorno activado:

```bash
mlflow ui --backend-store-uri sqlite:///mlflow.db
```

Abrir <http://127.0.0.1:5000> y entrar al experimento **"3er Parcial Clustering - Contendientes"**. La base ya trae todas las corridas de la última ejecución, así que se pueden ver sin correr el notebook.

| Corrida | Qué registra |
| --- | --- |
| `01_calidad_datos` | Filas, nulos y duplicados de cada archivo |
| `02_eda` | Gráficos del análisis exploratorio y perfil de los distritos |
| `03_mapa_distritos` | Mapa interactivo de distritos |
| `04_variables`, `04b_comparacion_escaladores` | Variables por distrito y comparación StandardScaler / RobustScaler |
| `05_rio` | Prueba de si el río Moscova separa estilos de vida |
| `06_{algoritmo}_{variables}` | Métricas de cada algoritmo y conjunto de variables, por K (cada métrica como curva) |
| `06_resumen_modelos`, `06_k_por_criterio`, `06b_metodos_no_esfericos` | Comparación de algoritmos; DBSCAN, HDBSCAN y mezclas gaussianas |
| `07_contendiente_A/B/C`, `07_comparacion_contendientes` | Métricas, bootstrap, validación temporal y perfil de los tres contendientes |
| `08_modelo_final` | Tabla de decisión, perfil y centroides de los clusters, asignación de cada distrito, distritos recomendados, mapas (incluido el 3D interactivo) |

Volver a ejecutar el notebook reemplaza cada corrida por su versión nueva (no deja duplicados).

## Problemas frecuentes

- **`mlflow ui` no muestra las imágenes:** hay que lanzarlo desde la carpeta del repositorio, porque las rutas de los artefactos son relativas (`mlruns/...`).
- **Error de versión de la base de MLflow** (por ejemplo, *out-of-date database schema*): instalar la versión de `requirements.txt` (`mlflow==3.18.0`). Con una versión más nueva, actualizar la base con `mlflow db upgrade sqlite:///mlflow.db`.
- **Falla la instalación de `geopandas` o `pyproj` en Windows:** actualizar `pip` (`python -m pip install --upgrade pip`) y volver a instalar; si persiste, instalar esas dependencias con `conda install -c conda-forge geopandas osmnx`.
- **No se genera el gráfico 3D:** requiere `plotly` (incluido en `requirements.txt`). Sin plotly, el notebook saltea ese gráfico con un aviso y el resto funciona igual.
- **Si se borran los archivos de `data/*.geojson`:** el notebook los vuelve a descargar de OpenStreetMap con `osmnx`, y para eso necesita internet.

## Notas sobre los datos

- La unidad de análisis es el distrito: las variables son medianas de los avisos de cada uno, ajustadas por año.
- Las coordenadas de los avisos son aproximadas (se dispersan alrededor del centro de cada distrito), así que los mapas usan límites aproximados, construidos con celdas de Voronoi desde el centro de cada distrito.
- El okrug YuVAO (sudeste) no tiene distritos en el dataset.

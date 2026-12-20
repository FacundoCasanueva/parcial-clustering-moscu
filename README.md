# Segmentación del Mercado Inmobiliario de Moscú

**Tercer Parcial – Análisis de Datos (UTN FRT)**  
**Integrantes:**
- Auchana, Matías Leonel
- Casanueva, Facundo

---

## Introducción y Objetivos

Este proyecto construye un modelo de clustering que **agrupa los 129 distritos de Moscú en segmentos de inversión**. Responde la pregunta de un inversor: **¿en qué zona me conviene comprar, si busco que el inmueble conserve valor o si busco renta mensual?**

El enfoque prioriza:
1. **Segmentos útiles para decidir:** cada segmento tiene que diferenciarse de los demás en lo que le importa al inversor, que es cuánto cuesta entrar (precio por m²) y cuánto rinde (rentabilidad del alquiler).
2. **Estabilidad real, no solo métricas internas:** el mercado es un continuo sin grupos naturales, así que una silueta alta no alcanza. Se exige que los segmentos se mantengan cuando se vuelven a sortear los avisos (bootstrap) y que se repitan en el tiempo.
3. **Decisiones justificadas con datos:** cada alternativa (respetar el río, usar coordenadas, sumar variables, cambiar el escalador) se probó antes de aceptarla o descartarla.
4. **Reproducibilidad y trazabilidad:** cada etapa, con sus parámetros, métricas, figuras, tablas y mapas, queda registrada en **MLflow**.

**Modelo final:** K-Means con K = 5 sobre tres variables por distrito: precio por m² (en logaritmo), rentabilidad bruta del alquiler y porcentaje de avisos con el metro a pie. Se mantiene estable con el ruido real de los avisos (ARI bootstrap 0,77) y 93 de los 129 distritos caen en su segmento en al menos el 90 % de las réplicas.

---

## Dataset utilizado

Dataset del mercado inmobiliario de Moscú provisto para el parcial: avisos de venta, alquiler y obra nueva entre enero de 2020 y abril de 2026, más un panel mensual por distrito y las estaciones de metro.

| Archivo | Filas | Contenido |
| :--- | :--- | :--- |
| `secondary_market.csv` | 50.000 | Avisos de venta de usados: precio, superficie, edificio, metro más cercano, distancia al centro y coordenadas |
| `rentals.csv` | 20.000 | Avisos de alquiler (desde 2021) |
| `new_builds.csv` | 8.000 | Avisos de obra nueva (en 109 de los 129 distritos) |
| `district_prices_monthly.csv` | 9.804 | Panel mensual por distrito: precios, alquiler y tasas de interés |
| `metro_stations.csv` | 104 | Estaciones de metro con coordenadas |

| Variable del modelo | Descripción |
| :--- | :--- |
| `log_precio_m2` | Logaritmo de la mediana del precio por m² de venta del distrito, ajustado por año |
| `rentabilidad` | 12 × alquiler mediano por m² / precio mediano por m² (avisos desde 2021): porcentaje del precio que se recupera por año en alquiler, antes de gastos |
| `pct_a_pie` | Proporción de avisos de venta del distrito cuyo metro más cercano se alcanza caminando |

Los límites de distritos, okrugs y el río Moscova se descargaron de **OpenStreetMap** con `osmnx` y se incluyen en `data/`.

---

## Metodología y Decisiones de Modelado

### 1. Análisis Exploratorio de Datos (EDA)
- **El precio cae del centro hacia afuera:** la distancia al centro es el gran divisor del mercado. En las afueras (Nueva Moscú), los avisos forman manchas separadas, una por distrito, con bosques y campos entre ellas.
- **Precio y rentabilidad se mueven en sentido contrario** (correlación −0,80): las zonas caras rinden menos. Esa es la decisión que enfrenta el inversor.
- **El panel mensual copia el precio en el alquiler:** el cociente venta/alquiler es 240 en todos los distritos y meses, así que la rentabilidad se calcula con los avisos y no con el panel.
- **Las coordenadas son aproximadas:** los avisos se dispersan alrededor del centro de cada distrito (la mitad a menos de 1,4 km) y no siguen los límites reales; el 23 % cae fuera de su okrug real.
- **Falta un okrug:** YuVAO (sudeste) no tiene distritos en el dataset.

### 2. Preparación de los Datos
- **Unidad de análisis: el distrito.** La pregunta es en qué zona comprar, y la mediana de cientos de avisos (entre 340 y 434 de venta por distrito) es más estable que un aviso suelto.
- **Ajuste por año:** cada aviso se lleva al nivel de precios del último año antes de calcular medianas, para que un distrito con más avisos viejos no parezca más barato.
- **Confiabilidad de las variables:** cada candidata se midió dos veces, con avisos de años pares y de años impares, para ver si ordena igual a los distritos:

| Variable | Confiabilidad | Correlación con el precio | Decisión |
| :--- | :---: | :---: | :--- |
| Precio por m² (log) | 1,00 | — | Entra |
| Rentabilidad | 0,79 | −0,80 | Entra (es la más ruidosa) |
| Metro a pie | 0,99 | 0,82 | Entra: muy confiable y separa distritos de precio parecido |
| Obra nueva | 0,92 | −0,11 | Descriptiva: empeora mucho la separación |
| Crecimiento del precio | 0,00 | −0,12 | Fuera: todos los distritos crecen ~6,5 % anual; es ruido |
| Distancia al centro | — | −0,86 | Descriptiva: casi idéntica a la rentabilidad |

- **Precio en logaritmo:** el precio va de ~60 mil a más de 500 mil ₽/m²; con logaritmo, las diferencias se miden en proporciones y los distritos caros no dominan las distancias.
- **Escalado con `StandardScaler`:** cada variable queda con la misma varianza y pesa lo mismo en la distancia. Con `RobustScaler`, el peso dependía de la forma de cada distribución (el precio llegaba a ~41 % en el conjunto de cuatro variables).

### 3. ¿El río Moscova separa estilos de vida?
El stakeholder recomendó respetar un accidente geográfico solo si separa claramente estilos de vida, así que se probó:
- Se armó un grafo de vecindad entre distritos y se marcó qué vecinos quedan en orillas opuestas.
- Con una regresión, a igual distancia al centro, la orilla suroeste tiene el m² un 10 % más caro (p = 0,01), pero explica menos del 1 % adicional del precio y nada de la rentabilidad (umbral: 5 puntos de R²).
- **Conclusión: el río no separa estilos de vida.** Forzar al modelo a respetarlo deja la silueta negativa.

### 4. Comparación de Algoritmos
Se compararon **5 algoritmos** sobre **4 conjuntos de variables** y K de 3 a 10, con todas las métricas de la teoría:

| Algoritmo | Qué hace con la geografía |
| :--- | :--- |
| K-Means | Nada: agrupa solo por las variables |
| K-Medoids | Nada; cada centro es un distrito real |
| Ward libre | Nada (jerárquico) |
| Ward por zonas | Solo une distritos vecinos |
| Ward por zonas y orillas | Solo une vecinos de la misma orilla del río |

- **Métricas:** WCSS (codo), BSS/TSS, silueta, Dunn, Davies-Bouldin, Calinski-Harabasz, estadístico gap; estabilidad por remuestreo (ARI, APN, AD, ADM, FOM); y externas contra los okrugs (Rand, ARI, Jaccard, NMI, FMI, V-measure).
- **Regla de selección en el orden de la teoría:** codo de la WCSS → estabilidad (APN, AD, ADM, FOM, con ARI ≥ 0,70) → silueta, Dunn y Davies-Bouldin como desempate.
- **K-Means gana** con y sin el metro: con el K del codo es el más estable de los que separan bien. Los Ward con restricción geográfica son estables solo porque la geografía fija los grupos, pero no separan segmentos.
- **Métodos no esféricos:** DBSCAN, HDBSCAN y mezclas gaussianas no encuentran grupos naturales (el BIC prefiere K = 1). El mercado es un **continuo**: K-Means lo divide en tramos útiles, y por eso la silueta no supera 0,45 con ningún modelo.

### 5. Modelos Contendientes y Elección
Quedaron tres modelos K-Means candidatos, comparados en cinco frentes: métricas internas, silueta en un espacio común, estabilidad con bootstrap de avisos (30 réplicas por distrito y año), validación temporal (2021–2023 contra 2024–2026) y utilidad para el inversor.

| Contendiente | Variables | K |
| :--- | :--- | :---: |
| A | Precio y rentabilidad | 4 (codo) |
| **B** | **Precio, rentabilidad y metro a pie** | **5 (codo)** |
| C | Precio, rentabilidad y metro a pie | 4 |

**Regla de elección:**
1. **Estabilidad real:** ARI con bootstrap ≥ 0,70. Un segmento que cambia con solo volver a sortear los avisos no sirve para recomendar un distrito. → **A queda afuera.**
2. **Utilidad:** todos los segmentos deben diferenciarse en rentabilidad en al menos 0,1 puntos. → **C queda afuera** (dos segmentos rinden 5,8 %).
3. **Entre los que quedan:** codo, estabilidad y silueta. → **Gana B.**

### 6. Experimentos Adicionales
| Experimento | Resultado |
| :--- | :--- |
| Respetar el río como frontera | Silueta negativa: el río no separa estilos de vida |
| Sumar obra nueva | Silueta 0,33 y BSS/TSS 0,66: es información real, pero separa mucho peor |
| Sumar latitud y longitud | Con el mismo peso, parte segmentos de igual precio en norte y sur (silueta en precio y renta 0,20) |
| Filtrar avisos que caen fuera de su okrug | Deja 4 distritos sin datos y empeora silueta y estabilidad; el precio de esos avisos es igual al resto |
| DBSCAN sobre la ubicación de los avisos | Solo recupera los distritos ya conocidos; la ciudad queda en un solo grupo |
| Precio y alquiler como variables | Las mejores métricas (silueta 0,55), pero en la práctica corta solo por precio |
| 70 % de peso al precio, sin metro | Bootstrap 0,82: muestra que la estabilidad mejora al bajarle peso a la rentabilidad ruidosa |

### 7. Análisis de Negocio
- **Los segmentos forman anillos** alrededor del centro: cuanto más lejos, más barato el m² y más alta la rentabilidad.
- **El hallazgo principal es el segmento con metro a pie:** cuesta como el anillo interior y rinde casi como la periferia, porque el metro cercano sube el alquiler más que el precio.
- **Relación con los okrugs:** asociación fuerte (V de Cramér 0,61) pero particiones distintas (ARI 0,14): los okrugs son cuñas que salen del centro y los segmentos, anillos.
- **Uso del modelo:** el inversor elige el segmento según su objetivo y, dentro de él, ordena los distritos por rentabilidad, quedándose con los de asignación firme (confianza bootstrap ≥ 90 %).

---

## Resultados Principales

| Contendiente | ARI bootstrap | Diferencia mínima de rentabilidad | Validación temporal | Silueta (precio y renta) | Distritos firmes |
| :--- | :---: | :---: | :---: | :---: | :---: |
| A: sin metro, K = 4 | 0,65 | 0,37 pts | 0,38 | 0,44 | 78 |
| **B: con metro, K = 5 (modelo final)** | **0,77** | **0,15 pts** | **0,56** | **0,32** | **93** |
| C: con metro, K = 4 | 0,78 | 0,01 pts | 0,57 | 0,26 | 95 |

**Segmentos del modelo final:**

| Segmento | Distritos | Precio (₽/m²) | Rentabilidad | Metro a pie | Para qué inversor |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Premium, centro | 20 | 386 mil | 5,2 % | 40 % | Valor patrimonial |
| Medio-alto, anillo interior (metro a pie) | 16 | 250 mil | 5,8 % | 62 % | Renta y valor |
| Medio, anillo interior | 37 | 222 mil | 5,5 % | 16 % | Equilibrio |
| Medio-bajo, periferia | 34 | 160 mil | 6,0 % | 0 % | Renta con entrada accesible |
| Muy económico, afueras y Nueva Moscú | 22 | 91 mil | 6,5 % | 0 % | Máxima renta |

Valores: medianas de los distritos de cada segmento. Métricas del modelo final: BSS/TSS 0,85; APN 0,08; silueta 0,42; Dunn 0,07; Davies-Bouldin 0,80; Calinski-Harabasz 172.

### Conclusiones Técnicas
- **El mercado es un continuo:** ningún método encuentra grupos naturales. El valor del modelo está en cortar ese continuo en tramos estables e interpretables, no en una silueta alta.
- **La rentabilidad es la variable más ruidosa** (confiabilidad 0,79): con solo precio y rentabilidad, los segmentos cambian demasiado al volver a sortear los avisos.
- **El metro a pie aporta estabilidad e información:** compensa el ruido de la rentabilidad y crea el segmento de alta accesibilidad, que rinde más que otros de su mismo precio.
- **Las mejores métricas no siempre dan el mejor modelo:** precio y alquiler maximizan la silueta y la estabilidad, pero solo cortan por precio. La elección combina estabilidad con utilidad para el inversor.
- **Lo que se resigna:** la separación medida solo en precio y renta es menor que la del modelo sin metro (0,32 contra 0,44).
- **Limitaciones:** rentabilidad bruta (sin impuestos, gastos ni vacancia), el dataset no distingue distritos por valorización (todos crecieron casi igual), coordenadas aproximadas, falta el okrug YuVAO y los datos parecen sintéticos.

---

## Estructura del Repositorio

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── clustering_moscu.ipynb     # Notebook completo y ya ejecutado: calidad, EDA, variables, río, algoritmos, contendientes, modelo final
├── mlflow.db                  # Base SQLite de MLflow con el experimento del parcial
├── mlruns/                    # Artefactos de MLflow: figuras, tablas y mapas (rutas relativas)
└── data/
    ├── secondary_market.csv
    ├── rentals.csv
    ├── new_builds.csv
    ├── district_prices_monthly.csv
    ├── metro_stations.csv
    ├── limites_moscu_osm.geojson   # Límites de distritos y okrugs (OpenStreetMap)
    └── rio_moskva_osm.geojson      # Traza del río Moscova (OpenStreetMap)
```

### Registro en MLflow
- **Experimento `3er Parcial Clustering - Contendientes`:** una corrida por etapa del notebook.

| Corrida | Qué registra |
| :--- | :--- |
| `01_calidad_datos` | Filas, nulos y duplicados de cada archivo |
| `02_eda` | Gráficos del análisis exploratorio y perfil de los distritos |
| `03_mapa_distritos` | Mapa interactivo de distritos |
| `04_variables`, `04b_comparacion_escaladores` | Variables por distrito y comparación de escaladores |
| `05_rio` | Prueba del río Moscova y grafo de vecindad |
| `06_{algoritmo}_{variables}` | Métricas de cada algoritmo y conjunto de variables, por K (cada métrica como curva) |
| `06_resumen_modelos`, `06_k_por_criterio`, `06b_metodos_no_esfericos` | Comparación de algoritmos y métodos no esféricos |
| `07_contendiente_A/B/C`, `07_comparacion_contendientes` | Métricas, bootstrap, validación temporal, perfiles, centroides y mapas de los contendientes |
| `08_modelo_final` | Tabla de decisión, perfil y centroides de los clusters (también en 3D interactivo), asignación de cada distrito, distritos recomendados, relación con los okrugs y mapas |

La asignación de cada distrito a su segmento está en la corrida `08_modelo_final`, en `final/asignacion_distritos.json`. Para leerla desde Python (ejecutando desde la carpeta raíz del repositorio):

```python
import mlflow
mlflow.set_tracking_uri("sqlite:///mlflow.db")
mlflow.set_experiment("3er Parcial Clustering - Contendientes")
run = mlflow.search_runs(filter_string="tags.mlflow.runName = '08_modelo_final'").iloc[0]
asignacion = mlflow.load_table("final/asignacion_distritos.json", run_ids=[run.run_id])
asignacion[["district", "cluster", "precio_m2", "rentabilidad", "pct_a_pie", "confianza"]]
```

---

## Guía de Instalación y Ejecución

### 1. Clonar el repositorio y preparar el entorno
Se recomienda un entorno virtual con Python 3.12 o superior (el notebook se ejecutó con Python 3.14):

```bash
git clone <url-del-repositorio>
cd <nombre-del-repositorio>
python -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
```

### 2. Instalar las dependencias
```bash
pip install -r requirements.txt
```

Si `geopandas` o `pyproj` fallan al instalarse en Windows, actualizar `pip` (`python -m pip install --upgrade pip`) y reintentar; como alternativa, instalarlos con `conda install -c conda-forge geopandas osmnx`.

### 3. Datos
No hace falta descargar nada: los CSV y los límites de OpenStreetMap ya están en `data/`. Si se borran los archivos `.geojson`, el notebook los vuelve a descargar con `osmnx` (requiere internet).

### 4. Ejecutar el notebook
Abrir Jupyter Lab o VS Code **en la carpeta raíz del repositorio** (las rutas a `data/`, `mlflow.db` y `mlruns/` son relativas) y ejecutar `clustering_moscu.ipynb` de arriba hacia abajo (**Run → Run All Cells**):

```bash
jupyter lab clustering_moscu.ipynb
```

- **Tiempo:** unos minutos. La sección 6 es la más larga (5 algoritmos × 4 conjuntos de variables × 8 valores de K, con réplicas de estabilidad y el estadístico gap).
- **Reproducibilidad:** semilla fija (42) en todo el proceso; el mismo código sobre los mismos datos da los mismos resultados.
- **Corridas sin duplicados:** al volver a ejecutar, cada corrida de MLflow se reemplaza por su versión nueva.
- **Gráfico 3D interactivo:** requiere `plotly` (incluido en `requirements.txt`); sin plotly, el notebook lo saltea con un aviso.

### 5. Explorar los experimentos en la UI de MLflow
Desde la carpeta raíz del repositorio:

```bash
mlflow ui --backend-store-uri sqlite:///mlflow.db
```

Luego, acceder desde el navegador a `http://localhost:5000` y abrir el experimento **`3er Parcial Clustering - Contendientes`**. La base ya trae todas las corridas, así que se pueden ver sin ejecutar el notebook.

- **Si no se ven las imágenes:** la UI tiene que lanzarse desde la carpeta raíz del repositorio, porque las rutas de los artefactos son relativas.
- **Si aparece un error de versión de la base** (*out-of-date database schema*): instalar `mlflow==3.18.0`, la versión de `requirements.txt`. Con una versión más nueva, actualizar la base con `mlflow db upgrade sqlite:///mlflow.db`.

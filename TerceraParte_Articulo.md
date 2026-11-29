# Tercera Parte: El Artículo y las Mejoras — Data Warehouse de Consumo de Agua (CDMX y Zona Metropolitana)

**Unidad de aprendizaje:** Bases de Datos (ISC — Plan 2020, ESCOM - IPN)  
**Repositorio (Fork):** `https://github.com/LuceroPenaPiccoloAmendola/Data_Warehouse_static`  
**Versión estática publicada (GitHub Pages):** `https://luceropenapiccoloamendola.github.io/Data_Warehouse_static/`

---

## Referencia en APA 7

Hurtado Avilés, G., Velázquez Arrieta, E. U., Pulido Morales, O. F., García López, E., Hernández Martínez, C. A., & Zagal Flores, R. E. (2026). *Territorial Information Retrieval from Heterogeneous Open Data: Extending a Water Data Warehouse from Mexico City to its Metropolitan Area* [Manuscript]. Escuela Superior de Cómputo, Instituto Politécnico Nacional. https://github.com/gabrielhuav/Data%20Warehouse%20IJCOPI/blob/main/paper/ijcopi/dw%20agua%20IJCOPI%20v3%20grafo.docx

*(Nota: El manuscrito no cuenta aún con DOI asignado en el archivo de trabajo).*

---

## 1. Resumen del Manuscrito y Avance con Respecto al Primer Parcial

### Problema
La Ciudad de México enfrenta una crisis hídrica caracterizada por la sobreexplotación de acuíferos, fugas en la red de distribución y presión demográfica. Aunque existen datos abiertos sobre consumo de agua publicados por SACMEX, estos se encuentran en formatos poco accesibles, dispersos y sin herramientas integradas de consulta territorial, lo que dificulta su aprovechamiento para el análisis y la toma de decisiones basada en evidencia.

### Datos
* **Núcleo original (CDMX):** Consolida el recurso abierto *Consumo Agua (1° Semestre 2019)* de SACMEX (71,102 registros crudos a nivel de manzana y bimestre, de los cuales 70,886 registros válidos se integran en 1,553 pares alcaldía–colonia) junto con series meteorológicas diarias de Open-Meteo (181 días correspondientes al primer semestre de 2019) y dimensiones de tiempo, ubicación e índice de desarrollo.
* **Extensión metropolitana (Zona Metropolitana del Valle de México):** Amplía la cobertura a 63 municipios (16 alcaldías de la CDMX, 45 municipios del Estado de México y 2 de Hidalgo) integrando 62 archivos verificados (97 entradas de ingesta) en un *data warehouse* de 45 tablas y aproximadamente 2.79 millones de filas (fuentes de INEGI, CONAGUA, SMN, CONAPO, SHCP, bases climáticas/geoespaciales y 555,752 reportes ciudadanos de SACMEX).

### Método
* **Almacén dimensional y ETL:** Implementa un flujo ETL reproducible en cuatro fases (extracción, validación y limpieza, carga a tablas *staging* y poblamiento de dimensiones y tablas de hechos) sobre un esquema estrella en PostgreSQL (`fact_consumo_agua`, `fact_clima`, `dim_tiempo`, `dim_ubicacion` y `dim_indice_des`).
* **Grafo de conocimiento RDF:** Proyecta declarativamente el esquema estrella hacia RDF mediante mapeos R2RML utilizando los vocabularios W3C **RDF Data Cube**, **GeoSPARQL** y **SKOS**, materializando relaciones de proximidad y adyacencia territorial.
* **Despliegue dual (dinámico y estático):** Mantiene una instancia dinámica en PostgreSQL para consultas analíticas y exporta vistas verificadas en JSON/GeoJSON y subconjuntos RDF para una interfaz web estática (Leaflet, Plotly y motor SPARQL en navegador) que opera sin servidor backend.

### Resultado Principal
1. **Diferencia entre volumen total y volumen per cápita:** Las alcaldías de Cuauhtémoc y Miguel Hidalgo encabezan el volumen total facturado en el semestre, pero al dividir el consumo doméstico facturado entre los residentes censados (Censo 2020), Benito Juárez pasa al primer lugar (126.5 L/hab/día), mientras que alcaldías periféricas como Iztapalapa (16.0 L/hab/día), Tláhuac (8.2 L/hab/día) y Milpa Alta (2.5 L/hab/día) registran cifras muy bajas. El promedio de CDMX (47.3 L/hab/día) representa cerca del 38 % de los 123 L/hab/día estimados en estudios previos con datos internos del organismo, demostrando que los datos abiertos reflejan **volumen facturado** (sujeto a medidores, promedios o cuotas fijas) y no demanda física real.
2. **Asimetría en la detección de anomalías:** El indicador de atipicidad desplegado originalmente ($A_g$) detecta 82 % de los picos sintéticos pero apenas 2 % de las caídas de consumo debido a su cota aritmética ($\mu/\sigma$), mientras que la transformación logarítmica ($\log\text{-}A_g$) y la separación en listas independientes de exceso, déficit y consumo cero permiten inspeccionar ambos comportamientos.
3. **Hallazgos metropolitanos:** De los 47 municipios fuera de la CDMX, solo 16 superan el filtro de plausibilidad (10–400 L/hab/día) con datos disponibles, y las colonias con facturación cercana a cero presentan tasas de reportes de escasez casi tan altas como el resto (4.15 frente a 4.93 reportes por cada mil habitantes).

### Avance con Respecto al Primer Parcial
Frente a la versión previa revisada en el primer parcial (correspondiente al artículo base de conferencia ICOKG 2026), esta versión extendida (`dw_agua_IJCOPI_v3_grafo`) incorpora cuatro avances sustanciales:
1. Precisa la **naturaleza fiscal/de facturación** del dato de consumo de SACMEX (distinguiendo medición directa de promedios imputados por colonia o historial).
2. Introduce el **análisis per cápita** cruzando la facturación con el Censo de Población y Vivienda 2020 y documenta el reordenamiento del ranking entre alcaldías.
3. Realiza un **análisis de sensibilidad cuantitativo** del módulo de consumo atípico ($A_g$ frente a $\log\text{-}A_g$, Isolation Forest y LOF) y separa en la interfaz los rankings reales en exceso, déficit y ceros.
4. Extiende el sistema de las 16 alcaldías de la CDMX a los **63 municipios de la Zona Metropolitana**, incorporando 15 capas cartográficas respaldadas por consultas SQL verificadas y un grafo de conocimiento metropolitano basado en polígonos oficiales.

---

## 2. Propuestas de Mejora

### Mejora 1: Trazabilidad explícita de registros sin facturación (ceros) y separación semántica en el módulo de consumo atípico

* **Limitación observada:**  
  En el manuscrito y en el sistema se demuestra que el indicador original $A_g$ es estructuralmente ciego a las caídas de consumo y que, al aplicar escala logarítmica ($\log\text{-}A_g$), las 29 colonias con volumen facturado igual a cero en el semestre quedan fuera del dominio del logaritmo (además de que un valor cero puede reflejar ausencia de medición, cuota fija o falta de cobertura en el padrón y no necesariamente un consumo nulo de agua).

* **Qué cambiaría:**  
  Consolidar en la capa de consulta y en la interfaz web (`atipicos.html`) una clasificación explícita en tres categorías independientes dentro de cada alcaldía/municipio:
  1. **Exceso de facturación** (desviación positiva mediante $\log\text{-}A_g$).
  2. **Déficit de facturación** (desviación negativa mediante $\log\text{-}A_g$ exclusivamente sobre unidades con volumen $> 0$).
  3. **Unidades sin volumen facturado (`consumo_total = 0`)**, etiquetadas como *posible brecha de cobertura o régimen de cuota fija*, acompañadas de una nota metodológica visible en la vista que aclare que el ranking mide variaciones de facturación y no detección confirmada de fugas.

* **Cómo comprobaría si la mejora funciona:**  
  1. Ejecutar el script de sensibilidad (`evaluacion-ml/sensibilidad_anomalias.py`) verificando que la detección de caídas supere el 85 % de *recall* en escenarios dominados por decrementos (10 % picos / 90 % caídas), frente al 2 % del indicador original.
  2. Ejecutar el script de ranking real (`evaluacion-ml/ranking_real.py`) y comprobar mediante consultas SQL de control que las 29 colonias con consumo cero aparezcan aisladas en su propia lista de auditoría y que ninguna se pierda por error matemático (`NaN` / `-Inf`) en el cálculo logarítmico.

---

### Mejora 2: Estandarización de metadatos de vigencia temporal y filtro automático de plausibilidad en los cruces metropolitanos

* **Limitación observada:**  
  Al extender el *data warehouse* hacia los 63 municipios de la Zona Metropolitana, se integran 62 archivos provenientes de fuentes heterogéneas con distintos años de referencia (por ejemplo, facturación del primer semestre de 2019, censo 2020, proyecciones de población de CONAPO, reportes ciudadanos sin clasificación de fugas antes de 2021 y municipios con datos faltantes o fuera del rango plausible de 10 a 400 L/hab/día). Si un usuario consulta o cruza estas capas sin conocer sus diferencias temporales y de calidad, puede extraer conclusiones causales erróneas.

* **Qué cambiaría:**  
  Agregar una tabla o vista de catálogo de metadatos de calidad (`dim_fuente_calidad`) vinculada a las consultas analíticas y capas geográficas, de modo que:
  1. Toda consulta de consumo per cápita aplique por defecto un filtro explícito de validez (`poblacion_asignada > 0` y rango plausible entre `10` y `400` L/hab/día), marcando claramente los municipios excluidos por falta de reporte o valores atípicos de captura.
  2. Cada indicador o capa desplegada en el mapa y en las tablas exportadas incluya como atributos visibles el **periodo de referencia** de cada fuente involucrada y su **bandera de calidad/cobertura**.

* **Cómo comprobaría si la mejora funciona:**  
  1. Validar mediante una batería de pruebas SQL automatizadas (siguiendo el enfoque de `verificar_mapa.py`) que las consultas metropolitanas filtren exactamente los 24 municipios sin volumen reportado y los 7 fuera de la banda de 10–400 L/hab/día, conservando los 16 municipios válidos fuera de CDMX junto con las 16 alcaldías.
  2. Verificar que todos los archivos JSON exportados para la interfaz estática incluyan los campos de periodo de referencia y estado de calidad sin alterar la integridad de los registros originales en las tablas de hechos.

---

## 3. Control de Aportaciones del Equipo *(Completar antes de subir al README)*

| Integrante | Aportaciones en el Proyecto (Segunda y Tercera Parte) |
| :--- | :--- |
| **Integrante 1 (Daniel / Lucero)** | Configuración y despliegue en GitHub Pages del fork `Data_Warehouse_static`, verificación del esquema y tablas en PostgreSQL/pgAdmin, formulación de consultas en álgebra relacional, árboles de operadores y SQL, análisis del manuscrito v3 y redacción de propuestas de mejora. |
| **Integrante 2 *(si aplica)*** | *(Indicar actividades realizadas: pruebas en RelaX, validación de resultados, elaboración de presentación y apoyo en exposición).* |
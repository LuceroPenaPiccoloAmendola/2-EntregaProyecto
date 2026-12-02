# Tercera Parte: El Artículo y las Mejoras — Data Warehouse de Consumo de Agua (CDMX y Zona Metropolitana)

* **Unidad de aprendizaje:** Bases de Datos (ISC — Plan 2020, ESCOM - IPN)
* **Repositorio (Fork):** https://github.com/LuceroPenaPiccoloAmendola/Data_Warehouse_static
* **Versión estática publicada (GitHub Pages):** https://luceropenapiccoloamendola.github.io/Data_Warehouse_static/

### Referencia en APA 7

Hurtado Avilés, G., Velázquez Arrieta, E. U., Pulido Morales, O. F., García López, E., Hernández Martínez, C. A., & Zagal Flores, R. E. (2026). *Territorial Information Retrieval from Heterogeneous Open Data: Extending a Water Data Warehouse from Mexico City to its Metropolitan Area* [Manuscript]. Escuela Superior de Cómputo, Instituto Politécnico Nacional. https://github.com/gabrielhuav/Data_Warehouse_IJCOPI/blob/main/paper/ijcopi/dw_agua_IJCOPI_v3_grafo.docx

---

## 1. Resumen del Manuscrito y Avance con Respecto al Primer Parcial

### Problema
La Ciudad de México enfrenta una crisis hídrica asociada a la sobreexplotación de acuíferos, fugas en la red de distribución y presión demográfica. Aunque existen datos abiertos de SACMEX y fuentes públicas complementarias, estos se encuentran dispersos, sin versionado ni herramientas integradas de consulta territorial, lo que limita el diagnóstico basado en evidencia y la verificación pública.

### Datos
* **Núcleo original (CDMX):** Consolida el conjunto abierto *Consumo Agua (1° Semestre 2019)* de SACMEX (71,102 registros crudos por manzana y bimestre; 70,886 filas cargadas en `fact_consumo_agua` sobre 22,858 pares de coordenadas válidas y 1,553 pares alcaldía–colonia) junto con series meteorológicas diarias de Open-Meteo (181 días del primer semestre de 2019 en `dim_tiempo` y `fact_clima`) y el índice de desarrollo (`dim_indice_des`).
* **Extensión metropolitana:** Amplía el alcance a la delimitación metropolitana de 2020 con 63 municipios (16 alcaldías de la CDMX, 45 municipios del Estado de México y 2 de Hidalgo), integrando 62 archivos verificados en el manifiesto (97 entradas de ingesta a nivel de tabla) en un almacén de 45 tablas con ~2.79 millones de filas (incluyendo fuentes de INEGI, CONAGUA, SMN, CONAPO, SHCP, bases climáticas/geoespaciales y 555,752 reportes ciudadanos de SACMEX).

### Método
* **Almacén dimensional y ETL:** Pipeline reproducible en cuatro fases (extracción, validación y limpieza, carga a tablas *staging* y poblamiento de dimensiones y tablas de hechos) sobre un esquema estrella en PostgreSQL (`fact_consumo_agua`, `fact_clima`, `dim_tiempo`, `dim_ubicacion` y `dim_indice_des`).
* **Grafo de conocimiento RDF:** Proyección declarativa mediante mapeos R2RML alineados con RDF Data Cube, GeoSPARQL 1.1 y SKOS, validada con restricciones de integridad del cubo y extendida con un segundo mapeo R2RML (91,230 triples) sobre polígonos oficiales.
* **Despliegue dual (dinámico y estático):** Instancia dinámica sobre PostgreSQL junto con exportaciones verificadas en JSON/GeoJSON y subconjuntos RDF para una interfaz web estática (Leaflet, Plotly y motor SPARQL en navegador) que opera sin servidor backend.

### Resultado Principal
1. **Volumen facturado vs. consumo per cápita:** Cuauhtémoc y Miguel Hidalgo encabezan el volumen total facturado en el semestre, pero al calcular el consumo doméstico facturado por habitante en viviendas particulares (Censo 2020, 181 días), Benito Juárez pasa al primer lugar (126.5 L/hab/día), mientras que alcaldías periféricas como Iztapalapa (16.0 L/hab/día), Tláhuac (8.2 L/hab/día) y Milpa Alta (2.5 L/hab/día) quedan muy abajo. El promedio de 47.3 L/hab/día (53.9 con uso mixto) equivale a cerca del 38 % de los 123 L/hab/día reportados en estudios previos con datos internos, demostrando que el conjunto refleja **volumen facturado** (medido, promediado por colonia/historial o sujeto a cuotas fijas) y no consumo físico medido.
2. **Comportamiento del módulo de atipicidad ($A_g$):** El indicador desplegado originalmente ($A_g$) es asimétrico y prácticamente ciego a las caídas (82 % de recall en picos frente a 2 % en caídas en el escenario publicado; en datos reales de CDMX, ninguna de las 15 colonias mostradas ni del top 3 % está por debajo de la media de su alcaldía), mientras que $\log\text{-}A_g$ mejora la detección de caídas en datos log-normales y la interfaz ya separa listas de exceso, déficit y ceros (29 colonias con facturación cero).
3. **Hallazgos metropolitanos:** De los 47 municipios fuera de la CDMX, 24 no reportan volumen y 7 quedan fuera de la banda plausible de 10–400 L/hab/día, quedando 16 municipios válidos. Asimismo, las 435 colonias con facturación menor a 10 L/hab/día registran casi la misma tasa de reportes de escasez que el resto (4.15 vs. 4.93 por cada mil habitantes), confirmando que baja facturación no equivale a baja necesidad.

### Avance con Respecto al Primer Parcial
Frente a la versión previa revisada en el primer parcial (artículo base de conferencia ICOKG 2026), la versión extendida (`dw_agua_IJCOPI_v3_grafo`) aporta cuatro avances principales:
1. Clarifica el origen fiscal/de facturación de los valores de SACMEX (medición directa, promedio de colonia con $\ge 70\%$ de micromedición o promedio de los últimos 6 bimestres) y el grano catastral de manzana frente a colonias/polígonos.
2. Incorpora el cálculo per cápita frente al Censo 2020 y evidencia el cambio de ordenamiento entre alcaldías.
3. Añade el análisis de sensibilidad del módulo de consumo atípico ($A_g$, $\log\text{-}A_g$, Isolation Forest y LOF) y la separación de rankings en exceso, déficit y ceros.
4. Extiende el almacén y el grafo a 63 municipios metropolitanos, con 15 capas cartográficas verificadas mediante SQL y un grafo de conocimiento sobre polígonos oficiales.

---

## 2. Propuestas de Mejora

### Mejora 1: Validación con incidentes etiquetados y distinción explícita de ceros estructurales/de cobertura
* **Limitación observada:**
  Aunque el manuscrito ya separa las listas de exceso, déficit y ceros en `atipicos.html` y analiza la sensibilidad de $A_g$ y $\log\text{-}A_g$, la evaluación de anomalías sigue descansando en perturbaciones sintéticas de una sola familia (sin datos etiquetados de fugas reales), y los ceros o valores bajos de facturación pueden responder a falta de cobertura, promedios o cuotas fijas más que a caídas anómalas de consumo.
* **Qué cambiaría:**
  Enriquecer la vista exploratoria (`atipicos.html`) y el flujo analítico para que, junto con las listas de exceso, déficit y ceros, se muestre de forma explícita la cobertura/reportes asociados (cuando existan) y se incorpore un esquema de evaluación que compare métodos sobre curvas de precisión-recuerdo (PR) completas y casos de prueba con distintos perfiles de perturbación o reportes de escasez/incidencia, aclarando en la interfaz que los valores atípicos de facturación no equivalen por sí solos a fugas confirmadas.
* **Cómo comprobaría si la mejora funciona:**
  Ejecutar los scripts de evaluación (`evaluacion-ml/sensibilidad_anomalias.py` y `evaluacion-ml/ranking_real.py`) y pruebas de control verificando que las unidades con consumo cero no provoquen errores en el cálculo logarítmico, queden aisladas con su etiqueta de cobertura y que las métricas/curvas PR queden registradas de forma reproducible entre corridas.

### Mejora 2: Visibilidad de vigencia temporal y metadatos de calidad por capa en la interfaz metropolitana
* **Limitación observada:**
  La extensión metropolitana integra 62 fuentes con distintos años y periodos de referencia (facturación del primer semestre de 2019, Censo 2020, proyecciones de población, reportes ciudadanos sin fugas antes de 2021 y municipios filtrados por plausibilidad de 10–400 L/hab/día), además de usar polígonos de CONAPO en lugar de polígonos de la utilidad para colonias. Si la interfaz no expone claramente el periodo de referencia y las reglas de exclusión de cada capa al consultar, un usuario puede mezclar periodos o interpretar ausencias de datos como valores nulos reales.
* **Qué cambiaría:**
  Incorporar en las consultas/exportaciones y en los paneles del mapa y tablas una ficha de metadatos por capa o indicador que muestre explícitamente:
  1. El periodo de referencia de cada fuente involucrada.
  2. El criterio de filtraje aplicado (por ejemplo, banda de 10–400 L/hab/día y población asignada $> 0$).
  3. El conteo o marca de unidades excluidas o sin dato, sentando base para contrastar polígonos de la utilidad frente a los de CONAPO.
* **Cómo comprobaría si la mejora funciona:**
  Correr las verificaciones SQL/JSON de consistencia (al estilo de `verificar_mapa.py`) comprobando que las 15 capas mantienen sus totales exactos frente a PostgreSQL y que cada exportación/vista expone los campos de periodo de referencia y estado de validez sin alterar las tablas de hechos.
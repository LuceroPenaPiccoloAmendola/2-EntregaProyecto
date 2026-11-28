# Segunda Parte: Proyecto Asignado — Data Warehouse de Consumo de Agua (CDMX)

**Unidad de aprendizaje:** Bases de Datos (ISC — Plan 2020, ESCOM - IPN)  
**Repositorio (Fork):** `https://github.com/LuceroPenaPiccoloAmendola/Data_Warehouse_static`  
**Versión estática publicada (GitHub Pages):** `https://luceropenapiccoloamendola.github.io/Data_Warehouse_static/`

---

## 1. Sistema en Funcionamiento, Base de Datos y Datos Cargados

### Entorno y despliegue
* **Versión estática publicada:** Configurada y desplegada desde la rama `main` (carpeta `/ (root)`) mediante **GitHub Pages**, accesible desde el navegador para consultar la visualización estática del proyecto.
* **Entorno local:** Repositorio clonado y actualizado localmente en `Data_Warehouse_static`, conectado a una instancia local de **PostgreSQL** administrada desde **pgAdmin 4** (`data_warehouse`).

### Identificación de la base de datos y datos cargados
El esquema relacional/dimensional definido en `warehouse/ddl/0_schema.sql` y cargado en PostgreSQL consta de **7 tablas base** y **1 vista**:

* **Tablas de Dimensiones:**
  * `dim_tiempo` (`id_tiempo`, `fecha`, `anio`, `mes`, `dia`, `bimestre`): catálogo temporal para granularidad diaria y bimestral.
  * `dim_ubicacion` (`id_ubicacion`, `alcaldia`, `colonia`): catálogo geográfico de alcaldías y colonias de la Ciudad de México.
  * `dim_indice_des` (`id_indice_des`, `indice_des`): catálogo del índice de desarrollo socioeconómico.
  * `dim_tarifa_agua` y `dim_ubicacion_adyacencia`: dimensiones complementarias para tarifas y relaciones de adyacencia espacial.
* **Tablas de Hechos:**
  * `fact_consumo_agua` (`id_fact`, `id_tiempo`, `id_ubicacion`, `id_indice_des`, `consumo_total_mixto`, `consumo_prom_dom`, `consumo_total_dom`, `consumo_prom_mixto`, `consumo_total`, `consumo_prom`, `consumo_prom_no_dom`, `consumo_total_no_dom`): métricas de consumo hídrico por tipo de uso (doméstico, no doméstico, mixto y total).
  * `fact_clima` (`id_fact_clima`, `id_tiempo`, `temp_maxima`, `temp_minima`, `temp_promedio`, `humedad_promedio`, `lluvia_total`): registros meteorológicos diarios de la CDMX.
* **Vistas:**
  * `v_ubicacion_geom`: vista espacial asociada a las ubicaciones.
* **Origen de los datos cargados:** Datos abiertos históricos de consumo de agua de la CDMX (`consumo_agua_historico_2019.csv`), datos censales por alcaldía (`iter_09_cpv2020_alcaldias.csv`) y registros meteorológicos (`open-meteo-19.44N99.11W2233m.csv`), además de los conjuntos añadidos en la actualización bajo `warehouse_ampliado/` (presas y vulnerabilidad municipal).

---

## 2. Qué Hace el Sistema e Incidencias del Montaje

### Propósito y funcionamiento del sistema
El sistema implementa un **Data Warehouse** orientado al análisis multidimensional del consumo de agua potable en la Ciudad de México y su relación con factores socioeconómicos, territoriales y climáticos. Mediante un esquema estrella/copo de nieve, permite cruzar los volúmenes de consumo hídrico por alcaldía, colonia, bimestre e índice de desarrollo con variables meteorológicas (temperatura máxima, mínima, promedio y precipitación), facilitando consultas analíticas (como la correlación bimestral entre temperatura/olas de calor y consumo de agua) y su visualización estática en la web.

### Incidencias durante la actualización y el montaje
1. **Incompatibilidad de comandos de terminal entre PowerShell y Git Bash (`MINGW64`):**
   * *Problema:* Al inspeccionar los archivos descargados de la actualización en Git Bash se ejecutó `Get-ChildItem`, obteniendo el error `bash: Get-ChildItem: command not found`.
   * *Solución:* Se sustituyó por el comando nativo de Bash `find . -maxdepth 4 -not -path '*/.git/*' -type f \( -name "*.sql" -o -name "*.csv" -o -name "*.json" -o -name "*.md" \)` para auditar los scripts DDL, ETL y datos.
2. **Activación de GitHub Pages en el fork:**
   * *Problema:* Al ingresar a `Settings -> Pages`, el sitio aparecía deshabilitado (`Branch: None`).
   * *Solución:* Se seleccionó la rama `main` con carpeta `/ (root)`, se guardó la configuración y se verificó la compilación en la pestaña `Actions` hasta obtener la URL activa.
3. **Verificación de objetos en PostgreSQL / pgAdmin tras actualizar el repositorio:**
   * *Problema / Hallazgo:* La actualización incorporó la carpeta `warehouse_ampliado/` junto al esquema original `warehouse/`, y al consultar `information_schema.tables` se listaron 8 objetos frente a las 7 tablas visibles en el nodo *Tables* de pgAdmin.
   * *Solución:* Se comprobó que el octavo elemento corresponde a la vista `v_ubicacion_geom` (`table_type = 'VIEW'`) y que las 7 tablas base del esquema `warehouse/` (`dim_tiempo`, `dim_ubicacion`, `dim_indice_des`, `dim_tarifa_agua`, `dim_ubicacion_adyacencia`, `fact_consumo_agua`, `fact_clima`) estaban íntegras y listas para consulta.

---

## 3. Consultas en Álgebra Relacional, Árboles de Operadores y Operador Principal

### Consulta 1: Ubicaciones registradas en una alcaldía específica (Selección y Proyección)
* **Pregunta:** ¿Cuáles son la alcaldía y la colonia de las ubicaciones registradas dentro de la alcaldía `Iztapalapa`?
* **Expresión en Álgebra Relacional:**
  $$\pi_{\text{alcaldia, colonia}}\Big(\sigma_{\text{alcaldia} = \text{'Iztapalapa'}}(\text{dim\_ubicacion})\Big)$$
* **Árbol de Operadores:**
  ```text
         π (alcaldia, colonia)
                   │
       σ (alcaldia = 'Iztapalapa')
                   │
            dim_ubicacion
  ```
* **Operador Principal:** **Proyección ($\pi$)**, ya que es el operador raíz más externo que define los atributos resultantes tras aplicar la selección ($\sigma$).

---

### Consulta 2: Consumo total de agua por año y bimestre (Reunión, Selección y Proyección)
* **Pregunta:** ¿Cuál es el año, el bimestre y el consumo total de agua (`consumo_total`) para los registros correspondientes al año `2019`?
* **Expresión en Álgebra Relacional:**
  $$\pi_{\text{anio, bimestre, consumo\_total}}\Big(\sigma_{\text{anio} = 2019}\big(\text{fact\_consumo\_agua} \bowtie_{\text{fact\_consumo\_agua.id\_tiempo} = \text{dim\_tiempo.id\_tiempo}} \text{dim\_tiempo}\big)\Big)$$
* **Árbol de Operadores:**
  ```text
      π (anio, bimestre, consumo_total)
                      │
              σ (anio = 2019)
                      │
      ⋈ (id_tiempo = dim_tiempo.id_tiempo)
          /                         \
  fact_consumo_agua             dim_tiempo
  ```
* **Operador Principal:** **Proyección ($\pi$)**, aplicada sobre el filtrado ($\sigma$) de la reunión natural/equijoin ($\bowtie$) entre la tabla de hechos `fact_consumo_agua` y la dimensión `dim_tiempo`.

---

### Consulta 3: Correlación bimestral entre consumo de agua y clima en la CDMX (`warehouse/scripts/consulta.sql`)
* **Pregunta:** Para cada año y bimestre registrados, ¿cuál es el consumo total de agua (`total_agua`), la temperatura promedio (`temp_promedio`), los días de ola de calor (`temp_maxima >= 28`), los días de frío (`temp_minima <= 10`) y la lluvia total (`total_lluvia`)?
* **Expresión en Álgebra Relacional (núcleo relacional previo al agrupamiento):**
  $$\pi_{\text{anio, bimestre, consumo\_total, temp\_promedio, temp\_maxima, temp\_minima, lluvia\_total}}\Big(\big(\text{fact\_consumo\_agua} \bowtie_{\text{id\_tiempo}} \text{dim\_tiempo}\big) \bowtie_{\text{anio, bimestre}} \big(\text{fact\_clima} \bowtie_{\text{id\_tiempo}} \text{dim\_tiempo}\big)\Big)$$
* **Árbol de Operadores:**
  ```text
              π (atributos de consumo y clima por año/bimestre)
                                  │
                     ⋈ (correlación por anio, bimestre)
                      /                               \
        ⋈ (id_tiempo)                               ⋈ (id_tiempo)
       /             \                             /             \
  fact_consumo_agua  dim_tiempo               fact_clima      dim_tiempo
  ```
* **Operador Principal:** **Proyección ($\pi$)** (y en la implementación SQL completa, la reunión/correlación bimestral entre los resúmenes agregados de agua y clima).

---

## 4. Ejecución en SQL, Correspondencia Algebraica y Prueba en RelaX

### Sentencias SQL ejecutadas en PostgreSQL (`pgAdmin 4`)

```sql
-- ============================================================================
-- CONSULTA 1: Selección y proyección sobre dim_ubicacion
-- ============================================================================
SELECT alcaldia, colonia
FROM dim_ubicacion
WHERE alcaldia = 'Iztapalapa';

-- ============================================================================
-- CONSULTA 2: Reunión, selección y proyección entre fact_consumo_agua y dim_tiempo
-- ============================================================================
SELECT t.anio, t.bimestre, fca.consumo_total
FROM fact_consumo_agua fca
JOIN dim_tiempo t ON fca.id_tiempo = t.id_tiempo
WHERE t.anio = 2019;

-- ============================================================================
-- CONSULTA 3: Consulta analítica oficial (warehouse/scripts/consulta.sql)
-- ============================================================================
WITH ClimaBimestral AS (
    SELECT
        t.anio,
        t.bimestre,
        ROUND(AVG(fc.temp_promedio), 2) AS temp_promedio,
        COUNT(CASE WHEN fc.temp_maxima >= 28 THEN 1 END) AS dias_ola_calor,
        COUNT(CASE WHEN fc.temp_minima <= 10 THEN 1 END) AS dias_frio,
        SUM(fc.lluvia_total) AS total_lluvia
    FROM fact_clima fc
    JOIN dim_tiempo t ON fc.id_tiempo = t.id_tiempo
    GROUP BY t.anio, t.bimestre
),
AguaBimestral AS (
    SELECT
        t.anio,
        t.bimestre,
        SUM(fca.consumo_total) AS total_agua
    FROM fact_consumo_agua fca
    JOIN dim_tiempo t ON fca.id_tiempo = t.id_tiempo
    GROUP BY t.anio, t.bimestre
)
SELECT
    a.anio,
    a.bimestre,
    a.total_agua,
    c.temp_promedio,
    c.dias_ola_calor,
    c.dias_frio,
    c.total_lluvia
FROM AguaBimestral a
JOIN ClimaBimestral c ON a.anio = c.anio AND a.bimestre = c.bimestre
ORDER BY a.anio, a.bimestre;
```

![Resultado de la Consulta 1 en pgAdmin](img/Consulta1.jpeg)
![Resultado de la Consulta 2 en pgAdmin](img/Consulta2.jpeg)
![Resultado de la Consulta 3 en pgAdmin](img/Consulta3.jpeg)

### Correspondencia entre el Álgebra Relacional y SQL
* **Selección ($\sigma$) $\leftrightarrow$ `WHERE`:** Filtra horizontalmente las tuplas que cumplen el predicado (`alcaldia = 'Iztapalapa'` en la Consulta 1; `t.anio = 2019` en la Consulta 2).
* **Proyección ($\pi$) $\leftrightarrow$ `SELECT <columnas>`:** Restringe verticalmente los atributos entregados en la tabla resultante.
* **Reunión ($\bowtie$) $\leftrightarrow$ `JOIN ... ON`:** Combina las tuplas de las tablas de hechos (`fact_consumo_agua`, `fact_clima`) con su dimensión (`dim_tiempo`) mediante la igualdad de claves (`id_tiempo`), y posteriormente relaciona ambos resúmenes por `(anio, bimestre)`.
* **Extensiones analíticas (Consulta 3):** La consulta oficial del repositorio extiende el núcleo relacional mediante agrupamiento (`GROUP BY t.anio, t.bimestre`) y funciones de agregación (`SUM`, `AVG`, `COUNT` condicional con `CASE WHEN`) para consolidar los indicadores bimestrales.

### Ejecución en RelaX
* **Consultas 1 y 2:** Son compatibles directamente con **RelaX** cargando un subconjunto representativo de filas de `dim_ubicacion`, `dim_tiempo` y `fact_consumo_agua`, utilizando la sintaxis `pi` ($\pi$), `sigma` ($\sigma$) y `join` ($\bowtie$).
* **Consulta 3:** Su núcleo relacional de reuniones y proyecciones es ejecutable en RelaX; sin embargo, el cálculo completo con `CASE WHEN` dentro de `COUNT` y el ordenamiento final (`ORDER BY`) se ejecutan íntegramente en PostgreSQL debido al volumen de datos y a la sintaxis extendida de SQL.
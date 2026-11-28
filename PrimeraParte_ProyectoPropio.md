#  Primera Parte: El Proyecto Propio — SuperMarket (Data Warehouse)
 

##  1. Registro de Datos y Verificación en el Gestor

###  Flujo de captura desde la interfaz web

La aplicación web multi-página de **SuperMarket** (`clientes.html`, `productos.html`, `inventario.html`, `sucursales.html` y `ventas.html`) permite registrar, consultar, editar y eliminar datos mediante un motor centralizado en JavaScript (`CRUD.js`) conectado a un esquema de  PostgreSQL en Supabase.

  

1.  **Captura en el formulario modal (`#modalForm`):**

-  El usuario abre el formulario desde el botón de creación (por ejemplo, `+ Nuevo Cliente` en `clientes.html` o `+ Nueva Venta` en `ventas.html`).

-  El motor `CRUD.js` valida los campos requeridos y realiza la conversión de tipos (`Number(...)` para atributos numéricos y cadenas limpias para atributos de texto) antes de construir el objeto `datosAEnviar`.

2.  **Envío y persistencia:**

-  Al confirmar en **Guardar**, `guardarRegistroCRUD()` ejecuta la inserción sobre el esquema `dw`:

```javascript

await _supabase

.schema('dw')

.from(moduloActualConfig.tabla)

.insert([datosAEnviar]);

```

-  En el caso específico de `ventas.html` (`dw.fact_ventas`), antes de insertar la venta se ejecuta `asegurarTiempoEnDimTiempo(idTiempo)` para garantizar que la clave de fecha (`YYYYMMDD`) exista en `dw.dim_tiempo` con sus atributos descompuestos (`fecha`, `anio`, `mes`, `dia`, `dia_de_la_semana`), cumpliendo así la integridad referencial.

3.  **Verificación directa en el gestor (SQL Editor / Table Editor de Supabase):**

-  Una vez confirmado el registro en la interfaz web, se verifica en el gestor de PostgreSQL mediante una consulta `SELECT` filtrando por la clave primaria o por un atributo identificable del registro recién capturado.

  

**Ejemplo de verificación de cliente recién registrado (`dw.dim_cliente`):**

```sql

SELECT id_cliente, nombre_cliente, email, telefono

FROM  dw.dim_cliente

WHERE nombre_cliente =  'Juan Pérez'

ORDER BY id_cliente DESC;

```

  

**Ejemplo de verificación de venta recién registrada (`dw.fact_ventas`):**

```sql

SELECT  v.id_venta, v.id_tiempo, t.fecha, t.dia_de_la_semana,

v.id_producto, v.cantidad_vendida, v.monto_total,

v.id_cliente, v.id_sucursal

FROM  dw.fact_ventas v

JOIN  dw.dim_tiempo t ON  v.id_tiempo  =  t.id_tiempo

ORDER BY  v.id_venta  DESC

LIMIT  5;

```

-  De esta forma se comprueba que la fila almacenada en PostgreSQL coincide exactamente con los valores capturados en el formulario web.

  

---

  

##  2. Conexión con la Base de Datos

  

###  Arquitectura de comunicación

La interfaz web está desarrollada con HTML5, CSS3 (`estilosVistas.css`) y JavaScript modular (`CRUD.js`), y se comunica con la base de datos **PostgreSQL** alojada en **Supabase** a través de su **API REST / PostgREST** usando el cliente oficial `@supabase/supabase-js@2`:

  

```text

[Navegador / Interfaz Web]

│ (HTML + CRUD.js + @supabase/supabase-js@2)

▼ HTTPS / JSON (PostgREST API - Esquema dw)

[Backend BaaS: Supabase]

│ (Validación de JWT / Auth + Políticas RLS)

▼

[PostgreSQL - Esquema dw]

(Tablas de dimensiones y hechos)

```

  

###  Cómo viajan los datos y manejo de credenciales

1.  **Comunicación desde entorno local o GitHub Pages:**

-  Tanto en ejecución local (`localhost`) como alojada de forma estática en GitHub Pages, la aplicación realiza peticiones HTTPS asíncronas (`fetch` interno del SDK de Supabase) hacia el endpoint del proyecto (`SUPABASE_URL`), especificando el esquema personalizado mediante `.schema('dw')`.

2.  **Seguridad y gestión de credenciales:**

-  **Nunca se expone la llave administrativa (`service_role`) ni la contraseña directa de PostgreSQL** en el código fuente del cliente.

-  En el frontend únicamente se utiliza la llave pública **`anon` (`SUPABASE_ANON_KEY`)**, diseñada para operar desde el navegador bajo el control estricto del motor de seguridad del servidor.

-  **Control de acceso del lado del servidor (Supabase Auth + RLS):**

-  Las credenciales reales de acceso privilegiado y las reglas de autorización residen del lado del servidor en PostgreSQL.

-  Mediante **Row Level Security (RLS)** y la tabla de control de roles (`dw.usuarios_rol` con la función auxiliar `dw.obtener_mi_rol()`), el servidor valida el token JWT de la sesión activa (`auth-guard.js`) antes de permitir operaciones `SELECT`, `INSERT`, `UPDATE` o `DELETE` sobre cada tabla del esquema `dw`.

  

---

  

##  3. Esquema y Reglas de Integridad

  

###  Modelo Relacional (Esquema Estrella `dw`)

El sistema implementa un modelo multidimensional en esquema estrella compuesto por **tablas de dimensiones** y **tablas de hechos** dentro del esquema `dw`:

  

```text

┌─────────────────────┐

│ dw.dim_tiempo │

│─────────────────────│

│ PK id_tiempo (INT) │

│ fecha (DATE) │

│ anio (INT) │

│ mes (INT) │

│ dia (INT) │

│ dia_de_la_semana │

└──────────┬──────────┘

│ 1:N

┌───────────────────┐ │ ┌───────────────────────┐

│ dw.dim_cliente │ │ │ dw.dim_producto │

│───────────────────│ │ │───────────────────────│

│ PK id_cliente │ ▼ │ PK id_producto │

│ nombre_cliente │──►┌─────────────────────┐◄──│ nombre_producto │

│ email │ │ dw.fact_ventas │ │ categoria │

│ telefono │ │─────────────────────│ │ precio_unitario │

└───────────────────┘ │ PK id_venta │ │ id_proveedor │

│ FK id_tiempo │ └───────────┬───────────┘

┌───────────────────┐ │ FK id_producto │ │ 1:N

│ dw.dim_sucursal │ │ FK id_cliente │ ▼

│───────────────────│ │ FK id_sucursal │ ┌───────────────────────┐

│ PK id_sucursal │──►│ cantidad_vendida │ │ dw.fact_inventario │

│ nombre_sucursal│ │ monto_total │ │───────────────────────│

│ ciudad/zona │ └─────────────────────┘ │ PK id_inventario │

└─────────┬─────────┘ ▲ │ FK id_producto │

│ │ │ FK id_sucursal │

└───────────────────────┼───────────────│ stock_actual │

│ │ stock_minimo │

┌─────────┴─────────┐ │ stock_maximo │

│ dw.dim_empleado │ └───────────────────────┘

│───────────────────│

│ PK id_empleado │

│ nombre │

│ puesto │

│ FK id_sucursal │

└───────────────────┘

```

  

###  Claves y Restricciones de Dominio e Integridad Referencial

1.  **Claves Primarias (`PRIMARY KEY`):**

-  Cada entidad cuenta con un identificador único no nulo (`id_cliente`, `id_producto`, `id_sucursal`, `id_empleado`, `id_tiempo`, `id_venta`, `id_inventario`) que garantiza la **integridad de entidad** (ninguna tupla puede tener clave primaria nula ni duplicada).

2.  **Restricciones de Dominio y `NOT NULL`:**

-  **Tipos de datos estrictos:**  `INTEGER` para llaves e indicadores de conteo (`cantidad_vendida`, `stock_actual`, `anio`, `mes`, `dia`), `NUMERIC/DECIMAL` para importes monetarios (`precio_unitario`, `monto_total`), `DATE` para `fecha` y `VARCHAR/TEXT` para descripciones (`nombre_cliente`, `nombre_producto`, `dia_de_la_semana`).

-  **Obligatoriedad (`NOT NULL`):** En tablas críticas como `dw.dim_tiempo` (`id_tiempo`, `fecha`, `anio`, `mes`, `dia`, `dia_de_la_semana`) y en las métricas de `dw.fact_ventas` (`id_producto`, `cantidad_vendida`, `monto_total`), la base de datos rechaza inserciones con valores nulos.

-  **Validación preventiva en aplicación:**  `CRUD.js` verifica campos obligatorios y tipos numéricos antes de enviar la petición a Supabase.

3.  **Integridad Referencial (`FOREIGN KEY`):**

-  En **`dw.fact_ventas`**:

-  `fk_ventas_producto` (`id_producto` $\rightarrow$  `dw.dim_producto(id_producto)`)

-  `fk_ventas_tiempo` (`id_tiempo` $\rightarrow$  `dw.dim_tiempo(id_tiempo)`)

-  `fk_ventas_cliente` (`id_cliente` $\rightarrow$  `dw.dim_cliente(id_cliente)`)

-  `fk_ventas_sucursal` (`id_sucursal` $\rightarrow$  `dw.dim_sucursal(id_sucursal)`)

-  En **`dw.fact_inventario`**:

-  `id_producto` $\rightarrow$  `dw.dim_producto(id_producto)`

-  `id_sucursal` $\rightarrow$  `dw.dim_sucursal(id_sucursal)`

-  En **`dw.dim_empleado`**:

-  `id_sucursal` $\rightarrow$  `dw.dim_sucursal(id_sucursal)`

  

###  Ubicación de Scripts (Creación, Carga, Migración y Seguridad)

En el repositorio del proyecto se organizan los scripts SQL y de aplicación de la siguiente manera:

-  **Scripts SQL de esquema, tablas, carga inicial y políticas de seguridad:** Ubicados en la carpeta `sql/` (o archivos `.sql` del repositorio: `01_crear_esquema_tablas.sql`, `02_carga_datos.sql`, `03_seguridad_rls_roles.sql`), ejecutados directamente en el **SQL Editor** de Supabase.

-  **Lógica de interfaz y operaciones CRUD:** Archivos HTML por módulo (`ventas.html`, `productos.html`, `inventario.html`, `clientes.html`, `sucursales.html`), motor centralizado `CRUD.js`, guardia de autenticación `auth-guard.js` y hoja de estilos `estilosVistas.css` en la raíz del proyecto.

  

###  Justificación de Permisos, Acciones Referenciales y Transacciones

1.  **Acciones Referenciales (`ON DELETE RESTRICT` / `NO ACTION`):**

-  Las llaves foráneas desde `fact_ventas` y `fact_inventario` hacia las dimensiones (`dim_cliente`, `dim_producto`, `dim_sucursal`, `dim_tiempo`) mantienen por defecto **`RESTRICT` / `NO ACTION`**.

-  **Justificación:** En un Data Warehouse, eliminar un cliente, producto o sucursal que ya tiene ventas históricas registradas corrompería los reportes analíticos y dejaría registros huérfanos en las tablas de hechos. Por ello, si se intenta borrar una dimensión con transacciones asociadas, PostgreSQL devuelve un error de integridad referencial (`HTTP 409`) y `CRUD.js` notifica al usuario sin perder consistencia.

2.  **Permisos por Roles (RLS):**

-  Se separan los privilegios entre roles (`admin` y `empleado` en `dw.usuarios_rol`) mediante políticas RLS en PostgreSQL, garantizando que únicamente usuarios autenticados y autorizados puedan modificar registros operativos, evitando la extracción o alteración no autorizada desde el cliente público.

3.  **Atomicidad y Consistencia en Operaciones Compuestas:**

-  Cada sentencia `INSERT`, `UPDATE` o `DELETE` ejecutada mediante la API de PostgREST se procesa dentro de una transacción ACID en PostgreSQL: si falla una restricción de dominio o llave foránea, la operación completa se revierte (`ROLLBACK`) automáticamente.

-  En el registro de ventas (`guardarVentaConTiempo()`), se asegura primero la existencia de la clave en `dw.dim_tiempo` antes de confirmar la inserción en `dw.fact_ventas`, manteniendo la consistencia referencial del esquema estrella.

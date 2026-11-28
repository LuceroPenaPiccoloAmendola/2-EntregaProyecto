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

---

## 4. Práctica integrada 6, 7 y 8

### 4.1 Conjunto F de dependencias funcionales (reglas del negocio)

Una dependencia funcional **X → Y** indica que si dos registros coinciden en los atributos de **X**, también deben coincidir en los de **Y** según las reglas del supermercado:

- **Persona:**
  - `Identificador` → `PrimerNombre`, `SegundoNombre`, `ApellidoPaterno`, `ApellidoMaterno`, `TipoPersona`
    - *Regla del negocio:* Cada persona tiene un identificador único que determina su nombre completo y el tipo de persona registrado.
- **Cliente:**
  - `Identificador` → `Identificador` (clave foránea hacia `Persona(Identificador)`)
    - *Regla del negocio:* Un cliente queda identificado unívocamente por su `Identificador` heredado de `Persona`.
- **Empleado:**
  - `Identificador` → `Puesto`
    - *Regla del negocio:* Cada empleado tiene un único puesto vigente asignado en el registro.
- **Proveedores:**
  - `Identificador` → `Calle`, `Ciudad`, `Num_Calle`
    - *Regla del negocio:* Cada proveedor tiene una única dirección registrada (`Calle`, `Ciudad`, `Num_Calle`).
- **PersonaTeléfono:**
  - `Identificador`, `Teléfono` → `Identificador`, `Teléfono`
    - *Regla del negocio:* Una persona puede tener varios teléfonos y el par identifica cada registro de contacto.
- **ClienteCorreo:**
  - `Identificador`, `Correo` → `Identificador`, `Correo`
    - *Regla del negocio:* Un cliente puede tener varios correos electrónicos; la pareja identifica cada fila.
- **ProveedorCorreo:**
  - `Identificador`, `Correo` → `Identificador`, `Correo`
    - *Regla del negocio:* Un proveedor puede tener varios correos electrónicos; la pareja identifica cada fila.
- **Productos:**
  - `Cod_Barra` → `Nombre`, `Marca`, `Precio`
    - *Regla del negocio:* Cada código de barras identifica un único producto con su nombre, marca (opcional) y precio.
- **Categoria:**
  - `Identificador` → `Nombre`
    - *Regla del negocio:* Cada identificador de categoría corresponde a un único nombre de categoría. (En el esquema actual la clave primaria es `(Cod_Barra, Identificador)`, por lo que `Nombre` depende en realidad de `Identificador` y no de `Cod_Barra`.)
- **Inventario:**
  - `Cod_Barra`, `Fecha_Actu` → `Cantidad`
    - *Regla del negocio:* Para cada producto y fecha de actualización existe una única cantidad registrada.
- **Surtir:**
  - `Cod_Barra`, `Identificador` → `Cod_Barra`, `Identificador`
    - *Regla del negocio:* La relación entre producto y proveedor queda determinada por el par (`Cod_Barra`, `Identificador`).
- **Venta:**
  - `Ticket` → `Identificador_cliente`, `Identificador_empleado`, `Total`, `Dia`, `Mes`, `Año`, `Empleadoventas`
    - *Regla del negocio:* Cada ticket identifica una venta con su cliente, el empleado que atendió, el total, la fecha desglosada y `Empleadoventas`.
  - `Identificador_empleado` → `Empleadoventas`
    - *Regla del negocio:* El identificador del empleado determina el dato de `Empleadoventas` asociado.
- **Incluir:**
  - `Ticket`, `Cod_Barra` → `Ticket`, `Cod_Barra`
    - *Regla del negocio:* Un producto aparece a lo sumo una vez en cada ticket en el esquema actual.

### 4.2 Cierre de atributos paso a paso y claves candidatas

Para calcular el cierre de un conjunto de atributos (se escribe con `+` arriba, por ejemplo `X⁺`), se parte de los mismos atributos y se agregan los que determinan las reglas cuyo lado izquierdo ya esté incluido. Si el cierre cubre todos los atributos de la tabla y ningún subconjunto más pequeño lo logra, es una **clave candidata**:

- **Persona:**
  - Inicio: `{Identificador}⁺` = `{Identificador}`.
  - Con `Identificador` → `PrimerNombre`, `SegundoNombre`, `ApellidoPaterno`, `ApellidoMaterno`, `TipoPersona`: cubre todos los atributos de `Persona`.
  - **Clave candidata:** `{Identificador}`.
- **Cliente:**
  - `{Identificador}⁺` = `{Identificador}`.
  - **Clave candidata:** `{Identificador}`.
- **Empleado:**
  - Inicio: `{Identificador}⁺` = `{Identificador}`.
  - Con `Identificador` → `Puesto`: `{Identificador}⁺` = `{Identificador, Puesto}`.
  - **Clave candidata:** `{Identificador}`.
- **Proveedores:**
  - Inicio: `{Identificador}⁺` = `{Identificador}`.
  - Con `Identificador` → `Calle`, `Ciudad`, `Num_Calle`: `{Identificador}⁺` = `{Identificador, Calle, Ciudad, Num_Calle}`.
  - **Clave candidata:** `{Identificador}`.
- **PersonaTeléfono:**
  - `{Identificador, Teléfono}⁺` = `{Identificador, Teléfono}`.
  - **Clave candidata:** `{Identificador, Teléfono}`.
- **ClienteCorreo:**
  - `{Identificador, Correo}⁺` = `{Identificador, Correo}`.
  - **Clave candidata:** `{Identificador, Correo}`.
- **ProveedorCorreo:**
  - `{Identificador, Correo}⁺` = `{Identificador, Correo}`.
  - **Clave candidata:** `{Identificador, Correo}`.
- **Productos:**
  - Inicio: `{Cod_Barra}⁺` = `{Cod_Barra}`.
  - Con `Cod_Barra` → `Nombre`, `Marca`, `Precio`: cubre todos los atributos de `Productos`.
  - **Clave candidata:** `{Cod_Barra}`.
- **Categoria** *(esquema actual)*:
  - Inicio: `{Cod_Barra, Identificador}⁺`.
  - Con `Identificador` → `Nombre`: `{Cod_Barra, Identificador, Nombre}`.
  - **Clave candidata actual:** `{Cod_Barra, Identificador}`.
- **Inventario:**
  - Inicio: `{Cod_Barra, Fecha_Actu}⁺`.
  - Con `Cod_Barra, Fecha_Actu` → `Cantidad`: `{Cod_Barra, Fecha_Actu, Cantidad}`.
  - **Clave candidata:** `{Cod_Barra, Fecha_Actu}`.
- **Surtir:**
  - `{Cod_Barra, Identificador}⁺` = `{Cod_Barra, Identificador}`.
  - **Clave candidata:** `{Cod_Barra, Identificador}`.
- **Venta:**
  - Inicio: `{Ticket}⁺` = `{Ticket}`.
  - Con `Ticket` → `Identificador_cliente`, `Identificador_empleado`, `Total`, `Dia`, `Mes`, `Año`, `Empleadoventas`: cubre todos los atributos de `Venta`.
  - **Clave candidata:** `{Ticket}`.
- **Incluir:**
  - `{Ticket, Cod_Barra}⁺` = `{Ticket, Cod_Barra}`.
  - **Clave candidata:** `{Ticket, Cod_Barra}`.

### 4.3 Reducción de F a un conjunto mínimo, 3FN y FNBC

1. **Lados derechos simples:** separar cada dependencia con varios atributos a la derecha en dependencias de un solo atributo a la derecha. Por ejemplo, `Cod_Barra → Nombre, Marca, Precio` se separa en `Cod_Barra → Nombre`, `Cod_Barra → Marca` y `Cod_Barra → Precio`.
2. **Eliminar atributos sobrantes a la izquierda:** para una dependencia `X → A` y un atributo `B` dentro de `X`, se comprueba si el cierre de `X` sin `B` ya incluye a `A`. En `Inventario` (`Cod_Barra, Fecha_Actu → Cantidad`), el cierre de `{Cod_Barra}` solo da `{Cod_Barra, Nombre, Marca, Precio}` (no incluye `Cantidad`) y el cierre de `{Fecha_Actu}` solo da `{Fecha_Actu}` (tampoco incluye `Cantidad`), así que no sobra ningún atributo.
3. **Eliminar dependencias redundantes:** para cada dependencia, se calcula su cierre quitando esa misma dependencia del conjunto. Si el atributo de la derecha sigue apareciendo en ese cierre, la dependencia sobra. Por ejemplo, si se tuviera `Ticket → Empleadoventas` junto con `Ticket → Identificador_empleado` y `Identificador_empleado → Empleadoventas`, al quitar `Ticket → Empleadoventas` el cierre de `{Ticket}` sigue llegando a `Identificador_empleado` y, de ahí, a `Empleadoventas`, por lo que esa dependencia es redundante y se elimina.
- **Comprobación explícita de redundancia con cierre:** Si tomamos `Ticket → Empleadoventas` y la retiramos del conjunto, al calcular `{Ticket}⁺` usando las demás dependencias obtenemos `{Ticket, Identificador_cliente, Identificador_empleado, Total, Dia, Mes, Año}` y, por `Identificador_empleado → Empleadoventas`, se sigue alcanzando `Empleadoventas`. Como el atributo derecho sigue dentro del cierre sin esa dependencia, se confirma que es redundante y se elimina.
- **Paso hasta 3FN y comprobación de FNBC:** Con la migración aplicada en `parte1/1.3.md` (`001-normalizacion.sql`), se elimina `Empleadoventas` de `Venta` y se extrae `Categoria_Catalogo(Id_Categoria, Nombre)` enlazada a `Categoria` mediante `fk_categoria_catalogo` (`ON DELETE RESTRICT ON UPDATE CASCADE`), dejando el esquema en 3FN y verificando FNBC al tener `Id_Categoria` como clave primaria/determinante en `Categoria_Catalogo`.

```sql
BEGIN;

ALTER TABLE Venta
    DROP COLUMN IF EXISTS Empleadoventas;

CREATE TABLE IF NOT EXISTS Categoria_Catalogo (
    Id_Categoria VARCHAR(50) PRIMARY KEY,
    Nombre VARCHAR(50) NOT NULL
);

INSERT INTO Categoria_Catalogo (Id_Categoria, Nombre)
SELECT DISTINCT Identificador, Nombre
FROM Categoria
ON CONFLICT (Id_Categoria) DO NOTHING;

ALTER TABLE Categoria
    ADD CONSTRAINT fk_categoria_catalogo
        FOREIGN KEY (Identificador) REFERENCES Categoria_Catalogo (Id_Categoria)
        ON DELETE RESTRICT ON UPDATE CASCADE;

ALTER TABLE Categoria
    DROP COLUMN IF EXISTS Nombre;

COMMIT;
```
<img width="1366" height="638" alt="image" src="https://github.com/user-attachments/assets/146d0560-02f6-4efc-a670-f761adfe4230" />
<img width="784" height="558" alt="image" src="https://github.com/user-attachments/assets/2b6b8e64-c7dc-4aeb-93fa-8b8204b7b807" />
<img width="278" height="464" alt="image" src="https://github.com/user-attachments/assets/571683ff-775c-49f7-a0aa-af5e27b40ed9" />

---

### 4.5 Álgebra relacional y consultas en RelaX / SQL

## Selección (σ) y Proyección (π)

### Consulta 1.1: Productos con precio mayor a 100
1. **Pregunta del dominio:** ¿Cuáles son el código de barras, nombre y precio de los productos cuyo precio es mayor a 100?
2. **Expresión en álgebra relacional:**
   `π cod_barra, nombre, precio (σ precio > 100 (productos))`
3. **Captura de RelaX (árbol y resultado):**
   <img width="648" height="540" alt="image" src="https://github.com/user-attachments/assets/69791e0a-527f-4285-86f2-7fc53248dab9" />

4. **SQL equivalente y comprobación:**
   ```sql
   SELECT cod_barra, nombre, precio
   FROM productos
   WHERE precio > 100;
   ```
   
   <img width="1006" height="729" alt="image" src="https://github.com/user-attachments/assets/34765cbb-8ebd-4441-8d60-7c83112e9a2d" />

### Consulta 1.2: Ventas de diciembre de 2025
1. **Pregunta del dominio:** ¿Cuáles son el ticket y el total de las ventas registradas en el mes 12 del año 2025?
2. **Expresión en álgebra relacional:**
   `π ticket, total (σ mes = 12 ∧ anio = 2025 (venta))`
3. **Captura de RelaX (árbol y resultado):**
   <img width="661" height="531" alt="image" src="https://github.com/user-attachments/assets/ff16a1e5-0ec8-4ab4-8efd-0fe485cffb68" />
   <img width="645" height="424" alt="image" src="https://github.com/user-attachments/assets/a2023fb4-1f1b-4505-accc-0c25147b3b16" />

4. **SQL equivalente y comprobación:**
   ```sql
   SELECT ticket, total
   FROM venta
   WHERE mes = 12 AND anio = 2025;

<img width="1005" height="725" alt="image" src="https://github.com/user-attachments/assets/91fe6b39-9feb-4c81-80af-608b33410e1a" />


### Consulta 1.3: Marcas distintas de productos con precio menor o igual a 250
1. **Pregunta del dominio:** ¿Cuáles son las marcas distintas de productos cuyo precio es menor o igual a 250?
2. **Expresión en álgebra relacional:**
   `π marca (σ precio ≤ 250 (productos))`
3. **Captura de RelaX (árbol y resultado):**
  <img width="652" height="540" alt="image" src="https://github.com/user-attachments/assets/b84a53b2-3f4c-4d65-8673-8f6e196fcf31" />
  <img width="645" height="539" alt="image" src="https://github.com/user-attachments/assets/02b6d850-a3ad-478b-a77e-0b1f6c4a519b" />

4. **SQL equivalente y comprobación:**
   ```sql
   SELECT DISTINCT marca
   FROM productos
   WHERE precio <= 250;

<img width="1081" height="728" alt="image" src="https://github.com/user-attachments/assets/8d7d62ff-a04d-48b2-830e-be0ef360fb5b" />

---

## Unión (∪), Diferencia (−) e Intersección (∩)

### Consulta 2.1: Códigos de barras en categoría o incluir (Unión)
1. **Pregunta del dominio:** ¿Cuáles son todos los códigos de barras (`cod_barra`) que aparecen ya sea en la tabla `categoria` o en la tabla `incluir`?
2. **Expresión en álgebra relacional:**
   ```text
   cods_categoria = π cod_barra (categoria)
   cods_incluir = π cod_barra (incluir)
   cods_categoria ∪ cods_incluir
   
<img width="654" height="536" alt="image" src="https://github.com/user-attachments/assets/486909b6-df5a-4a4e-8b90-3c7a8e4323b4" />
<img width="284" height="545" alt="image" src="https://github.com/user-attachments/assets/8f0d6995-09ea-4a9b-b816-533aba0fceaf" />
<img width="379" height="552" alt="image" src="https://github.com/user-attachments/assets/e3375d46-083b-4b50-af2d-4c7e10d35231" />
<img width="1085" height="725" alt="image" src="https://github.com/user-attachments/assets/eaf5c72e-f8b8-4f6a-bac1-44c55ce262aa" />


### Consulta 2.2: Códigos de barras en productos pero no en incluir (Diferencia)
1. **Pregunta del dominio:** ¿Qué códigos de barras (`cod_barra`) están registrados en `productos`, pero no aparecen en la tabla `incluir`?
2. **Expresión en álgebra relacional:**
   ```text
   cods_productos = π cod_barra (productos)
   cods_incluir = π cod_barra (incluir)
   cods_productos - cods_incluir

<img width="652" height="500" alt="image" src="https://github.com/user-attachments/assets/4453df90-c149-4d02-8617-eed128e591ee" />
<img width="655" height="552" alt="image" src="https://github.com/user-attachments/assets/3a048b8b-2b57-4558-b7c4-c103ab1e618e" />
<img width="1092" height="722" alt="image" src="https://github.com/user-attachments/assets/92e8354c-45d8-4adf-9401-a24789968533" />


### Consulta 2.3: Códigos de barras en categoría e incluir (Intersección)
1. **Pregunta del dominio:** ¿Qué códigos de barras (`cod_barra`) aparecen tanto en la tabla `categoria` como en la tabla `incluir`?
2. **Expresión en álgebra relacional:**
   ```text
   cods_categoria = π cod_barra (categoria)
   cods_incluir = π cod_barra (incluir)
   cods_categoria ∩ cods_incluir

<img width="662" height="551" alt="image" src="https://github.com/user-attachments/assets/0d5956d6-75af-4722-bf56-fedcab63d725" />
<img width="662" height="551" alt="image" src="https://github.com/user-attachments/assets/cff9561b-f1c0-40bc-b5e2-10809af56bb7" />
<img width="1096" height="726" alt="image" src="https://github.com/user-attachments/assets/040ff946-e1d1-40de-ae2d-c2b5ebb0e559" />

---

## Producto Cartesiano (×)

### Consulta 3.1: Combinaciones de categoría filtrada y ventas de diciembre de 2025
1. **Pregunta del dominio:** ¿Cuáles son todas las combinaciones posibles entre la categoría con `id_categoria = '1'` y las ventas de diciembre de 2025 (`mes = 12 ∧ anio = 2025`), mostrando el nombre de la categoría y el ticket de la venta?
2. **Expresión en álgebra relacional:**
   `π nombre, ticket ((σ id_categoria = '1' (categoria_catalogo)) x (σ mes = 12 ∧ anio = 2025 (venta)))`
3. **Captura de RelaX (árbol y resultado):**
   <img width="651" height="550" alt="image" src="https://github.com/user-attachments/assets/bc08e156-f001-4531-a752-37d729027981" />
   <img width="667" height="389" alt="image" src="https://github.com/user-attachments/assets/6beb1f50-66de-4f2e-8ab1-e54722cc595d" />

4. **SQL equivalente y comprobación:**
   ```sql
   SELECT c.nombre, v.ticket
   FROM (
       SELECT nombre
       FROM categoria_catalogo
       WHERE id_categoria = '1'
   ) AS c
   CROSS JOIN (
       SELECT ticket
       FROM venta
       WHERE mes = 12 AND anio = 2025
   ) AS v;

<img width="1098" height="729" alt="image" src="https://github.com/user-attachments/assets/75245a4d-9cf9-4874-aa90-e63b2efd2244" />


---

## Reunión / Join (⋈)

### Consulta 4.1: Detalle de productos incluidos en ventas (Reunión natural)
1. **Pregunta del dominio:** ¿Qué tickets, códigos de barras, nombres y precios de productos aparecen registrados en los renglones de venta (`incluir`)?
2. **Expresión en álgebra relacional:**
   `π ticket, cod_barra, nombre, precio (incluir natural join productos)`
3. **Captura de RelaX (árbol y resultado):**
   <img width="651" height="529" alt="image" src="https://github.com/user-attachments/assets/7bade2a4-9cdd-4827-959d-84afb230288c" />
   <img width="650" height="544" alt="image" src="https://github.com/user-attachments/assets/3f4c7fcc-8240-4b3f-9b64-f41fb7737c14" />
   <img width="660" height="356" alt="image" src="https://github.com/user-attachments/assets/5f2722e7-8050-4b41-bcb5-6849bf45e6aa" />

4. **SQL equivalente y comprobación:**
   ```sql
   SELECT i.ticket, i.cod_barra, p.nombre, p.precio
   FROM incluir AS i
   INNER JOIN productos AS p
       ON i.cod_barra = p.cod_barra;

<img width="1109" height="731" alt="image" src="https://github.com/user-attachments/assets/9629a9c0-57bc-4acb-bda3-229a70f5108c" />


### Consulta 4.2: Asociación de códigos de barras con su categoría del catálogo (Theta-Join)
1. **Pregunta del dominio:** ¿Qué códigos de barras (`cod_barra`) están asociados a cada categoría del catálogo y cuál es el nombre (`nombre`) de dicha categoría?
2. **Expresión en álgebra relacional:**
   `π cod_barra, nombre (categoria ⋈ identificador = id_categoria categoria_catalogo)`
3. **Captura de RelaX (árbol y resultado):**
  <img width="661" height="555" alt="image" src="https://github.com/user-attachments/assets/75858fd3-8f1b-4168-a5fc-fdba4ba8143f" />
  <img width="663" height="544" alt="image" src="https://github.com/user-attachments/assets/49242f67-2fec-410f-a683-6a2dce2136df" />

4. **SQL equivalente y comprobación:**
```sql
SELECT c.cod_barra, cc.nombre
FROM categoria AS c
INNER JOIN categoria_catalogo AS cc
    ON c.identificador = cc.id_categoria;
```

<img width="1071" height="735" alt="image" src="https://github.com/user-attachments/assets/7f340758-d29f-4583-9d2e-58bfd0673007" />


### Consulta 4.3: Ventas de 2025 y productos incluidos (Reunión natural con selección)
1. **Pregunta del dominio:** ¿Qué tickets de ventas del año `2025`, su total (`total`) y los códigos de barras de productos (`cod_barra`) incluidos aparecen registrados?
2. **Expresión en álgebra relacional:**
   `π ticket, total, cod_barra (σ anio = 2025 (venta natural join incluir))`
3. **Captura de RelaX (árbol y resultado):**
  <img width="657" height="559" alt="image" src="https://github.com/user-attachments/assets/1538d796-37cf-4a48-a12a-fed9746fc4e7" />
  <img width="652" height="555" alt="image" src="https://github.com/user-attachments/assets/85a71b01-95a1-4a36-9121-395225d59079" />

4. **SQL equivalente y comprobación:**
   ```sql
   SELECT v.ticket, v.total, i.cod_barra
   FROM venta AS v
   INNER JOIN incluir AS i
       ON v.ticket = i.ticket
   WHERE v.anio = 2025;
   ```

   <img width="1072" height="727" alt="image" src="https://github.com/user-attachments/assets/80688bba-562e-4f09-b1b7-2c85a00227d5" />

---

## Reunión Externa / Left Join (⟕)

### Consulta 5.1: Productos y su asociación con tickets de venta (Left Outer Join)
1. **Pregunta del dominio:** ¿Qué códigos de barras (`cod_barra`) y nombres (`nombre`) están registrados en `productos`, y en qué `ticket` de `incluir` aparecen (conservando todos los productos aunque no estén en `incluir`)?
2. **Expresión en álgebra relacional:**
   `π productos.cod_barra, productos.nombre, incluir.ticket (productos left join incluir)`
3. **Captura de RelaX (árbol y resultado):**
  <img width="651" height="540" alt="image" src="https://github.com/user-attachments/assets/89e66461-9d0f-4004-890f-f5446f398e61" />
  <img width="649" height="548" alt="image" src="https://github.com/user-attachments/assets/b897d2d9-1e31-4d0f-afff-80d77637b9a5" />
  <img width="649" height="558" alt="image" src="https://github.com/user-attachments/assets/08910597-99ee-4ea3-949e-ffd219ad353a" />

4. **SQL equivalente y comprobación:**
   ```sql
   SELECT p.cod_barra, p.nombre, i.ticket
   FROM productos AS p
   LEFT JOIN incluir AS i
       ON p.cod_barra = i.cod_barra;

<img width="1080" height="740" alt="image" src="https://github.com/user-attachments/assets/96800358-5e5e-4485-89ec-546d1207a9ec" />

### Consulta 5.2: Categorías del catálogo y códigos de barras asociados (Left Outer Join con condición)
1. **Pregunta del dominio:** ¿Qué categorías existen en `categoria_catalogo` (`id_categoria`, `nombre`) y qué códigos de barras (`cod_barra`) tienen asignados en `categoria`, conservando todas las categorías del catálogo aunque no tengan correspondencia?
2. **Expresión en álgebra relacional:**
   `π categoria_catalogo.id_categoria, categoria_catalogo.nombre, categoria.cod_barra (categoria_catalogo left join id_categoria = identificador categoria)`
3. **Captura de RelaX (árbol y resultado):**
   <img width="656" height="546" alt="image" src="https://github.com/user-attachments/assets/3baad014-38d0-4a3c-a40a-00c8bfc6bd73" />
   <img width="646" height="553" alt="image" src="https://github.com/user-attachments/assets/6e4454b5-605a-49e6-b3c2-0d57d478fbd2" />

4. **SQL equivalente y comprobación:**
   ```sql
   SELECT cc.id_categoria, cc.nombre, c.cod_barra
   FROM categoria_catalogo AS cc
   LEFT JOIN categoria AS c
       ON cc.id_categoria = c.identificador;

<img width="1077" height="737" alt="image" src="https://github.com/user-attachments/assets/ef4cc439-3771-4738-bfeb-7e08ea815a9d" />

---

## Renombramiento y Reunión (ρ, ⋈)

### Consulta 6: Reporte de renglones de venta con atributos renombrados de producto
1. **Pregunta del dominio:** ¿Cuáles son los tickets de venta (`ticket`), códigos de barras (`cod_barra`), nombres renombrados como `producto_nombre` y precios unitarios renombrados como `precio_unitario` de los productos incluidos en ventas?
2. **Expresión en álgebra relacional:**
   `π ticket, cod_barra, producto_nombre, precio_unitario (incluir ⋈ (ρ nombre -> producto_nombre, precio -> precio_unitario (productos)))`
3. **Captura de RelaX (árbol y resultado):**
   <img width="656" height="553" alt="image" src="https://github.com/user-attachments/assets/e7faca30-c43f-4180-b173-1e150a04f6f4" />
   <img width="650" height="548" alt="image" src="https://github.com/user-attachments/assets/943b0a95-86e4-47af-919e-4e9e5a6eabe5" />

4. **SQL equivalente y comprobación:**
   ```sql
   SELECT
       i.ticket,
       i.cod_barra,
       p.nombre AS producto_nombre,
       p.precio AS precio_unitario
   FROM incluir AS i
   INNER JOIN productos AS p
       ON i.cod_barra = p.cod_barra;

<img width="1081" height="733" alt="image" src="https://github.com/user-attachments/assets/1a479d6d-0d0e-4304-bddb-a0e34d4cd441" />








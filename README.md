# powerbi-transformacion-ventas

## 1. Contexto y Objetivo del Proyecto
Este repositorio documenta la primera práctica del módulo de Power BI (**Conectividad y Transformación de Datos en Power BI**), centrada en la limpieza, estandarización y normalización de un dataset comercial (`VENTAS_EXPORT`) mediante **Power Query** en Power BI Desktop. El objetivo es dejar los datos listos para el modelado y análisis sin inconsistencias, duplicados ni distorsiones en métricas clave.

---

## 2. Secuencia de Transformaciones Aplicadas en Power Query

### 2.1. Conexión al origen, estructura inicial y renombrado a `snake_case`
Se conectó el origen de datos y se promovieron los encabezados (`Table.PromoteHeaders`) para trabajar sobre las 20 columnas técnicas originales. Luego se renombraron los campos (`Table.RenameColumns`) a `snake_case` descriptivo (como `COD_OP` → `id_operacion`, `COD_CLI` → `id_cliente`, `NOM_CLI` → `nombre_cliente`, `PU_VTA` → `precio_unitario`, `DTO_PCT` → `descuento_pct` y `TOT_VTA` → `total_venta`) para mejorar la legibilidad y evitar ambigüedades en las consultas.

<img width="1279" height="756" alt="image" src="https://github.com/user-attachments/assets/848dc045-b3dc-4b18-8435-c4155decda50" />

<img width="1279" height="711" alt="image" src="https://github.com/user-attachments/assets/2a0badb2-36c0-4183-b86c-74636e6ec25e" />

---

### 2.2. Limpieza de texto y estandarización de categorías
Se aplicaron transformaciones de texto para quitar espacios al inicio y al final (`Texto recortado` / `Text.Trim`) y unificar mayúsculas/minúsculas (`Texto en mayúsculas` / `Text.Upper`), evitando que diferencias de formato o espacios extra fragmenten agrupaciones y filtros en categorías como canales, segmentos o ubicaciones.

<img width="1279" height="697" alt="image" src="https://github.com/user-attachments/assets/1f745595-a7ca-470d-b8a6-1dc75da12b6f" />

---

### 2.3. Justificación de tipos de datos
Cada columna se tipificó según su naturaleza y el uso analítico esperado:
* **Texto (`Text`):** para identificadores (`id_operacion`, `id_cliente`, `id_producto`), teléfonos, correos y etiquetas descriptivas, ya que no deben sumarse ni promediarse y deben conservar su formato exacto.
* **Fecha (`Date` / `DateTime`):** para campos temporales (`fecha_venta`, `fecha_alta_cliente`), habilitando análisis por período, filtros cronológicos y cálculos de antigüedad.
* **Número entero (`Int64` / Whole Number):** para `cantidad`, que expresa unidades discretas vendidas.
* **Número decimal / moneda (`Decimal` / `Fixed Decimal`):** para `precio_unitario`, `descuento_pct` y `total_venta`, asegurando precisión aritmética en importes, descuentos, sumas y promedios.

<img width="1130" height="615" alt="image" src="https://github.com/user-attachments/assets/fac7a976-fa49-4e08-bcb4-f22e14e26e36" />

---

### 2.4. Tratamiento de filas vacías, duplicados y valores nulos
Para evitar doble conteo y sesgos en sumas o promedios se aplicaron criterios diferenciados:
* **Filas en blanco y duplicados:** se eliminaron filas vacías (`Filas en blanco eliminadas`) y duplicados (`Duplicados quitados`).
* **Campos de texto opcionales:** en atributos textuales de contacto sin valor se aplicó reemplazo por texto (`"sin dato"`) únicamente sobre campos de texto, sin tocar columnas numéricas.
* **Campos numéricos y `total_venta`:** nunca se colocaron etiquetas de texto en columnas numéricas para no romper cálculos ni promedios; los valores faltantes o inconsistentes en campos numéricos se resolvieron con criterios numéricos, columna personalizada (`Personalizada agregada`), filtrados y ajustes de columnas y tipos (`Filas filtradas`, `Columnas quitadas`, `Columnas reordenadas`, `Tipo cambiado2`).

<img width="1094" height="535" alt="image" src="https://github.com/user-attachments/assets/6f99b8a4-9b86-4c3b-ad35-888c9f8332b0" />

<img width="1259" height="618" alt="image" src="https://github.com/user-attachments/assets/dd45cb80-5acd-47cb-aa9a-5522441592ec" />

---

## 3. Normalización del Modelo: Dimensión `Clientes` y Hecho `Ventas`
Para separar los atributos maestros del cliente de los registros de cada transacción y evitar redundancias, el flujo se dividió en dos consultas vinculadas mediante la clave `id_cliente`:
* **`Clientes` (Dimensión):** conserva los campos propios del cliente y aplica `Table.Distinct` sobre `id_cliente` (`Duplicados quitados1`) para mantener un único registro por cliente.
* **`Ventas` (Hecho):** conserva los campos de cada operación (`Table.SelectColumns` / `Otras columnas quitadas`) junto con `id_cliente` como clave de relación con `Clientes`.

<img width="1273" height="606" alt="image" src="https://github.com/user-attachments/assets/993bcb4a-67d7-4ca7-a3b9-2bd106de6316" />

<img width="1279" height="745" alt="image" src="https://github.com/user-attachments/assets/8403ebac-796c-438a-a886-ff9509601319" />

<img width="1268" height="752" alt="image" src="https://github.com/user-attachments/assets/3e875d28-73fb-4145-b81c-8d2a271e2c21" />

# Documentación de limpieza y transformación de datos

Este documento describe los cambios realizados a los datasets de **contactos, productos y ventas**, con el fin de estandarizar y preparar la información para su análisis en **Power BI** mediante **Power Query**.

---

## Fuente de datos
Los datasets provienen de diferentes archivos de contactos (clientes, proveedores y empleados), productos y ventas (órdenes, detalle y ventas mensuales).  

- `contactos_clientes.csv`  
- `contactos_empleados.csv`  
- `contactos_proveedores.csv`  
- `productos_erp.csv`  
- `ventas_ordenes.csv`  
- `ventas_detalle.csv`  
- `ventas_mensuales.csv`  

---

## Cambios realizados


### Estandarización de nombres
Se cambiaron los encabezados de las columnas para mantener un formato consistente en **snake_case**.  

---

### Limpieza y consolidación de contactos
Los datos de clientes, empleados y proveedores se integraron en una sola tabla denominada **contactos_consolidados**.  

Principales transformaciones:
- Eliminación de registros vacíos (`n/a`, `.`).  
- Corrección de correos electrónicos incompletos o en columnas incorrectas.  
- Separación del código de país y número nacional en la columna *telefono*.  
- Correos inválidos (sin “@” o terminados en “.c”) se marcaron como `null` para preservar integridad.  

---

### Normalización de ventas
Se integraron las tablas **ventas_ordenes**, **ventas_detalle** y **ventas_mensuales** en una sola tabla llamada **ventas_normalizadas**.  
- Se utilizó **Merge** para combinar *ordenes* y *detalle*.  
- Se aplicó **Append** para anexar *mensuales*.  
- Los datos mensuales fueron transformados con **Unpivot**, convirtiendo los meses en registros individuales para análisis temporal.  
- Los valores no numéricos en los montos se reemplazaron por `null`.

---

### Relaciones y consistencia de datos
Se establecieron relaciones entre las tablas:
- `ventas_normalizadas` ↔ `productos_erp` (por `producto_id`)  
- `ventas_normalizadas` ↔ `contactos_consolidados` (por `id`)  

Se validaron las cardinalidades (1 → *) y se mantuvo dirección de filtrado única para conservar integridad referencial.

---

### Criterios y decisiones
- Se conservaron registros con IDs repetidos pero valores distintos, ya que no existía una “fuente de verdad” que indicara cuál era correcto.  
- Los productos sin correspondencia en `productos_erp` se mantuvieron documentando la inconsistencia.  
- En un entorno real, estos registros se trasladarían a una **zona de cuarentena** para revisión, no se eliminarían.  

---

## Archivos generados
- `transformacion_ventas.pbix` → Archivo Power BI con todas las transformaciones y relaciones aplicadas.  
- `Informe de transformación de datos.pdf` → Informe con las decisiones de limpieza y justificación de los procesos.  
- `README.md` → Este documento con la descripción y justificación general del proceso de limpieza.  



## Backlog Sprint 3 (cerrado)

**Sprint goal:** cerrar el producto para entregárselo a Mauricio: completar las 4 historias que quedaban (compras por proveedor, factura básica, comparación de periodos e ideas de marketing), activar la lectura de facturas con IA, pulir la interfaz con lo que salió de las pruebas de usabilidad y dejar la aplicación desplegada en la nube con su manual de usuario.

| HU | Historia | Responsable | Estimación | Estado |
|---|---|---|---|---|
| HU-07 | Ver compras por proveedor | Valentina Zapata (backend) / Jerónimo Ramírez (frontend) | 3 puntos | Completada |
| HU-12 | Generar factura básica | Valentina Zapata / Jerónimo Ramírez | 5 puntos | Completada |
| HU-18 | Comparar periodos de venta | Valentina Zapata / Jerónimo Ramírez | 3 puntos | Completada |
| HU-22 | Sugerir ideas de marketing | Valentina Zapata / Jerónimo Ramírez | 5 puntos | Completada |
| Compromiso Review S1/S2 | Lectura automática de facturas con la API de IA activada | Valentina Zapata | 2 puntos | Completada |
| Mejora | Editar el precio de venta de una receta existente | Valentina Zapata | 1 punto | Completada |

**Resumen del producto:** Sprint 1 cerró con 14 historias, Sprint 2 con 7 y Sprint 3 con 4 más los dos compromisos de arriba. **El backlog original queda completo (25 historias).** Lo que salga de las pruebas de usabilidad formales y no se alcance a aplicar queda como historias para un hipotético Sprint 4 (ver la sección de Pruebas de Usabilidad).

**Detalle de las historias**

**HU-07 — Ver compras por proveedor**
**Como** dueño/administrador, **quiero** registrar lo que le compro a cada proveedor y ver cuánto le he pagado, **para** saber a quién le compro más y llevar el control de lo que gasto en insumos.

- **Tareas:** modelo `Compra` y endpoints `POST /api/compras`, `GET /api/compras`, `GET /api/compras/por-proveedor` (backend); pantalla "Compras a proveedores" con formulario, resumen por proveedor y filtro por fechas (frontend).
- **Criterios de aceptación:** al registrar una compra, la cantidad se suma al inventario del insumo; si no se indica proveedor, se usa el que ya tiene el insumo; el resumen muestra por proveedor el número de compras, el total pagado y los insumos, ordenado de mayor a menor gasto. Se rechaza la compra si el insumo no existe, la cantidad no es positiva, el insumo no tiene proveedor y no se escribió uno, o quien la hace es empleado; en esos casos el inventario no cambia.

**HU-12 — Generar factura básica**
**Como** dueño/administrador, **quiero** generar una factura de un pedido, **para** entregársela al distribuidor sin hacerla a mano en Excel.

- **Tareas:** modelos `Factura` y `factura_ventas`, endpoints `POST /api/facturas`, `GET /api/facturas`, `GET /api/facturas/{id}` (backend); botón "Generar factura de este pedido" al registrar una venta, selección de ventas en el historial y vista imprimible de la factura (frontend).
- **Criterios de aceptación:** la factura agrupa una o varias ventas, tiene número consecutivo (FAC-0001), cliente, líneas con cantidad, precio unitario y subtotal, y el total correcto; se puede imprimir o guardar como PDF. Se rechaza si las ventas son de distribuidores distintos, si alguna no existe, si alguna ya está facturada o si quien la pide es empleado.
- **Nota:** es un comprobante de venta, no reemplaza la factura electrónica ante la DIAN (está aclarado en la misma factura).

**HU-18 — Comparar periodos de venta**
**Como** dueño/administrador, **quiero** comparar las ventas de un periodo con otro, **para** saber si el negocio va mejor o peor que antes y qué productos subieron o bajaron.

- **Tareas:** endpoint `GET /api/dashboard/comparar` con dos rangos de fechas (backend); sección "Comparar periodos" en Análisis de ventas con atajos "este mes vs. mismos días del mes anterior", "últimos 7 días vs. 7 anteriores" y fechas personalizadas (frontend).
- **Criterios de aceptación:** para cada periodo se muestran número de ventas, unidades, ingresos y ganancia, más la variación porcentual y el detalle por producto. Si el periodo de referencia no tuvo ventas, no se inventa un porcentaje (se muestra "sin datos para comparar"). Se rechaza un rango con la fecha inicial posterior a la final y el acceso de empleados.

**HU-22 — Sugerir ideas de marketing**
**Como** dueño/administrador, **quiero** recibir ideas concretas para vender más, **para** aprovechar los datos que ya registro sin tener que analizarlos yo.

- **Tareas:** endpoint `GET /api/ia/marketing` que resume ventas de los últimos 30 días frente a los 30 anteriores por producto y distribuidor; generación con la API de Claude y regla local de respaldo (backend); sección "Ideas para vender más" en Recomendaciones IA (frontend).
- **Criterios de aceptación:** las ideas salen de los datos del negocio: impulsar el producto que más deja si no es el más vendido, recuperar a los distribuidores cuyos pedidos cayeron 20 % o más, fidelizar al distribuidor con más ganancia y reactivar productos sin ventas en 30 días. Sin ventas en el último mes no se inventan ideas. A la IA no se le envían los nombres de los distribuidores (van como alias y se traducen al recibir la respuesta). Si la IA falla, se usan las reglas.

**Compromiso: lectura de facturas con IA activada**
En las Reviews de los Sprints 1 y 2 Mauricio pidió activar la lectura automática de facturas. Al revisar la configuración encontramos la causa de que nunca funcionara: **el backend no leía el archivo `.env`**, así que la `ANTHROPIC_API_KEY` nunca llegaba al código. Se agregó `python-dotenv` (se carga en `app/__init__.py`), se actualizó el nombre del modelo por defecto y en producción la key va como variable de entorno en Render. Se agregaron pruebas que simulan la respuesta de la IA (no se llama al servicio real en CI).

**Mejora: editar el precio de venta**
Escribiendo el manual de usuario notamos que una receta creada sin precio no se podía corregir después (la ganancia quedaba en $0 para siempre). Se agregó `PATCH /api/recetas/{id}/precio` y el botón "Editar precio" en la tabla de recetas. Las ventas pasadas conservan el precio con el que se registraron.
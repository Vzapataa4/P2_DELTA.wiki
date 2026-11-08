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

## Casos de Prueba — Sprint 3

Conexión HU → Criterio de Aceptación (CA) → Caso de Prueba (CP). Las pruebas están en `backend/tests/test_sprint3.py` y se ejecutaron con `pytest`: **53/53 pasando** (25 de Sprint 1 + 14 de Sprint 2 + 14 de Sprint 3).

| HU | CP | Tipo | Prueba automatizada | Resultado |
|---|---|---|---|---|
| HU-07 | CP-07.1 | Happy path | `test_hu07_compra_suma_inventario_y_agrupa_por_proveedor_happy_path` (1.000 + 5.000 gr = 6.000; dos proveedores ordenados por gasto) | Pasó |
| HU-07 | CP-07.2 | Alterno | `test_hu07_compra_invalida_no_modifica_inventario_alterno` (400 sin proveedor, 404 insumo inexistente, 422 cantidad 0, 403 empleado, 400 rango invertido; inventario intacto) | Pasó |
| HU-12 | CP-12.1 | Happy path | `test_hu12_factura_agrupa_ventas_del_pedido_happy_path` (4 × $1.500 + 3 × $2.000 = $12.000) | Pasó |
| HU-12 | CP-12.2 | Alterno | `test_hu12_reglas_de_factura_alterno` (400 distribuidores distintos, 404 venta inexistente, 403 empleado, 409 doble factura, 422 lista vacía) | Pasó |
| HU-18 | CP-18.1 | Happy path | `test_hu18_compara_dos_periodos_happy_path` (marzo 10 uds vs. abril 15 uds de 2020 → +50 %, ganancia $13.500) | Pasó |
| HU-18 | CP-18.2 | Alterno | `test_hu18_periodo_sin_ventas_y_rangos_invalidos_alterno` (sin ventas → variación nula, 400 rango invertido, 403 empleado, 422 parámetro faltante) | Pasó |
| HU-22 | CP-22.1 | Happy path | `test_hu22_ideas_salen_de_los_datos_del_negocio_happy_path` (impulsar, recuperar, fidelizar y reactivar según los datos) | Pasó |
| HU-22 | CP-22.2 | Alterno | `test_hu22_sin_ventas_no_inventa_ideas_y_rol_alterno` | Pasó |
| HU-22 | CP-22.3 | Privacidad | `test_hu22_a_la_ia_no_le_llegan_nombres_de_distribuidores` | Pasó |
| HU-22 | CP-22.4 | Degradación | `test_hu22_si_la_ia_falla_se_usan_reglas_alterno` | Pasó |
| Factura IA | CP-F.1 | Happy path | `test_factura_con_ia_activada_devuelve_lineas_para_confirmar` (descarta líneas en 0) | Pasó |
| Factura IA | CP-F.2 | Alterno | `test_factura_con_respuesta_ilegible_pide_llenado_manual_alterno` | Pasó |
| Precio | CP-P.1 | Happy path | `test_editar_precio_actualiza_ganancia_sin_tocar_ventas_pasadas` | Pasó |
| Precio | CP-P.2 | Alterno | `test_editar_precio_invalido_alterno` (422 negativo, 403 empleado, 404 inexistente) | Pasó |

**Pruebas E2E en navegador** (`e2e/test_flujo_navegador.py`, Playwright):

| CP | Flujo | Resultado |
|---|---|---|
| CP-E2E.1 | Administrador entra, registra una compra, registra una venta a un distribuidor nuevo y genera su factura | Pasó |
| CP-E2E.2 | Empleado entra, solo ve Inventario y si intenta abrir `/historial` vuelve a Inventario | Pasó |
| CP-E2E.3 | Contraseña incorrecta muestra el error y no deja entrar | Pasó |

**Evidencia de ejecución**

```
$ python3 -m pytest tests/ -v --cov=app
...
53 passed
Total coverage: 90%

$ APP_URL=http://localhost:5173 python3 -m pytest e2e -v
3 passed
```

No se encontraron errores en esta ronda de pruebas automáticas.

## Pruebas Automáticas de Software

Se mantiene la estrategia del Sprint 2 (ver página SPRINT 2): mínimo una prueba de happy path y una de flujo alterno por funcionalidad, con trazabilidad HU → CA → CP en el nombre de cada prueba. Lo nuevo de este sprint:

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| Compras por proveedor (HU-07) | Integración con verificación de efecto secundario | La regla importante es que la compra suba el inventario; se verifica la cantidad después de cada caso, incluidos los rechazados. |
| Factura básica (HU-12) | Integración + reglas de negocio | Las reglas (mismo distribuidor, sin doble factura) son las que evitan errores con el cliente; cada una tiene su código de respuesta. |
| Comparar periodos (HU-18) | Integración con fechas controladas | Las ventas de prueba se mueven a 2020 para que el resultado sea exacto y no dependa de la fecha en que corre la prueba. |
| Ideas de marketing (HU-22) | Unitaria sobre la regla + doble de prueba (mock) de la IA | La IA no es determinista. Se prueba la regla con datos armados a mano y, con un cliente falso de Anthropic, que no se filtren nombres y que una falla caiga en las reglas. |
| Lectura de factura con IA | Doble de prueba (mock) de la IA | Valida el contrato de la respuesta (JSON, líneas en 0 descartadas, texto ilegible → llenado manual) sin gastar créditos ni depender de internet. |
| Flujo completo (login, compra, venta, factura, roles) | **E2E en navegador** con Playwright (planeado en Sprint 2) | Es la única forma de validar frontend y backend juntos, como los usa Mauricio. |

**Estado actual**

- **53 pruebas automáticas de backend + 3 E2E**, todas pasando.
- **Cobertura de código: 90 %** (piso del pipeline: 85 %). Lo no cubierto es sobre todo la llamada real a la API de IA y el script de datos de demostración.
- Análisis estático: `ruff` sin errores y `oxlint` con 0 advertencias.
- **Pipeline:** se agregó el job `e2e` a `.github/workflows/ci.yml`. Levanta backend y frontend en la máquina de GitHub y corre las pruebas en Chromium después de que pasan `backend` y `frontend`.

## Pruebas de Usabilidad — Ejecución y resultados

> **Sección a cargo de Jerónimo Ramírez.** Se ejecuta con el Protocolo de Pruebas de Usabilidad del Sprint 2 (tareas T1 a T9, hipótesis H1 a H5, criterios: éxito, tiempo, errores, SUS y percepción de utilidad).

## Protocolo de Pruebas de Usabilidad

**Alcance:** en el Sprint 2 se planea el protocolo; la ejecución formal con los usuarios finales es en el Sprint 3. El 21 de octubre de 2026 el equipo ya realizó 4 pruebas de usabilidad iniciales con clientes y administradores; sus resultados están en la página SPRINT 2 de esta Wiki ("Análisis de Resultados y Conclusiones: Pruebas de Usabilidad").

**Objetivo**

Verificar que las personas que van a usar La Amassadera Inteligente en su trabajo diario pueden completar sus tareas principales sin ayuda, rápido y sin errores.

**Participantes (usuarios finales)**

| Perfil | Cantidad | Por qué |
|---|---|---|
| Administrador (Mauricio Acosta) | 1 | Es el dueño y quien usa todas las funciones, incluidas las financieras. |
| Personal de producción | 2 a 3 | Usan solo el inventario; son los que más rechazan cambios respecto a Excel (riesgo R6). |

Cada sesión es individual, de unos 25 minutos, con un moderador que habla lo mínimo y un observador que anota. Se usa la versión desplegada del MVP con datos de ejemplo, y se pide a cada persona pensar en voz alta.

**Tareas**

Las tareas se redactan como objetivos reales de la persona, sin decir dónde hacer clic.

| # | Perfil | Tarea (lo que se le dice al participante) | HU relacionada |
|---|---|---|---|
| T1 | Administrador | "Entra al sistema con tu cuenta." | HU-01 |
| T2 | Administrador | "Llegó una factura de un distribuidor (se entrega una foto). Regístrala para que el inventario quede al día." | HU-09, HU-10 |
| T3 | Administrador | "Quieres saber qué insumos te conviene comprar ya. Encuéntralos." | HU-05, HU-23 |
| T4 | Administrador | "Recibiste 5.000 gr de harina. Deja el inventario actualizado." | HU-06 |
| T5 | Administrador | "Tienes la receta de un pan nuevo en un Excel. Agrégala al sistema y define a cuánto la vendes." | HU-13, HU-15 |
| T6 | Administrador | "¿Cuál producto te deja más ganancia y cuál se vende más?" | HU-15, HU-17 |
| T7 | Administrador | "Crea una cuenta para un nuevo empleado." | HU-02 |
| T8 | Producción | "Entra con tu cuenta y revisa si alcanza la mantequilla para mañana." | HU-08 |
| T9 | Producción | "Intenta ver cuánto se ha vendido este mes." (se espera que no pueda y que el mensaje sea claro) | RNF Roles |

**Hipótesis**

| # | Hipótesis (basada en el diseño y supuestos previos) |
|---|---|
| H1 | El personal de producción encuentra el estado de un insumo en menos de 30 segundos gracias a los colores verde, naranja y rojo. |
| H2 | El administrador completa el registro de una venta desde la foto de la factura en menos de 2 minutos, más rápido que su proceso actual en Excel. |
| H3 | Al menos 4 de cada 5 participantes entienden sin explicación qué significa "Medio" en las alertas de inventario. |
| H4 | La importación de recetas desde Excel se completa sin ayuda, porque el sistema muestra lo que leyó antes de guardar. |
| H5 | El empleado entiende por qué no puede ver las ventas (el mensaje de acceso denegado es claro y no lo frustra). |

**Preguntas de investigación**

Cada pregunta está alineada con una o más tareas.

| # | Pregunta | Tareas |
|---|---|---|
| P1 | ¿Se encuentra rápido el inventario y se interpretan bien los colores de alerta? | T3, T8 |
| P2 | ¿Se entiende que la lectura de la factura es una sugerencia que hay que revisar antes de confirmar? | T2 |
| P3 | ¿El flujo de crear una receta desde Excel es claro, incluido el campo de unidad de medida y el precio de venta? | T5 |
| P4 | ¿La navegación lateral permite llegar a cada función sin ayuda? | T1 a T9 |
| P5 | ¿Los mensajes de error y de permisos son comprensibles? | T7, T9 |

**Criterios de evaluación (medibles)**

| Criterio | Cómo se mide | Meta |
|---|---|---|
| Tasa de éxito | Porcentaje de tareas completadas sin ayuda del moderador | 80% o más por tarea |
| Tiempo en la tarea | Segundos desde que se lee la tarea hasta que se completa | T3 y T8 menos de 30 s; T2 menos de 120 s |
| Errores | Número de clics o acciones equivocadas por tarea | 2 o menos por tarea |
| Satisfacción | Cuestionario SUS (10 preguntas) al final de la sesión | Puntaje de 68 o más |
| Percepción de utilidad | Pregunta final: "¿preferirías esto a tu Excel actual?" (sí/no y por qué) | 80% responde sí |

**Registro de resultados (se llena en el Sprint 3)**

| Participante | Perfil | Tarea | Éxito (sí/no) | Tiempo (s) | Errores | Observaciones |
|---|---|---|---|---|---|---|
|Maurcio Acosta | Administrador | “Entra al sistema con tu cuenta.” | sí | 10 | 0 | El Administrador entro sin problema a su perfil. |
|Maurcio Acosta | Administrador | “Entra al sistema con tu cuenta.” | sí | 10 | 0 | El Administrador entro sin problema a su perfil. |
|Maurcio Acosta | Administrador | “Entra al sistema con tu cuenta.” | sí | 10 | 0 | El Administrador entro sin problema a su perfil. |
|Maurcio Acosta | Administrador | “Entra al sistema con tu cuenta.” | sí | 10 | 0 | El Administrador entro sin problema a su perfil. |

**Qué se hace con los resultados**

Los problemas encontrados se registran como issues en GitHub Projects, con severidad (bloqueante, mayor o menor), y se priorizan en el Backlog del Sprint 3 junto con Mauricio.



COMPLETAR: participantes, fecha, tabla de registro (participante, perfil, tarea, éxito, tiempo, errores, observaciones), puntaje SUS, verificación de hipótesis, análisis, conclusiones, ajustes aplicados y ajustes planeados para el Sprint 4.

**Ajustes ya aplicados en este sprint a partir de las pruebas iniciales del 21/10/2026:**

| Hallazgo (21/10/2026) | Ajuste aplicado | Dónde |
|---|---|---|
| Sugirieron aumentar el tamaño de la letra | Letra base de 16 px a 17 px: crecen textos, botones y espacios de forma pareja | `frontend/src/index.css` |
| A un usuario nuevo le costó encontrar "Insumos" en el menú | Íconos en todas las opciones del menú y nombre más claro: "Inventario de insumos" | `Layout.jsx` |
| Pidieron poder archivar o eliminar notificaciones de la IA | Botón "Ya lo revisé, descartar" en cada recomendación, con opción de verlas de nuevo | `IA.jsx` |
| La foto de una factura de D1 no se leyó | Mensaje que aclara que el lector está pensado para las facturas de La Amassadera y que siempre hay que revisar | `Ventas.jsx` |
| (Hipótesis H3 del protocolo: entender "Medio") | Leyenda de colores debajo de la tabla de inventario | `Inventario.jsx` |

## Manual de Usuario

Ver la página **[Manual de Usuario](Manual-de-Usuario)**. También está en PDF dentro de la aplicación (menú lateral → "Manual de usuario"), para entregárselo a Mauricio.

## Despliegue

Ver la página **[Despliegue](Despliegue)**: arquitectura, variables de entorno, paso a paso en Render y Vercel, verificación, rollback y limitaciones del plan gratuito.

**Link de la aplicación:** PENDIENTE: pegar el link de Vercel

## Caso de Negocio — Versión final

Las secciones 1 a 3 (Sprint 1) y 4 a 5 (Sprint 2) se mantienen. En esta versión se agrega la **Sección 6. Viabilidad del Proyecto** y la **Conclusión**.

> Todos los valores en pesos colombianos (COP) son estimaciones del equipo con supuestos explícitos. Los presupuestos del Caso de Negocio v2 siguen pendientes de validar con Mauricio (acuerdo de la Review del Sprint 2), así que los beneficios de abajo también deben confirmarse con él.

**Sección 6. Viabilidad del Proyecto**

**6.1 Viabilidad técnica**

| Pregunta | Evidencia | ¿Viable? |
|---|---|---|
| ¿La solución funciona? | Las 25 historias del backlog están implementadas y probadas: 53 pruebas automáticas de backend y 3 E2E pasando, 90 % de cobertura. | Sí |
| ¿Se puede operar en la nube? | Desplegada en Render (backend + PostgreSQL) y Vercel (frontend) con despliegue automático; probada contra PostgreSQL real. Ver página Despliegue. | Sí |
| ¿Se puede mantener? | Código con estándar de nombres y análisis estático (ruff, oxlint), CI que bloquea cambios con errores, rama `main` protegida, infraestructura como código (`render.yaml`). | Sí |
| ¿Depende de algo frágil? | La IA es opcional: si la API de Claude falla, no hay key o no hay saldo, el sistema usa reglas locales y nunca se cae (riesgo R3 contenido). | Sí, con respaldo |
| ¿Es segura? | Contraseñas con hash, tokens con expiración, roles validados en el backend, HTTPS, secretos solo en variables de entorno, CORS restringido; a la IA no se le envían nombres de distribuidores (riesgo R8). | Sí |
| ¿Puede crecer? | Backend sin estado (JWT): se escala subiendo de plan sin tocar código. La base cambia con `DATABASE_URL`. | Sí |

**Limitación técnica reconocida:** el plan gratuito apaga el backend tras 15 minutos sin uso y la base gratuita vence a los 30 días. Para la operación real se presupuestó un plan pago (ver 6.3). También se agregó a la mitigación de R2 un respaldo con `pg_dump`.

**6.2 Viabilidad operativa**

| Pregunta | Evidencia | ¿Viable? |
|---|---|---|
| ¿Los usuarios lo pueden usar sin ayuda? | Pruebas iniciales (21/10/2026): 3 de 4 tareas sin ayuda y satisfacción 5/5; los hallazgos ya se corrigieron. Resultados formales: ver sección de Pruebas de Usabilidad. | Sí |
| ¿Se ajusta al proceso real del negocio? | Está construido sobre el flujo de una panadería de canal cerrado: compra de insumos → receta → venta a distribuidor → factura. Usa las fichas técnicas y los insumos reales que entregó Mauricio. | Sí |
| ¿Requiere infraestructura que el negocio no tiene? | No. Funciona en el navegador de un celular o computador, sin instalar nada. | Sí |
| ¿Cada persona ve solo lo que necesita? | Dos roles: el administrador ve todo; el personal de producción solo consulta el inventario (riesgo R6: interfaz mínima para quien más rechaza el cambio). | Sí |
| ¿Hay material de apoyo? | Manual de usuario con capturas para cada rol, accesible desde la propia app, y sección de problemas comunes. | Sí |
| ¿Qué pasa si el sistema no está disponible? | Mauricio puede seguir con su Excel mientras tanto (mitigación de R1) y los datos quedan en la base cuando vuelve. | Sí |

**Riesgo operativo principal:** la adopción del personal de producción (R6). Se mitiga con la interfaz de solo consulta, el manual y una capacitación corta en la entrega.

**6.3 Análisis costo-beneficio**

**Costos** (del Caso de Negocio v2):

| Concepto | Valor |
|---|---|
| Presupuesto pre-operación total (incluye personal y equipos a valor de referencia) | $26.110.000 |
| Del cual es **dinero que efectivamente sale** (dominio, hosting de pruebas, créditos de IA, transporte, registro de software, material de demostración) | $1.110.000 |
| Del cual es **costo de oportunidad** (2 desarrolladores estudiantes que no cobran + portátiles que ya existían) | $25.000.000 |
| Operación mensual, escenario de producción estable (costos fijos $315.000 + variables de 10 distribuidores y 200 facturas leídas por IA $70.000) | $385.000/mes |
| Operación mensual, escenario actual en planes gratuitos (solo IA y soporte) | aprox. $200.000/mes |

**Beneficios mensuales estimados** (supuestos a validar con Mauricio):

| Beneficio | Supuesto | Valor mensual |
|---|---|---|
| Tiempo administrativo ahorrado | Hoy dedica unas 8 h/semana a actualizar los Excel de inventario, ventas y costeo; con el sistema bajan a unas 3 h (el inventario se descuenta solo, las facturas y los análisis salen solos). Son 5 h/semana ≈ 20 h/mes, valoradas a $20.000/h. | $400.000 |
| Menos desperdicio de insumos | Compras de insumos de unos $3.000.000/mes; con alertas, recetas sugeridas según el inventario y control de compras se evita un 3 % de compras de más o insumos vencidos. | $90.000 |
| Pedidos que no se pierden por falta de insumo | El Acta del 5/08/2026 registra que "en ocasiones se agotan ciertos insumos". Supuesto: evitar 2 pedidos perdidos al mes de 30 unidades, con ganancia de unos $400 por unidad. | $24.000 |
| **Total beneficio estimado** | | **$514.000/mes** |

Hay además beneficios que no se cuantifican aquí: precios fijados con el margen real de cada producto (antes no se conocía), ideas para recuperar distribuidores que están pidiendo menos y facturas sin digitar a mano.

**Resultado:**

| Escenario | Beneficio neto mensual | Recuperación del dinero que sale en pre-operación ($1.110.000) |
|---|---|---|
| Producción estable (planes pagos) | $514.000 − $385.000 = **$129.000/mes** | ≈ **9 meses** |
| Actual (planes gratuitos) | $514.000 − $200.000 = **$314.000/mes** | ≈ **4 meses** |
| Escenario pesimista (la mitad del beneficio: $257.000) con planes pagos | **−$128.000/mes** | No se recupera |

**Lectura honesta del análisis:**

- Si se contara el desarrollo a precio de mercado ($26.110.000), un solo negocio no lo recupera en un plazo razonable (más de 15 años). El proyecto es viable porque el desarrollo es académico y no lo paga el cliente; lo que paga La Amassadera es la operación.
- El resultado depende sobre todo del **tiempo ahorrado**: si el ahorro real de Mauricio es menor a unas 14 horas al mes, en el escenario de planes pagos el sistema cuesta más de lo que ahorra. Por eso la primera acción recomendada es **medir con Mauricio** sus horas reales de administración antes y después de un mes de uso.
- La palanca más barata es el **costo de operación**: mientras el volumen sea bajo, los planes gratuitos (más un respaldo periódico de la base) dejan un beneficio neto positivo incluso con la mitad del beneficio estimado ($257.000 − $200.000 = $57.000/mes).
- Como producto comercial para otras panaderías de canal cerrado (segmento de la Sección 2), el costo de desarrollo se reparte entre varios clientes y la operación por cliente baja, porque el hosting es compartido.

**Conclusión del Caso de Negocio**

El proyecto **es viable técnica y operativamente**. La aplicación está terminada, probada, desplegada en una nube pública y documentada para sus dos tipos de usuario. Además está construida sobre el proceso real de La Amassadera, lo que reduce el riesgo de que el equipo vuelva a Excel.

**Económicamente es viable para La Amassadera con condiciones.** Con los supuestos de este análisis, el sistema ahorra más de lo que cuesta operarlo ($129.000 a $314.000 al mes de beneficio neto, según el plan de hosting) y el dinero de pre-operación se recupera en 4 a 9 meses. El beneficio depende sobre todo del tiempo administrativo que Mauricio deje de gastar, así que recomendamos:

1. **Operar en los planes gratuitos** mientras el volumen sea bajo, con respaldo periódico de la base, y pasar a planes pagos solo cuando el uso diario lo justifique.
2. **Medir el beneficio real** durante el primer mes (horas de administración, pedidos perdidos por falta de insumo, compras de más) y actualizar este análisis con esos datos.
3. **Validar con Mauricio** los presupuestos de la v2 y los supuestos de beneficio (acuerdo pendiente de la Review del Sprint 2).

Esto es coherente con la misión y visión del negocio (Sección 1): las decisiones de compra, producción y precio pasan a basarse en datos del propio negocio y no en la memoria del dueño, con un costo que un negocio pequeño puede asumir.

## Ceremonias del Equipo y Acuerdos con el Cliente — Sprint 3

| Tipo de ceremonia | Fecha | Participantes | Resumen / temas tratados | Evidencia |
|---|---|---|---|---|
| Sprint Planning | COMPLETAR | Valentina Zapata, Jerónimo Ramírez, Mauricio Acosta Zapata | Sprint goal; se priorizaron HU-07, HU-12, HU-18, HU-22, la activación de la IA para facturas, las pruebas de usabilidad formales, el manual y el despliegue. | COMPLETAR |
| Seguimiento / Daily | COMPLETAR | Valentina Zapata, Jerónimo Ramírez | Avance de las historias; se encontró que el `.env` no se cargaba (causa de que la IA no funcionara); se agregó la edición del precio de venta al escribir el manual. | COMPLETAR |
| Pruebas de usabilidad | COMPLETAR | Jerónimo Ramírez + participantes | Ver sección de Pruebas de Usabilidad. | COMPLETAR |
| Sprint Review con el cliente (pitch) | COMPLETAR | Equipo + Mauricio Acosta Zapata | Sprint goal, avances, deudas, demo de la app desplegada y entrega del manual. | COMPLETAR |
| Retrospectiva | COMPLETAR | Valentina Zapata, Jerónimo Ramírez | COMPLETAR | COMPLETAR |

**Acuerdos pendientes de sprints anteriores:**

| Acuerdo | Responsable | Estado |
|---|---|---|
| Revisar y activar la API key de Claude para la lectura de facturas (Review Sprint 2) | Valentina Zapata | Cumplido: corregida la carga del `.env`; la key se configura en Render |
| Validar los presupuestos del Caso de Negocio v2 | Mauricio Acosta / equipo | COMPLETAR |
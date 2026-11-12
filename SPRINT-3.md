## Backlog Sprint 3 (cerrado)

**Sprint goal:** cerrar el producto para entregárselo a Mauricio: completar las 4 historias que quedaban (compras por proveedor, factura básica, comparación de periodos e ideas de marketing), pulir la interfaz con lo que salió de las pruebas de usabilidad y dejar la aplicación desplegada en la nube con su manual de usuario.

| HU | Historia | Responsable | Estimación | Estado |
|---|---|---|---|---|
| HU-07 | Ver compras por proveedor | Valentina Zapata (backend) / Jerónimo Ramírez (frontend) | 3 puntos | Completada |
| HU-12 | Generar factura básica | Valentina Zapata / Jerónimo Ramírez | 5 puntos | Completada |
| HU-18 | Comparar periodos de venta | Valentina Zapata / Jerónimo Ramírez | 3 puntos | Completada |
| HU-22 | Sugerir ideas de marketing | Valentina Zapata / Jerónimo Ramírez | 5 puntos | Completada |
| Compromiso Review S1/S2 | Lectura automática de facturas con la API de IA | Valentina Zapata | 2 puntos | Completada (desactivada por decisión del cliente) |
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

**Compromiso: lectura de facturas con IA (decisión del cliente)**
En las Reviews de los Sprints 1 y 2 Mauricio pidió revisar la lectura automática de facturas. Encontramos por qué nunca funcionaba (el backend no leía el archivo `.env`) y lo corregimos, con pruebas que simulan la respuesta de la IA. Sin embargo, en la Sprint Review del 9 de noviembre de 2026 **Mauricio decidió dejar el registro de facturas solo de forma manual, sin la API key de IA**. La aplicación desplegada funciona así: las ventas se registran a mano (el recuadro de "subir foto" queda escondido) y las recomendaciones e ideas de marketing se calculan con las reglas del sistema. Si más adelante se quiere activar, basta con configurar `ANTHROPIC_API_KEY` en Render y `VITE_LECTURA_FACTURAS=ia` en Vercel, sin cambiar código.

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

**Registro de resultados**

| Participante | Perfil | Tarea | Éxito (sí/no) | Tiempo (s) | Errores | Observaciones |
|---|---|---|---|---|---|---|
| Mauricio Acosta | Administrador | T1. "Entra al sistema con tu cuenta." | Sí | 10 | 0 | El Administrador entró sin problema a su perfil. |
| Mauricio Acosta | Administrador | T2. "Llegó una factura de un distribuidor (se entrega una foto). Regístrala para que el inventario quede al día." | Sí | 70 | 0 | La funcionalidad fue muy clara y fácil de entender; completó la tarea sin problemas. |
| Mauricio Acosta | Administrador | T3. "Quieres saber qué insumos te conviene comprar ya. Encuéntralos." | Sí | 7 | 1 | Al principio entró a un menú que no era, pero una vez encontrado lo hizo perfectamente. |
| Mauricio Acosta | Administrador | T4. "Recibiste 5.000 gr de harina. Deja el inventario actualizado." | Sí | 20 | 0 | Pudo añadir la cantidad total llegada al negocio sin inconvenientes. |
| Mauricio Acosta | Administrador | T5. "Tienes la receta de un pan nuevo en un Excel. Agrégala al sistema y define a cuánto la vendes." | Sí | 23 | 0 | Pudo agregar el Excel sin problemas, ya que la aplicación indica muy claro el apartado donde se realiza la tarea. |
| Mauricio Acosta | Administrador | T6. "¿Cuál producto te deja más ganancia y cuál se vende más?" | Sí | 5 | 0 | La página es muy clara con la información suministrada; observar ganancias y ventas es muy fácil. |
| Mauricio Acosta | Administrador | T7. "Crea una cuenta para un nuevo empleado." | Sí | 62 | 0 | Creó la cuenta sin problemas; el tiempo es largo únicamente por la información que se pide. |
| Valentina Arango | Personal de producción | T8. "Entra con tu cuenta y revisa si alcanza la mantequilla para mañana." | Sí | 20 | 1 | El único error fue que digitó mal su usuario; una vez iniciada la sesión completó la tarea con éxito. |
| Felipe Acosta | Personal de producción | T9. "Intenta ver cuánto se ha vendido este mes." (se espera que no pueda y que el mensaje sea claro) | Sí | 7 | 0 | Inició sesión sin problemas y no pudo ver las ventas; el sistema le indicó que no tenía acceso, por lo que la tarea fue un éxito. |

**Cuestionario SUS**

Escala de respuesta: 1 = totalmente en desacuerdo, 5 = totalmente de acuerdo.

| # | Afirmación | Tipo | Cálculo |
|---|---|---|---|
| 1 | Creo que me gustaría usar este sistema con frecuencia. | Positiva | Respuesta − 1 |
| 2 | Encontré el sistema innecesariamente complejo. | Negativa | 5 − Respuesta |
| 3 | Pensé que el sistema era fácil de usar. | Positiva | Respuesta − 1 |
| 4 | Creo que necesitaría el apoyo de una persona técnica para poder usar este sistema. | Negativa | 5 − Respuesta |
| 5 | Encontré que las diversas funciones del sistema estaban bien integradas. | Positiva | Respuesta − 1 |
| 6 | Pensé que había demasiada inconsistencia en este sistema. | Negativa | 5 − Respuesta |
| 7 | Imagino que la mayoría de las personas aprenderían a usar este sistema muy rápidamente. | Positiva | Respuesta − 1 |
| 8 | Encontré el sistema muy incómodo de usar. | Negativa | 5 − Respuesta |
| 9 | Me sentí muy seguro/a usando el sistema. | Positiva | Respuesta − 1 |
| 10 | Necesité aprender muchas cosas antes de poder manejar el sistema. | Negativa | 5 − Respuesta |

**Puntaje final:** se suman los 10 valores calculados y se multiplica por 2,5 (resultado de 0 a 100). Meta del protocolo: 68 o más.

**Puntaje SUS**

| Participante | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | Puntaje SUS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mauricio Acosta | 5 | 1 | 4 | 1 | 5 | 2 | 5 | 1 | 5 | 1 | 95,0 |
| Valentina Arango | 5 | 1 | 3 | 2 | 5 | 1 | 5 | 1 | 4 | 1 | 90,0 |
| Felipe Acosta | 5 | 1 | 5 | 1 | 4 | 1 | 5 | 1 | 5 | 1 | 97,5 |
| **Promedio** | 5,00 | 1,00 | 4,00 | 1,33 | 4,67 | 1,33 | 5,00 | 1,00 | 4,67 | 1,00 | **94,2** |

**Percepción de utilidad**

Pregunta final: "¿Preferirías esto a tu Excel actual?" (sí/no y por qué)

| Participante | Perfil | ¿Lo prefiere a Excel? | Por qué |
|---|---|---|---|
| Mauricio Acosta | Administrador | Sí | Automatiza muchas tareas y le deja más tiempo para enfocarse en otras cosas del negocio, en vez de manejar Excel sumamente complejos. |
| Valentina Arango | Personal de producción | Sí | Es muy fácil de usar y la información es muy clara; con los Excel se confundía y le resultaba tedioso leerlos. |
| Felipe Acosta | Personal de producción | Sí | La información es muy clara y entendible; los Excel pueden dificultar la agilidad en las tareas más básicas y llegar a ser un caos. |
| **Resultado** | | **3 de 3 (100%)** | |


**Resumen de métricas**

| Criterio | Meta | Resultado | ¿Se cumple? |
|---|---|---|---|
| Tasa de éxito | 80% o más por tarea | 100% (9 de 9 tareas completadas sin ayuda del moderador) | Sí |
| Tiempo en la tarea | T3 y T8 < 30 s; T2 < 120 s | T3: 7 s · T8: 20 s · T2: 45 s | Sí |
| Errores | 2 o menos por tarea | Máximo 1 error por tarea (2 errores en total) | Sí |
| Satisfacción (SUS) | 68 o más |  94,2 (mínimo individual: 90,0) | Sí |
| Percepción de utilidad | 80% responde "sí" | 3 de 3 (100%) | Sí |

Tiempos del administrador: promedio de 25 s en las 7 tareas (rango de 5 a 62 s). Tiempos del personal de producción: 20 s y 7 s.

**Verificación de hipótesis**

| # | Hipótesis | Resultado | Veredicto |
|---|---|---|---|
| H1 | El personal de producción encuentra el estado de un insumo en menos de 30 segundos gracias a los colores verde, naranja y rojo. | Valentina revisó la mantequilla en 20 s (incluido el inicio de sesión), por debajo de los 30 s. |  Se cumple |
| H2 | El administrador completa el registro de una venta desde la foto de la factura en menos de 2 minutos, más rápido que su proceso actual en Excel. | T2 se completó en 70 s, por debajo de 120 s.  | tiempo cumplido |
| H3 | Al menos 4 de cada 5 participantes entienden sin explicación qué significa "Medio" en las alertas de inventario. | Si todos los participantes entendieron bien que quiere decir. | Se cumple |
| H4 | La importación de recetas desde Excel se completa sin ayuda, porque el sistema muestra lo que leyó antes de guardar. | T5 se completó en 23 s, sin errores y sin ayuda. |  Se cumple |
| H5 | El empleado entiende por qué no puede ver las ventas (el mensaje de acceso denegado es claro y no lo frustra). | Felipe no pudo ver las ventas y el sistema le indicó que no tenía acceso; la tarea se marcó como exitosa. No se registró ninguna forma frustración ya que entiende la razones del porque. |  Se cumple |

**Respuesta a las preguntas de investigación**

| # | Pregunta | Respuesta según los resultados |
|---|---|---|
| P1 | ¿Se encuentra rápido el inventario y se interpretan bien los colores de alerta? | Sí en rapidez (T3: 7 s, T8: 20 s). La interpretación de los colores no se verificó de forma directa. |
| P2 | ¿Se entiende que la lectura de la factura es una sugerencia que hay que revisar antes de confirmar? | La tarea se completó sin errores en 45 s y la funcionalidad se percibió como clara. No se preguntó explícitamente si entendió que debía revisar la lectura. |
| P3 | ¿El flujo de crear una receta desde Excel es claro, incluido el campo de unidad de medida y el precio de venta? | Sí. T5 se completó sin errores y el apartado se identificó fácilmente. |
| P4 | ¿La navegación lateral permite llegar a cada función sin ayuda? | En general sí: 8 de 9 tareas sin errores de navegación. La excepción fue T3, donde el administrador entró primero a un menú equivocado. |
| P5 | ¿Los mensajes de error y de permisos son comprensibles? | Sí. El mensaje de acceso denegado en T9 fue entendido. |

**Análisis de resultados**

Las pruebas de usabilidad mostraron que el sistema permite a sus usuarios finales realizar las tareas principales sin ayuda y con muy pocas dificultades. Las 9 tareas se completaron sin intervención del moderador, lo que da una tasa de éxito del 100% frente a la meta del 80%. Esto incluye las siete tareas del administrador, la consulta de inventario del personal de producción y la verificación de que un empleado no puede ver las ventas, donde el sistema bloqueó el acceso y comunicó el motivo de forma clara.

En cuanto a los tiempos, todas las tareas con meta definida la cumplieron con holgura. Encontrar los insumos que conviene comprar (T3) tomó 7 segundos y revisar el inventario de mantequilla (T8) tomó 20 segundos, ambas por debajo de la meta de 30 segundos. Registrar una factura a partir de una foto (T2) tomó 45 segundos, muy por debajo de los 120 segundos esperados. El administrador promedió 25 segundos por tarea, con un rango de 5 a 62 segundos. La tarea más lenta fue la creación de una cuenta de empleado (T7), pero el tiempo se explica por la cantidad de información que solicita el formulario y no por dificultades de uso.

Los errores fueron mínimos. Solo se registraron dos en total, ambos menores y corregidos por los propios participantes: el administrador entró primero a un menú equivocado al buscar qué insumos comprar, y Valentina digitó mal su usuario al iniciar sesión. Ninguno se acercó al límite de dos errores por tarea. Por eso no se encontraron problemas bloqueantes ni mayores, y los hallazgos se consideran de severidad menor.

La satisfacción fue muy alta. El puntaje SUS promedio fue de 94,2 (95,0 para Mauricio, 90,0 para Valentina y 97,5 para Felipe), muy por encima de la meta de 68 y dentro del rango que se considera excelente. Las respuestas siguen el patrón esperado: valoraciones altas en las afirmaciones positivas y bajas en las negativas, lo que indica que los participantes entendieron bien la escala. Las afirmaciones con menor valoración fueron la facilidad de uso (promedio de 4,0) y la seguridad al usar el sistema (promedio de 4,67), aunque ambas siguen siendo altas.

La percepción de utilidad también superó la meta. Los tres participantes, es decir el 100%, prefieren el sistema frente a Excel. Sus razones coinciden en dos ideas: la automatización de tareas, que libera tiempo al administrador para enfocarse en otras partes del negocio, y la claridad de la información, que facilita el trabajo del personal de producción, quienes describieron los archivos de Excel como confusos, tediosos y propensos al desorden. Este resultado es relevante frente al riesgo R6, porque el personal de producción era el perfil con mayor probabilidad de rechazar el cambio y respondió de forma favorable.

Respecto a las hipótesis, H1, H4 y H5 se cumplen. El personal de producción encontró el estado de un insumo en menos de 30 segundos, la importación de recetas desde Excel se completó en 23 segundos sin errores ni ayuda, y el empleado entendió el motivo del bloqueo de ventas sin mostrar frustración. H2 se cumple en cuanto al tiempo, ya que el registro de la factura tomó 45 segundos, aunque no se midió el tiempo del proceso actual en Excel y por eso la comparación no pudo hacerse de forma cuantitativa. H3 se reporta como cumplida según lo observado en las sesiones, ya que los participantes entendieron el significado del estado “Medio”.

Frente a las preguntas de investigación, las funciones principales (registro de facturas, importación de recetas, consulta de inventario y consulta de ganancias) fueron comprendidas sin ayuda, la navegación lateral permitió llegar a casi todas las funciones sin errores, con la única excepción de T3, y los mensajes de permisos fueron comprensibles. La interpretación de los colores de alerta no se verificó de forma directa, por lo que solo se puede afirmar que el inventario se encontró con rapidez.

**Conclusiones**

El sistema cumple los cinco criterios de evaluación definidos en el protocolo: éxito, tiempo, errores, satisfacción y percepción de utilidad. Los usuarios finales completaron sus tareas principales sin ayuda, con rapidez y con solo dos errores menores en total, y calificaron el sistema con un SUS de 94,2. No se encontraron problemas bloqueantes ni mayores; los hallazgos menores se relacionan con la ubicación de la función de compras (T3), la digitación del usuario al iniciar sesión (T8) y la extensión del formulario de empleados (T7). El control de roles funciona correctamente, y los tres participantes prefieren el sistema frente a Excel, lo que reduce el riesgo de rechazo al cambio. En conjunto, los resultados validan de forma inicial que el sistema es usable y útil para su público objetivo.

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

**Link de la aplicación:** https://la-amassadera.vercel.app

## Caso de Negocio — Versión final

Las secciones 1 a 3 (Sprint 1) y 4 a 5 (Sprint 2) se mantienen. En esta versión se agrega la **Sección 6. Viabilidad del Proyecto** y la **Conclusión**.

> Todos los valores en pesos colombianos (COP) son estimaciones del equipo con supuestos explícitos. Por decisión del cliente en la Review del 9/11/2026, la lectura de facturas con IA queda desactivada, así que **se eliminan los costos de API de IA** de la operación.

### Sección 6. Viabilidad del Proyecto

#### 6.1 Viabilidad técnica

| Pregunta | Evidencia | ¿Viable? |
|---|---|---|
| ¿La solución funciona? | Las 25 historias del backlog están implementadas y probadas: 53 pruebas automáticas de backend y 3 E2E pasando, 90 % de cobertura. | Sí |
| ¿Se puede operar en la nube? | Desplegada en Render (backend + PostgreSQL) y Vercel (frontend) con despliegue automático: https://la-amassadera.vercel.app. Ver página Despliegue. | Sí |
| ¿Se puede mantener? | Código con estándar de nombres y análisis estático (ruff, oxlint), CI que bloquea cambios con errores, rama `main` protegida, infraestructura como código (`render.yaml`). | Sí |
| ¿Depende de servicios externos frágiles? | No. Con la decisión de dejar las facturas manuales, la app no depende de la API de IA: las recomendaciones se calculan con reglas propias (riesgo R3 eliminado). | Sí |
| ¿Es segura? | Contraseñas con hash, tokens con expiración, roles validados en el backend, HTTPS, secretos solo en variables de entorno y CORS restringido al dominio de la app. | Sí |
| ¿Puede crecer? | Backend sin estado (JWT): se escala subiendo de plan sin tocar código. La base cambia con `DATABASE_URL`. | Sí |

**Limitación técnica reconocida:** el plan gratuito apaga el backend tras 15 minutos sin uso y la base gratuita vence a los 30 días. Para la operación real se presupuestó un plan pago (ver 6.3) y un respaldo con `pg_dump` (riesgo R2).

#### 6.2 Viabilidad operativa

| Pregunta | Evidencia | ¿Viable? |
|---|---|---|
| ¿Los usuarios lo pueden usar sin ayuda? | Pruebas de usabilidad del Sprint 3: 9 de 9 tareas completadas sin ayuda, solo 2 errores menores y SUS promedio de 94,2 (meta: 68). | Sí |
| ¿Lo prefieren a su forma actual de trabajar? | Los 3 participantes (administrador y personal de producción) prefieren el sistema frente a Excel. | Sí |
| ¿Se ajusta al proceso real del negocio? | Está construido sobre el flujo de una panadería de canal cerrado: compra de insumos → receta → venta a distribuidor → factura. Usa las fichas técnicas y los insumos reales que entregó Mauricio. | Sí |
| ¿Requiere infraestructura que el negocio no tiene? | No. Funciona en el navegador de un celular o computador, sin instalar nada. | Sí |
| ¿Cada persona ve solo lo que necesita? | Dos roles: el administrador ve todo; el personal de producción solo consulta el inventario. | Sí |
| ¿Hay material de apoyo? | Manual de usuario con capturas para cada rol, accesible desde la propia app. | Sí |

**Riesgo operativo principal:** la adopción del personal de producción (R6). Las pruebas de usabilidad lo reducen: los dos participantes de producción prefirieron el sistema frente a Excel.

#### 6.3 Análisis costo-beneficio

**Costos** (del Caso de Negocio v2, ajustados sin IA):

| Concepto | Valor |
|---|---|
| Presupuesto pre-operación total (incluye personal y equipos a valor de referencia) | $26.110.000 |
| Del cual es **dinero que efectivamente sale** (dominio, hosting de pruebas, créditos de IA usados en desarrollo, transporte, registro de software, material de demostración) | $1.110.000 |
| Del cual es **costo de oportunidad** (2 desarrolladores estudiantes que no cobran + portátiles que ya existían) | $25.000.000 |
| Operación mensual, producción estable (costos fijos $315.000 + 10 distribuidores × $3.000; sin consumo de IA) | $345.000/mes |
| Operación mensual, escenario actual en planes gratuitos (solo soporte y mantenimiento) | $160.000/mes |

**Beneficios mensuales estimados** (supuestos a validar con Mauricio):

| Beneficio | Supuesto | Valor mensual |
|---|---|---|
| Tiempo administrativo ahorrado | Hoy dedica unas 8 h/semana a actualizar los Excel de inventario, ventas y costeo; con el sistema bajan a unas 3 h (el inventario se descuenta solo y las facturas y análisis se generan solos). Son 5 h/semana ≈ 20 h/mes, valoradas a $20.000/h. | $400.000 |
| Menos desperdicio de insumos | Compras de insumos de unos $3.000.000/mes; con alertas, recetas sugeridas según el inventario y control de compras se evita un 3 % de compras de más o insumos vencidos. | $90.000 |
| Pedidos que no se pierden por falta de insumo | El Acta del 5/08/2026 registra que "en ocasiones se agotan ciertos insumos". Supuesto: evitar 2 pedidos perdidos al mes de 30 unidades, con ganancia de unos $400 por unidad. | $24.000 |
| **Total beneficio estimado** | | **$514.000/mes** |

Hay además beneficios que no se cuantifican aquí: precios fijados con el margen real de cada producto, ideas para recuperar distribuidores que están pidiendo menos y facturas sin digitar a mano.

**Resultado:**

| Escenario | Beneficio neto mensual | Recuperación del dinero que sale en pre-operación ($1.110.000) |
|---|---|---|
| Producción estable (planes pagos) | $514.000 − $345.000 = **$169.000/mes** | ≈ **7 meses** |
| Actual (planes gratuitos) | $514.000 − $160.000 = **$354.000/mes** | ≈ **3 meses** |
| Pesimista (la mitad del beneficio: $257.000) con planes pagos | **−$88.000/mes** | No se recupera |
| Pesimista con planes gratuitos | **$97.000/mes** | ≈ 11 meses |

**Lectura del análisis:**

- Si se contara el desarrollo a precio de mercado ($26.110.000), un solo negocio no lo recupera en un plazo razonable. El proyecto es viable porque el desarrollo es académico y no lo paga el cliente; lo que paga La Amassadera es la operación.
- Quitar la IA de las facturas **baja el costo de operación en $40.000 al mes** y elimina la dependencia de un servicio externo, sin afectar el beneficio principal, que es el tiempo ahorrado.
- El resultado depende sobre todo del **tiempo ahorrado**: si el ahorro real de Mauricio es menor a unas 12 horas al mes, con planes pagos el sistema cuesta más de lo que ahorra. Por eso se recomienda **medir con Mauricio** sus horas de administración antes y después de un mes de uso.
- Con planes gratuitos el beneficio neto es positivo incluso en el escenario pesimista.

### Conclusión del Caso de Negocio

El proyecto **es viable técnica y operativamente**. La aplicación está terminada, probada, desplegada en una nube pública y documentada para sus dos tipos de usuario, y las pruebas de usabilidad lo confirman: SUS de 94,2 y todos los participantes la prefieren frente a Excel.

**Económicamente es viable para La Amassadera con condiciones.** Con los supuestos de este análisis, el sistema ahorra más de lo que cuesta operarlo ($169.000 a $354.000 al mes de beneficio neto, según el plan de hosting) y el dinero de pre-operación se recupera en 3 a 7 meses. Recomendamos:

1. **Operar en los planes gratuitos** mientras el volumen sea bajo, con respaldo periódico de la base, y pasar a planes pagos antes de que venza la base gratuita si Mauricio la usará con datos reales.
2. **Medir el beneficio real** durante el primer mes (horas de administración, pedidos perdidos por falta de insumo, compras de más) y actualizar este análisis con esos datos.
3. **Mantener las facturas manuales**, como decidió el cliente, y reconsiderar la lectura con IA solo si el volumen de pedidos crece lo suficiente para justificar su costo.

Esto es coherente con la misión y visión del negocio (Sección 1): las decisiones de compra, producción y precio pasan a basarse en datos del propio negocio y no en la memoria del dueño, con un costo que un negocio pequeño puede asumir.

## Ceremonias del Equipo y Acuerdos con el Cliente — Sprint 3

| Tipo de ceremonia | Fecha | Participantes | Resumen / temas tratados | Evidencia |
|---|---|---|---|---|
| Sprint Planning | Finales de octubre de 2026, después de la entrega del Sprint 2 | Valentina Zapata, Jerónimo Ramírez | Reunión presencial. Sprint goal; se priorizaron HU-07, HU-12, HU-18, HU-22, la revisión de la IA para facturas, las pruebas de usabilidad formales, el manual y el despliegue. | Sin registro (reunión presencial) |
| Seguimiento | Octubre y noviembre de 2026, durante todo el sprint | Valentina Zapata, Jerónimo Ramírez | Comunicación constante del equipo. Avance de las historias; se encontró que el `.env` no se cargaba (causa de que la IA no funcionara); se agregó la edición del precio de venta al escribir el manual. | [Pull Request #30](https://github.com/Vzapataa4/P2_DELTA/pull/30) con el trabajo del sprint |
| Pruebas de usabilidad | 8/11/2026 | Jerónimo Ramírez, Mauricio Acosta, Valentina Arango, Felipe Acosta | Ejecución del protocolo (T1 a T9) con el administrador y el personal de producción. Ver sección de Pruebas de Usabilidad. | Resultados registrados en esta Wiki (ver historial de la página, 8/11/2026) |
| Sprint Review con el cliente (pitch) | 9/11/2026 | Valentina Zapata, Jerónimo Ramírez, Mauricio Acosta Zapata | Se presentó el sprint goal, las 4 historias nuevas, los ajustes de usabilidad y el manual. Mauricio aprobó el producto y decidió dejar el registro de facturas solo manual, sin la API de IA. | [Video de la reunión](https://youtu.be/AuLfnWxJw4Y) |
| Retrospectiva | 9/11/2026 | Valentina Zapata, Jerónimo Ramírez, Mauricio Acosta Zapata | Se hizo en la misma reunión, después de la Review. El equipo concluyó que el sprint salió bien: se completó el backlog, las pruebas de usabilidad dieron buenos resultados y el cliente aprobó el producto. Se acordó dejar las facturas solo manuales. | [Video de la reunión](https://youtu.be/AuLfnWxJw4Y) |

**Acuerdos con el cliente:**

| Acuerdo | Responsable | Estado |
|---|---|---|
| Revisar y activar la API key de Claude para la lectura de facturas (Review Sprint 2) | Valentina Zapata | Cerrado: se corrigió la carga de la key, pero el 9/11/2026 Mauricio decidió dejar las facturas solo manuales |
| Registro de facturas solo manual, sin IA (Review 9/11/2026) | Equipo | Cumplido: el recuadro de foto queda escondido en la app desplegada y el manual ya no lo incluye |
| Validar los presupuestos del Caso de Negocio v2 | Mauricio Acosta / equipo | Sin observaciones del cliente en la Review del 9/11/2026; se mantienen como estimación del equipo |
| Decidir si la app seguirá en uso después del semestre (la base gratuita de Render vence alrededor del 12/12/2026) | Mauricio Acosta / equipo | Pendiente |
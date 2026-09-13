
## CASO DE NEGOCIO

**La Amassadera Inteligente**

Primera versión (Sprint 1): secciones 1 a 3, según el "Esquema del Caso de Negocio" del curso. Las secciones de Finanzas y Riesgos (Sprint 2) y Viabilidad (Sprint 3) se desarrollarán en las siguientes entregas.

**Sección 1. Descripción del Negocio**

**Descripción del negocio**

La Amassadera es una panadería familiar de canal cerrado: no vende directamente al público, sino que produce pan y otros productos horneados para distribuidores (supermercados y tiendas) que luego los ofrecen al consumidor final. El negocio es liderado por Mauricio Acosta Zapata, quien concentra hoy la planeación de producción, la compra de insumos, y el seguimiento de ventas a sus distribuidores.

Actualmente, todo el control operativo —inventario de insumos, registro de ventas y costeo de cada receta— se lleva de forma manual en hojas de Excel independientes entre sí, sin ninguna herramienta que las integre o que apoye la toma de decisiones a partir de esos datos.

**Misión y Visión**

**Misión:** Producir pan de calidad de forma consistente y rentable para nuestros distribuidores, sustentando cada decisión de compra, producción y precio en información real del negocio, no solo en la experiencia y memoria del dueño.

**Visión:** Ser una panadería de canal cerrado que opera con la misma disciplina de datos que un negocio de mayor escala, usando tecnología para eliminar el desperdicio de insumos, conocer la rentabilidad real de cada producto, y anticipar decisiones de reabastecimiento y producción en lugar de reaccionar ante ellas.

**Coherencia con la solución propuesta:** La Amassadera Inteligente materializa directamente esta visión: centraliza inventario, ventas y costeo en un solo sistema, y añade un asistente de IA que apoya justamente las decisiones que hoy se toman de forma reactiva (cuándo reabastecer, qué producir, cómo impulsar ventas). No es una herramienta genérica de contabilidad — está construida alrededor del flujo real de una panadería de canal cerrado.

**Sección 2. Análisis del Mercado**

**Investigación de mercado**

Hoy, negocios como La Amassadera resuelven este problema de una de estas formas, sin que ninguna cubra completamente la necesidad:

- **Hojas de cálculo (Excel) manuales:** la alternativa más común en panaderías pequeñas y familiares. Requieren actualización constante, no ofrecen alertas ni predicción, y son propensas a errores humanos.

- **Software genérico de contabilidad e inventario** (ej. Alegra, Siigo, sistemas POS básicos): resuelven facturación y conteo de stock general, pero no conectan un insumo con la receta que lo consume ni con el costo real de producción, y no ofrecen recomendaciones de reabastecimiento basadas en consumo histórico.

- **Experiencia y memoria del dueño:** muchas decisiones de compra y producción se toman por intuición acumulada en años de operación, sin respaldo sistemático de datos.

Ninguna de estas alternativas conecta de forma automática receta → insumo → costo → venta, ni incorpora un asistente de IA que analice el consumo real del negocio.

**Segmentación del mercado**

El mercado objetivo son las **panaderías pequeñas y medianas de canal cerrado** en Colombia: negocios que no venden al consumidor final directamente, sino que producen para distribuidores (supermercados, tiendas, minimercados). Dentro de este segmento se identifican dos necesidades particulares:

- Negocios **familiares o de pocos empleados**, donde una sola persona (típicamente el dueño) concentra la gestión de inventario, ventas y costeo, y no cuenta con un equipo administrativo dedicado a esas tareas.

- Negocios que **ya tienen recetas estandarizadas** (fichas técnicas de producción), pero no las conectan con el control de inventario ni con el costeo real, perdiendo visibilidad de su rentabilidad por producto.

**Clientes objetivo**

El cliente objetivo es el **dueño o administrador** de una panadería de canal cerrado: la persona responsable de decidir qué comprar, qué producir y a quién vender. Este perfil de cliente:

- Dedica tiempo considerable a tareas administrativas manuales (actualizar Excel, calcular costos a mano) que le restan tiempo a la producción y a la relación con sus distribuidores.

- Prefiere herramientas simples y directamente aplicables a su operación diaria, sobre software genérico que requiere adaptar su proceso a la herramienta.

- Valora especialmente evitar el desperdicio de insumos y no quedarse sin materiales a mitad de producción — ambos problemas con impacto económico directo e inmediato en su negocio.

Un segundo perfil, secundario, es el **personal de producción**, que necesita consultar la disponibilidad de insumos sin necesitar acceso a la información financiera del negocio (ver HU-08 y la sección de Roles y permisos en RNF Ampliados).

**Sección 3. Producto o Servicio**

**Descripción del producto**

La Amassadera Inteligente es una aplicación web que integra tres funciones operativas del negocio —gestión de inventario, registro de ventas y costeo de recetas— en un solo sistema, y añade un módulo de inteligencia artificial que analiza el consumo histórico para recomendar reabastecimiento, sugerir recetas a producir, e identificar oportunidades básicas de marketing con los distribuidores.

El producto de software apoya directamente **la distribución de bienes** de La Amassadera: no vende ni gestiona el software como el producto final del negocio, sino que es la herramienta que sustenta y hace más eficiente la operación de producción y venta a distribuidores que ya existe.

**Propuesta de valor**

La propuesta de valor de La Amassadera Inteligente se conecta directamente con las épicas del backlog del producto:

| Atributo de la propuesta de valor | Épica relacionada | Historias de usuario |
|---|---|---|
| Control de acceso simple y diferenciado por rol | Autenticarse | HU-01, HU-02 |
| Visibilidad en tiempo real del inventario y alertas antes de quedarse sin insumos | Gestionar Inventario | HU-03, HU-04, HU-05 |
| Registro de ventas sin doble digitación: el inventario se actualiza solo | Registrar Ventas | HU-09, HU-10 |
| Conocimiento real del costo y la rentabilidad de cada producto | Costear Recetas | HU-13, HU-14 |
| Una sola vista del estado del negocio, sin cruzar hojas de Excel | Panel de Control | HU-16 |
| Decisiones de reabastecimiento y producción basadas en datos, no en memoria | Recomendaciones IA | HU-19, HU-20 |

Esta tabla es la misma narrativa que sustenta el Sprint 1: cada beneficio que se le promete al cliente en el caso de negocio corresponde a una historia de usuario ya construida y probada en el MVP, evitando que la propuesta de valor sea una promesa de marketing desconectada de lo que el producto realmente hace.

---

## CASOS DE PRUEBA

**Conexión HU → Criterio de Aceptación (CA) → Caso de Prueba**

Con mínimo un caso de "happy path" y un caso de flujo alterno por historia. Todos los casos automatizados están en `backend/tests/test_api.py` y se ejecutaron con `pytest` (25/25 pasando — ver captura/log de ejecución adjunto en el repositorio).

**HU-01 — Iniciar sesión**

**CA:** Dado un usuario registrado, cuando ingresa su correo y contraseña correctos, debe recibir un token de acceso y entrar al sistema; cuando la contraseña es incorrecta, debe recibir un error claro y no debe entrar.

| CP | Tipo | Caso de prueba (automatizado) | Resultado |
|---|---|---|---|
| CP-01.1 | Happy path | `test_hu01_login_exitoso_happy_path` | Pasó |
| CP-01.2 | Alterno | `test_hu01_login_credenciales_invalidas_alterno` | Pasó |

**HU-03 — Registrar insumos**

**CA:** Dado que un administrador quiere registrar un insumo nuevo, cuando envía nombre y cantidad válidos, el insumo debe quedar creado y visible en el inventario; cuando el insumo ya existe, no debe crear un duplicado.

| CP | Tipo | Caso de prueba (automatizado) | Resultado |
|---|---|---|---|
| CP-03.1 | Happy path | `test_hu03_registrar_insumo_happy_path` | Pasó |
| CP-03.2 | Alterno | `test_hu03_insumo_duplicado_alterno` (rechaza con 409) |  Pasó |

**HU-04 — Ver inventario actual**

**CA:** Dado un usuario autenticado, cuando consulta el inventario, debe ver todos los insumos con su cantidad actual; cuando no está autenticado, debe ser rechazado.

| CP | Tipo | Caso de prueba (automatizado) | Resultado |
|---|---|---|---|
| CP-04.1 | Happy path | `test_hu04_ver_inventario_happy_path` | Pasó |
| CP-04.2 | Alterno | `test_hu04_inventario_sin_autenticacion_alterno` (401 sin token) | Pasó |

**HU-05 — Alerta de insumo bajo**

**CA:** Dado un insumo cuya cantidad disponible es menor a su nivel mínimo, cuando se consulta el inventario, debe marcarse como "bajo"; cuando la cantidad es suficiente, no debe marcarse.

| CP | Tipo | Caso de prueba (automatizado) | Resultado |
|---|---|---|---|
| CP-05.1 | Happy path | `test_hu05_alerta_insumo_bajo_happy_path` | Pasó |
| CP-05.2 | Alterno | `test_hu05_insumo_con_stock_suficiente_no_genera_alerta_alterno` | Pasó |

**HU-09 — Registrar venta / pedido**

**CA:** Dado un administrador con una receta válida, cuando registra una venta con distribuidor, producto y cantidad, la venta debe quedar guardada; cuando el usuario tiene rol de empleado, la acción debe rechazarse.

| CP | Tipo | Caso de prueba (automatizado) | Resultado |
|---|---|---|---|
| CP-09.1 | Happy path | `test_hu09_hu10_registrar_venta_descuenta_insumo_happy_path` | Pasó |
| CP-09.2 | Alterno | `test_hu09_empleado_no_puede_registrar_venta_alterno` (403 por rol) | Pasó |

**HU-10 — Descuento automático de insumos**

**CA:** Dado que se registra una venta de N unidades de un producto, cuando se guarda la venta, cada insumo de la receta debe descontarse del inventario multiplicado por N; cuando no hay insumo suficiente, la venta no debe registrarse ni modificar el inventario.

| CP | Tipo | Caso de prueba (automatizado) | Resultado |
|---|---|---|---|
| CP-10.1 | Happy path | `test_hu09_hu10_registrar_venta_descuenta_insumo_happy_path` (verifica el delta exacto de insumo) | Pasó |
| CP-10.2 | Alterno | `test_hu10_venta_con_insumo_insuficiente_no_registra_alterno` | Pasó |

**HU-13 — Registrar receta**

**CA:** Dado un administrador, cuando registra una receta con al menos un insumo existente, la receta debe quedar creada; cuando referencia un insumo que no existe, debe rechazarse sin crear nada.

| CP | Tipo | Caso de prueba (automatizado) | Resultado |
|---|---|---|---|
| CP-13.1 | Happy path | `test_hu13_registrar_receta_happy_path` | Pasó |
| CP-13.2 | Alterno | `test_hu13_receta_con_insumo_inexistente_alterno` (400, no crea receta parcial) | Pasó |

**HU-14 — Calcular costo de receta**

**CA:** Dado que una receta tiene varios insumos con distintos costos unitarios, cuando se consulta la receta, el costo total debe ser exactamente la suma de (cantidad × costo unitario) de cada insumo.

| CP | Tipo | Caso de prueba | Resultado |
|---|---|---|---|
| CP-14.1 | Happy path | `test_hu14_costo_receta_coincide_con_suma_de_insumos_happy_path` (receta con 9 insumos distintos) | Pasó |
| CP-14.2 | Alterno | `test_hu13_receta_con_insumo_inexistente_alterno` — una receta con un insumo inválido no debe generar un costo calculado sobre datos inconsistentes (la operación se rechaza completa) | Pasó |

**HU-16 — Ver panel principal**

**CA:** Dado un administrador autenticado, cuando consulta el panel principal, debe recibir ventas de hoy, insumos en alerta y recetas registradas; cuando el usuario es empleado, debe rechazarse (información financiera reservada al administrador).

| CP | Tipo | Caso de prueba (automatizado) | Resultado |
|---|---|---|---|
| CP-16.1 | Happy path | `test_hu16_panel_principal_happy_path` | Pasó |
| CP-16.2 | Alterno | `test_hu16_panel_principal_requiere_admin_alterno` (403 para empleado) | Pasó |

**HU-19 — Analizar consumo histórico / HU-20 — Recomendar reabastecimiento**

**CA:** Dado uno o más insumos por debajo de su nivel mínimo, cuando se solicitan recomendaciones, el sistema debe devolver una sugerencia por cada insumo en alerta (por IA si está configurada, o por regla local si no); cuando ningún insumo está en alerta, no debe devolver recomendaciones.

| CP | Tipo | Caso de prueba (automatizado) | Resultado |
|---|---|---|---|
| CP-19.1 | Happy path | `test_hu19_hu20_recomendaciones_fallback_sin_api_key_happy_path` | Pasó |
| CP-19.2 | Alterno | `test_hu20_sin_insumos_bajos_no_hay_recomendaciones_alterno` (lista vacía si no hay alertas) | Pasó |

**Evidencia de ejecución**

```
$ python3 -m pytest tests/ -v
...
======================== 25 passed, 1 warning in ~2s =========================
```

25 de 25 casos de prueba automatizados pasaron (18 de las 11 historias originales + 7 de las mejoras del Acta de Compromiso del 5 de agosto de 2026, incluyendo el ajuste de precio de venta/ganancia real). No se encontraron errores ni comportamientos inesperados en esta ronda de ejecución; por lo tanto, no hay bugs reportados para el Sprint 1 al momento de esta entrega. Si en revisiones futuras algún caso falla, se debe crear un issue/bug en la herramienta de gestión de proyectos referenciando el CP que lo detectó, siguiendo la trazabilidad HU → CA → CP → bug.

**Mejoras del Acta de Compromiso (05/08/2026)**

Casos de prueba adicionales para las mejoras pedidas por Mauricio en la reunión de Sprint Planning: alertas de inventario en 3 niveles, panel diario, análisis por distribuidor, importar factura por foto e importar receta desde Excel.

**CA (alertas 3 niveles):** Dado un insumo, cuando su cantidad disponible es menor al nivel mínimo debe clasificarse "bajo" (rojo); cuando está entre el mínimo y 1.5 veces el mínimo debe ser "medio" (naranjado); cuando supera ese umbral debe ser "ok" (verde).

**CA (panel diario y análisis por distribuidor):** Dado un conjunto de ventas registradas, cuando se consulta el panel principal, las ventas deben venir agrupadas por día (no por mes) y debe incluirse, por cada distribuidor, el producto que más le vende y la ganancia total generada con él.

**CA (importar factura):** Dado que no hay una API de IA configurada, cuando se sube una foto de factura, el sistema no debe inventar productos: debe devolver la lista vacía y pedir llenado manual.

**CA (importar receta desde Excel):** Dado un Excel con columnas de insumo y cantidad, cuando se sube el archivo, el sistema debe devolver cada línea marcando si el insumo ya existe o no en el inventario, sin guardar nada todavía.

**CA (precio de venta y ganancia real):** Dado que una receta no tiene precio de venta definido, la ganancia debe ser $0 (el sistema no inventa un margen); cuando el dueño define un precio de venta, la venta debe cobrarse a ese precio (no al costo) y el panel debe reflejar una ganancia real, distinta de cero, por distribuidor.

| CP | Tipo | Caso de prueba (automatizado) | Resultado |
|---|---|---|---|
| CP-M.1 | Happy path | `test_hu05_alertas_tres_niveles_happy_path` | Pasó |
| CP-M.2 | Happy path | `test_hu16_dashboard_vista_diaria_y_por_distribuidor_happy_path` | Pasó |
| CP-M.3 | Happy path | `test_ventas_lote_registra_varias_lineas_happy_path` (varios productos de una misma factura) | Pasó |
| CP-M.4 | Alterno | `test_importar_factura_sin_api_key_pide_llenado_manual_alterno` (no inventa datos) | Pasó |
| CP-M.5 | Happy path | `test_importar_excel_receta_happy_path` | Pasó |
| CP-M.6 | Alterno | `test_receta_sin_precio_venta_ganancia_cero_happy_path` (sin precio, ganancia $0) | Pasó |
| CP-M.7 | Happy path | `test_receta_con_precio_venta_y_venta_genera_ganancia_real_happy_path` | Pasó |


## CALIDAD DEL SOFTWARE

**Estándar de nombramiento**

**Backend (Python):** se sigue [PEP 8](https://peps.python.org/pep-0008/), el estándar oficial del lenguaje — `snake_case` para funciones, variables y módulos; `PascalCase` para clases (modelos SQLAlchemy y esquemas Pydantic); constantes en `MAYUSCULAS_CON_GUION_BAJO` (ej. `DATABASE_URL`, `SECRET_KEY`).

**Frontend (React):** se sigue la convención estándar de la comunidad React — `PascalCase` para componentes y sus archivos (`Dashboard.jsx`, `Layout.jsx`), `camelCase` para funciones, variables y props.

Se eligió PEP 8 y las convenciones de React por ser los estándares oficiales/más adoptados de cada tecnología del stack (ver RNF Ampliados y el Diagrama de Componentes), evitando inventar una convención propia que el equipo tendría que documentar y hacer cumplir manualmente.

**Análisis estático de código**

**Backend:** [ruff](https://docs.astral.sh/ruff/), configurado en `backend/pyproject.toml`. Se eligió por ser el linter estándar de facto para proyectos Python modernos: es más rápido que alternativas como flake8 o pylint, e incluye por defecto reglas de estilo (PEP 8), errores comunes (`F`), e imports mal organizados (`I`). Se activó además el plugin `pep8-naming` (regla `N`), que **hace cumplir automáticamente el estándar de nombramiento** — si alguien nombra una clase en `snake_case` o una función en `PascalCase`, `ruff check` falla.

```bash
cd backend && ruff check .
```

**Frontend:** [oxlint](https://oxc.rs/docs/guide/usage/linter.html), incluido por defecto en la plantilla de Vite + React usada para este proyecto. Se mantuvo la configuración recomendada del propio framework en vez de introducir una herramienta adicional, priorizando simplicidad para un equipo de dos personas.

```bash
cd frontend && npm run lint
```

Ambas herramientas se ejecutan también automáticamente en el pipeline de integración continua (ver más abajo), por lo que el estándar de nombramiento **no depende de que alguien se acuerde de correr el linter manualmente**.

**Branching strategy**

Se adoptó **GitHub Flow**: una rama `main` siempre desplegable, y una rama corta por funcionalidad (`feature/nombre-de-la-historia`) que se fusiona a `main` mediante Pull Request una vez revisada. Se eligió sobre alternativas como GitFlow por ser más simple y suficiente para un equipo de dos integrantes y un ciclo de sprints cortos — GitFlow agrega ramas de *release* y *hotfix* pensadas para equipos y ciclos de despliegue más grandes, que no aportan valor a este proyecto y sí añaden fricción.

**Integración continua**

Se configuró un pipeline en GitHub Actions (`.github/workflows/ci.yml`) que se ejecuta en cada push y cada Pull Request hacia `main`:

- **Backend:** instala dependencias, corre `ruff check .` (análisis estático) y `pytest tests/ -v` (25 casos de prueba, ver página de Casos de Prueba).

- **Frontend:** instala dependencias, corre `npm run lint` (oxlint) y `npm run build` (valida que el proyecto compile sin errores).


## BACKLOG SPRINT 1 (AL DÍA)

**1. Las 11 historias originales de Sprint 1 — todas completadas**

| HU | Historia | Estado |
|---|---|---|
| HU-01 | Iniciar sesión | Completada |
| HU-03 | Registrar insumos | Completada |
| HU-04 | Ver inventario actual | Completada |
| HU-05 | Alerta de insumo bajo | Completada |
| HU-09 | Registrar venta / pedido | Completada |
| HU-10 | Descuento automático de insumos | Completada |
| HU-13 | Registrar receta | Completada |
| HU-14 | Calcular costo de receta | Completada |
| HU-16 | Ver panel principal | Completada |
| HU-19 | Analizar consumo histórico | Completada |
| HU-20 | Recomendar reabastecimiento |Completada |

Detalle de tareas, criterios de aceptación y estimación de cada una: ver página **Backlog**. Evidencia de que funcionan: ver **Casos de Prueba** (25/25 pruebas automatizadas pasando).

**2. Historias nuevas, agregadas durante el Sprint 1**

Durante la reunión con el Product Owner del 5 de agosto de 2026 (ver **Ceremonias y Acuerdos — Sprint 1**), Mauricio pidió 3 funcionalidades adicionales al ver el panel principal del prototipo. Se decidió adelantarlas y ya quedaron completadas en esta misma entrega:

**HU-23 — Clasificar insumos por nivel de alerta (color)**
**Como** dueño/administrador, **quiero** ver los insumos clasificados en 3 niveles (Ok, Medio, Bajo) con su respectivo color, **para** priorizar el reabastecimiento con más matiz que una simple alerta binaria.

- **Tareas:** lógica de clasificación en 3 niveles (backend); badges de color en la tabla de inventario (frontend).
- **Criterios de aceptación:** cantidad < nivel mínimo → "Bajo" (rojo); entre el nivel mínimo y 1.5× → "Medio" (naranjado); igual o mayor a 1.5× → "Ok" (verde).
- **Estimación:** 2 puntos.
- **Responsable:** Valentina Zapata.
- **Estado:** Completada.

**HU-24 — Ver ventas por día, semana y mes**
**Como** dueño/administrador, **quiero** ver mis ventas agrupadas por día, semana o mes desde un mismo selector, **para** tomar decisiones con el nivel de detalle que necesite.

- **Tareas:** agregación de ventas por día, semana (ISO) y mes (backend); selector Diario/Semanal/Mensual (frontend).
- **Criterios de aceptación:** cada vista agrupa correctamente el total vendido según el periodo elegido.
- **Estimación:** 3 puntos.
- **Responsable:** Valentina Zapata (backend) / Jerónimo Ramírez (frontend).
- **Estado:** Completada.

**HU-25 — Analizar ganancia por distribuidor**
**Como** dueño/administrador, **quiero** ver, por cada distribuidor, cuál producto le vendo más y qué ganancia me genera, **para** identificar mis distribuidores y productos más rentables.

- **Tareas:** cálculo de producto top y ganancia por distribuidor (backend); campo "precio de venta" en Recetas (backend + frontend); tabla de análisis por distribuidor (frontend).
- **Criterios de aceptación:** se muestra el producto más vendido y la ganancia total por distribuidor; sin precio de venta definido, la ganancia es $0 (no se inventa un margen).
- **Estimación:** 5 puntos.
- **Responsable:** Valentina Zapata.
- **Estado:** Completada.

**3. Resumen**

| | Cantidad |
|---|---|
| Historias planeadas para Sprint 1 (originales) | 11 |
| Historias nuevas agregadas durante Sprint 1 | 3 |
| **Total completadas en Sprint 1** | **14** |
| Historias que quedan en el backlog para sprints futuros | 11 (ver página Backlog) |


## CEREMONIAS DEL EQUIPO Y ACUERDOS CON EL CLIENTE — SPRINT 1

Registro de las ceremonias de Sprint 1 y los acuerdos tomados con el cliente (Mauricio Acosta Zapata).

**1. Registro de ceremonias**

| Tipo de ceremonia | Fecha | Participantes | Resumen / temas tratados | Evidencia |
|---|---|---|---|---|
| Reunión con el Product Owner — Sprint Planning y feedback | 5 de agosto de 2026 | Jerónimo Ramírez (desarrollador frontend), Valentina Zapata (desarrolladora backend), Mauricio Acosta Zapata (Product Owner) | Se presentó a Mauricio la solución planteada (La Amassadera Inteligente). Se acordaron los compromisos de desarrollo para el Sprint 1 y los compromisos de Mauricio como Product Owner. Al mostrarle el panel principal del prototipo, surgieron 3 nuevos requerimientos (alertas de inventario por color
[Acta de Compromiso con el Product Owner.pdf](https://github.com/user-attachments/files/32169611/Acta.de.Compromiso.con.el.Product.Owner.pdf)
, vista diaria de ventas y gastos, análisis por distribuidor). | Acta de Compromiso con el Product Owner firmada, adjunta en el repositorio ( |
| Sprint Review — Sprint 1 | 10 de septiembre de 2026 | Valentina Zapata, Jerónimo Ramírez, Mauricio Acosta Zapata | Se le mostró a Mauricio en vivo el MVP funcionando: las 11 historias de usuario de Sprint 1 más las 3 mejoras del Acta de Compromiso (alertas de inventario por color, panel diario/semanal/mensual, análisis por distribuidor), y las funciones de importar factura por foto e importar receta por Excel. Se discutieron los pendientes del sprint. Como resultado de la review, Mauricio pidió que se busque implementar una IA que lea las facturas automáticamente y, si no es posible directamente, una alternativa donde una IA convierta la factura a texto y ese texto se le pase a la plataforma para el registro automático (ver acuerdo en la sección 4). | [📄 Acta de Review Sprint 1](https://github.com/user-attachments/files/32167611/Acta_de_Review_Sprint1.pdf)<br>[🎥 Video de la Sprint Review](https://youtu.be/_GcodE5yLnk) |

**2. Compromisos adquiridos (Acta del 5 de agosto de 2026)**

**Por parte del equipo de desarrollo (Sprint 1):**

| Compromiso | Estado |
|---|---|
| Tener lista la estructura base del proyecto | Cumplido |
| Tener implementada la funcionalidad de Iniciar sesión (HU-01) | Cumplido |
| Ajustar la visualización de ventas y gastos para que se presenten de forma diaria en lugar de mensual | Cumplido |

**Por parte de Mauricio (Product Owner):**

| Compromiso | Estado |
|---|---|
| Enviar por correo electrónico el listado completo de insumos disponibles | Cumplido |
| Enviar por correo electrónico el listado de distribuidores | Cumplido |

**3. Nuevos requerimientos identificados en la reunión**

Durante la reunión, al mostrarle a Mauricio el panel principal, surgieron 3 solicitudes nuevas que en principio quedaban para priorizar en sprints futuros — pero se decidió adelantarlas y ya quedaron **implementadas en esta misma entrega de Sprint 1**:

| Requerimiento solicitado por Mauricio | Estado | Dónde se implementó |
|---|---|---|
| Alertas de inventario por nivel (Ok - verde, Medio - naranjado, Bajo - rojo) | Implementado | Pantalla de Inventario; `Insumo.nivel` en el backend |
| Vista diaria de ventas y gastos (en vez de mensual) | Implementado | Panel principal, con selector Diario/Semanal/Mensual |
| Análisis personalizado por distribuidor (producto que más vende y ganancia generada) | Implementado | Panel principal, sección "Análisis por distribuidor" |

**4. Acuerdo de la Sprint Review (10 de septiembre de 2026)**

Durante la Sprint Review, el único acuerdo nuevo con Mauricio fue:

> Buscar la implementación de una IA que lea automáticamente las facturas/pedidos de los distribuidores. Si no es posible leerlas directamente, buscar una alternativa donde una IA convierta la factura a texto y ese texto se le pase a la plataforma para que el registro de la venta se haga de forma automática.


| Compromiso (Sprint Review) | Estado |
|---|---|
| Implementar IA para lectura automática de facturas (o alternativa vía texto) |En proceso|


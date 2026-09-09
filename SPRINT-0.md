## SECCIÓN 1: GENERALIDADES DEL PROYECTO

**Descripción del problema y su solución software**

La Amassadera, una panadería familiar de canal cerrado (vende a distribuidores que luego ofrecen sus productos en supermercados), gestiona su inventario de insumos, sus ventas y el costo de producción en hojas de Excel dispersas y actualizadas manualmente. Esto genera desperdicio de materiales, faltantes de insumos en momentos críticos, y una falta total de visibilidad sobre la rentabilidad real de cada receta.

Nuestra solución es una plataforma web que centraliza inventario, ventas y costeo por receta en un solo sistema, e incorpora un asistente de inteligencia artificial que recomienda cuándo y cuánto reabastecer cada insumo según el consumo histórico, sugiere qué recetas producir según los insumos disponibles y las tendencias de venta, y ofrece recomendaciones básicas de marketing para impulsar las ventas con los distribuidores.

**Personas y roles del proyecto**

| Nombre | Correo institucional | Foto | Rol |
|---|---|---|---|
| Valentina Zapata Acosta | vzapataa4@eafit.edu.co | *(pendiente)* | Líder de Proyecto / Backend & IA |
| Jerónimo Ramírez Cardona | jramirezc4@eafit.edu.co | *(pendiente)* | Scrum Master / Frontend & UX |

**Público objetivo y contexto**

**Usuarios:** el dueño/administrador de la panadería (usuario principal, gestiona inventario, producción y ventas), y potencialmente personal de producción con acceso limitado (solo consulta de inventario).

**Sistemas externos con los que interactúa:** por ahora, la API de Claude (Anthropic) como servicio de IA. A futuro, integración con WhatsApp Business para que los distribuidores envíen pedidos directamente.

**Contexto:** el sistema es usado dentro de un negocio pequeño, probablemente desde un celular o un computador compartido, sin infraestructura de TI compleja.

<p align="center">
  <img width="700" alt="Diagrama de Contexto" src="https://github.com/user-attachments/assets/93307926-9670-406b-b7b0-4aa0788ddd1e" />
</p>

**Descripción del proceso de interacción**

Único tipo de usuario por ahora: **Dueño/Administrador de la panadería**. El flujo es el siguiente: inicia sesión → visualiza el panel principal (inventario, ventas y costos por receta) → registra una venta o pedido de un distribuidor → el sistema descuenta automáticamente los insumos usados según la receta → el asistente de IA analiza el consumo histórico → si el nivel de un insumo está por debajo del umbral, el sistema genera una alerta de reabastecimiento; si no, sugiere recetas a producir según insumos y ventas → el usuario revisa la recomendación y decide (comprar o producir).

<p align="center">
  <img width="450" alt="Diagrama de Flujo de Interacción" src="https://github.com/user-attachments/assets/8357b8e7-9203-4cbd-96c5-8df66c18e847" />
</p>

**Glosario de términos**

- **Insumo:** materia prima usada para producir (harina, levadura, azúcar, etc.).
- **Receta:** conjunto de insumos y cantidades necesarias para producir un tipo de pan.
- **Costeo:** cálculo del costo total de producir una receta, sumando el costo de sus insumos.
- **Reabastecimiento:** proceso de comprar más insumos cuando el stock baja de cierto nivel.
- **Canal cerrado:** modelo de negocio en el que la panadería no vende al público, sino a distribuidores que revenden en otros puntos (supermercados).
- **Distribuidor:** cliente empresarial que compra en volumen para revender.
- **Stock:** cantidad disponible de un insumo o producto terminado en un momento dado.
- **MVP (Producto Mínimo Viable):** versión inicial del sistema con las funcionalidades esenciales, entregada este semestre.


## SECCIÓN 2: DETERMINACIÓN DE NECESIDADES

**Requisitos Funcionales**

**Técnica utilizada:** Entrevista semiestructurada vía WhatsApp (preguntas enviadas por texto, respondidas por el cliente).

**Participantes:** Mauricio Acosta Zapata (cliente), Valentina Zapata Acosta

**Fecha:** [Domingo 2 de agosto del 2026]

**Evidencia:**

<p align="center">
  <img width="600" alt="Captura de pantalla" src="https://github.com/user-attachments/assets/13561773-8df8-494a-997e-8e43294120ee" />
</p>

**Requisitos identificados**

- RF-01: El sistema debe permitir registrar y consultar en tiempo real el inventario de insumos disponibles (actualmente no se lleva ningún control).
- RF-02: El sistema debe generar alertas automáticas cuando un insumo esté por debajo de un nivel mínimo, para evitar quedarse sin insumos a mitad de producción.
- RF-03: El sistema debe permitir registrar los pedidos o requerimientos de los distribuidores, para orientar la planeación de la producción.
- RF-04: El sistema debe permitir registrar las ventas y pedidos realizados (actualmente gestionados por WhatsApp), incluyendo la información necesaria para facturación.
- RF-05: El sistema debe calcular automáticamente el costo de producción de cada receta, a partir de una receta estándar y el costo de sus insumos.
- RF-06: El sistema debe mostrar en un panel principal el inventario en tiempo real y un ranking de los productos más y menos vendidos.
- RF-07: El sistema debe proyectar las necesidades futuras de insumos con base en el consumo histórico, mediante el asistente de reabastecimiento con IA.
- RF-08: El sistema debe sugerir recetas a producir y recomendaciones para incrementar las ventas con los distribuidores.
- RF-09: El sistema debe permitir el acceso de múltiples usuarios (dueño y empleados/operarios), con distintos niveles de permiso.
- RF-10: El sistema debe permitir visualizar las compras realizadas por proveedor, mostrando cuánto se está comprando (en cantidad y/o dinero) a cada uno.

**Análisis de la competencia**

**WARO** (Colombia) — software de gestión para restaurantes/negocios de alimentos, desde aprox. $9.000 COP/mes. Ofrece costeo real de recetas (food cost) y menu engineering. Diferenciador: WARO está pensado para restaurantes con venta directa al público, no para negocios de canal cerrado que venden a distribuidores, y no tiene un asistente de IA para reabastecimiento.

**Fudo** — plataforma de gestión para restaurantes que descuenta insumos automáticamente por receta al vender, reduciendo desperdicio. Costo por suscripción (varía según plan). Diferenciador: Fudo está diseñado para el flujo de un restaurante (mesas, delivery), no para un negocio productor-distribuidor, y no ofrece recomendaciones de IA para qué producir o cómo vender más.

**Craftybase** — software internacional de costeo e inventario para makers y pequeños productores, desde $99 USD/mes (plan anual). Diferenciador: Craftybase es genérico para "makers" (velas, joyería, alimentos, etc.), no está especializado en panaderías, no tiene enfoque de venta B2B a distribuidores, y su precio es alto para un negocio pequeño colombiano.


## SECCIÓN 3: USER STORY MAPPING Y BACKLOG DEL PRODUCTO

**Story Mapping**

<p align="center">
  <img width="900" alt="Story Mapping" src="https://github.com/user-attachments/assets/f33e6d81-9c55-438b-9df8-afbaf3234ab5" />
</p>

**Backlog**

**Sprint 1 Planning**

**HU-01: Iniciar sesión**

**Tareas:** Diseñar pantalla de login · Implementar endpoint de autenticación · Validar credenciales y manejo de sesión · Conectar frontend con backend

**Criterios de aceptación:** El usuario puede ingresar con usuario/contraseña válidos y acceder al panel principal. Si las credenciales son incorrectas, se muestra un mensaje de error. La sesión se mantiene activa mientras navega.

**Estimación:** 3 puntos

**Responsable:** Valentina (backend) y Jerónimo (frontend)

**HU-02: Registrar insumos**

**Tareas:** Diseñar formulario de registro de insumo · Crear modelo de datos de insumo · Implementar endpoint para crear insumo · Conectar formulario con backend

**Criterios de aceptación:** El usuario puede ingresar nombre, cantidad y unidad de un insumo, y este queda guardado y visible en el inventario.

**Estimación:** 3 puntos

**Responsable:** Valentina

**HU-03: Ver inventario actual**

**Tareas:** Diseñar vista de tabla de inventario · Implementar endpoint de consulta · Conectar vista con backend

**Criterios de aceptación:** El usuario puede ver la lista de todos los insumos con su cantidad actual actualizada.

**Estimación:** 2 puntos

**Responsable:** Jerónimo

**HU-04: Alerta de insumo bajo**

**Tareas:** Definir umbral mínimo por insumo · Implementar lógica de detección · Diseñar componente visual de alerta · Mostrar alerta en el panel

**Criterios de aceptación:** Cuando un insumo cae por debajo del umbral definido, se muestra una alerta visible en el panel principal.

**Estimación:** 3 puntos

**Responsable:** Valentina (lógica) y Jerónimo (visual)

**HU-05: Registrar venta / pedido**

**Tareas:** Diseñar formulario de registro de venta · Crear modelo de datos de venta · Implementar endpoint para crear venta · Conectar formulario con backend

**Criterios de aceptación:** El usuario puede registrar una venta indicando producto, cantidad y distribuidor, y esta queda guardada en el sistema.

**Estimación:** 3 puntos

**Responsable:** Valentina

**HU-06: Descuento automático de insumos**

**Tareas:** Relacionar receta-insumos con la venta registrada · Descontar cantidades del inventario al confirmar una venta · Validar inventario suficiente antes de confirmar

**Criterios de aceptación:** Al registrar una venta, el inventario de insumos se actualiza automáticamente según la receta del producto vendido.

**Estimación:** 5 puntos

**Responsable:** Valentina

**HU-07: Registrar receta**

**Tareas:** Diseñar formulario de registro de receta · Crear modelo de datos de receta (insumos + cantidades) · Implementar endpoint para crear receta · Conectar formulario con backend

**Criterios de aceptación:** El usuario puede crear una receta asociando insumos y sus cantidades necesarias, y esta queda guardada.

**Estimación:** 3 puntos

**Responsable:** Jerónimo (UI) y Valentina (backend)

**HU-08: Calcular costo de receta**

**Tareas:** Implementar lógica de cálculo de costo (suma de costo de insumos según cantidad) · Mostrar el costo calculado en la vista de receta

**Criterios de aceptación:** Al ver una receta, el sistema muestra el costo total calculado automáticamente a partir del costo de sus insumos.

**Estimación:** 3 puntos

**Responsable:** Valentina

**HU-09: Ver panel principal**

**Tareas:** Diseñar layout del dashboard · Integrar tarjetas de inventario, ventas y costos · Conectar cada tarjeta con su endpoint

**Criterios de aceptación:** Al iniciar sesión, el usuario ve un panel con resumen de inventario, ventas recientes y costos por receta.

**Estimación:** 5 puntos

**Responsable:** Jerónimo

**HU-10: Analizar consumo histórico**

**Tareas:** Recolectar y estructurar datos históricos de consumo de insumos · Implementar lógica de análisis de consumo (promedio, tendencia)

**Criterios de aceptación:** El sistema procesa el historial de consumo de insumos y genera una estimación de consumo promedio por periodo.

**Estimación:** 5 puntos

**Responsable:** Valentina

**HU-11: Recomendar reabastecimiento**

**Tareas:** Definir lógica de recomendación (consumo histórico + stock actual) · Integrar con la API de Claude para generar el mensaje en lenguaje natural · Mostrar la recomendación en el panel

**Criterios de aceptación:** El sistema muestra una recomendación de qué insumo reabastecer, cuánto y cuándo, basada en el análisis de consumo.

**Estimación:** 5 puntos

**Responsable:** Valentina
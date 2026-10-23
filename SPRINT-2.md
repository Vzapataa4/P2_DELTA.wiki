
## Backlog Sprint 2 (al día)

**Sprint goal:** completar la gestión de usuarios e inventario (cuentas de empleado, actualizar cantidades, vista de solo consulta para producción) y dar al dueño información para decidir: historial de ventas, rentabilidad, ranking de productos y recetas sugeridas para producir.

| HU | Historia | Responsable | Estado |
|---|---|---|---|
| HU-02 | Crear cuenta de empleado | Valentina Zapata (backend) / Jerónimo Ramírez (frontend) | Completada |
| HU-06 | Actualizar cantidad de insumo | Valentina Zapata / Jerónimo Ramírez | Completada |
| HU-08 | Consultar inventario (empleado) | Valentina Zapata / Jerónimo Ramírez | Completada |
| HU-11 | Ver historial de ventas | Valentina Zapata / Jerónimo Ramírez | Completada |
| HU-15 | Ver rentabilidad por producto | Valentina Zapata / Jerónimo Ramírez | Completada |
| HU-17 | Ranking de productos | Valentina Zapata / Jerónimo Ramírez | Completada |
| HU-21 | Sugerir recetas a producir | Valentina Zapata / Jerónimo Ramírez | Completada |

**Pendientes en el Backlog (Sprint 3):** HU-07 Ver compras por proveedor, HU-12 Generar factura básica, HU-18 Comparar periodos de venta, HU-22 Sugerir ideas de marketing, más la ejecución de las pruebas de usabilidad y la lectura automática de facturas con la API de IA activada (compromiso de la Sprint Review del Sprint 1).

Resumen: Sprint 1 cerró con 14 historias; Sprint 2 cierra con 7; quedan 4 en el Backlog.

**Casos de Prueba — Sprint 2**

Conexión HU → Criterio de Aceptación (CA) → Caso de Prueba (CP). Todas las pruebas están en `backend/tests/test_sprint2.py` y se ejecutaron con `pytest` (**39/39 pasando**: 25 de Sprint 1 + 14 de Sprint 2). Ver también la página de Pruebas Automáticas.

**HU-02 — Crear cuenta de empleado**

**CA:** Dado un administrador autenticado, cuando crea una cuenta con nombre, correo y contraseña de al menos 8 caracteres, la cuenta debe quedar creada con rol empleado y poder iniciar sesión; cuando el correo ya existe, la contraseña es corta o quien lo intenta es un empleado, debe rechazarse.

| CP | Tipo | Prueba automatizada | Resultado |
|---|---|---|---|
| CP-02.1 | Happy path | `test_hu02_admin_crea_empleado_que_puede_iniciar_sesion_happy_path` | Pasó |
| CP-02.2 | Alterno | `test_hu02_correo_duplicado_y_empleado_sin_permiso_alterno` (409, 403, 422) | Pasó |

**HU-06 — Actualizar cantidad de insumo**

**CA:** Dado un insumo existente, cuando el administrador actualiza su cantidad a un valor válido, la cantidad y el nivel de alerta deben reflejar el cambio; cuando la cantidad es negativa, el insumo no existe o el usuario es empleado, debe rechazarse sin modificar nada.

| CP | Tipo | Prueba automatizada | Resultado |
|---|---|---|---|
| CP-06.1 | Happy path | `test_hu06_actualizar_cantidad_cambia_el_nivel_happy_path` (de "bajo" a "ok") | Pasó |
| CP-06.2 | Alterno | `test_hu06_cantidad_negativa_inexistente_y_rol_alterno` (422, 404, 403 y el inventario queda intacto) | Pasó |

**HU-08 — Consultar inventario (empleado)**

**CA:** Dado un empleado autenticado, cuando consulta el inventario, debe ver los insumos con su cantidad; cuando intenta ver información financiera o modificar el inventario, debe rechazarse.

| CP | Tipo | Prueba automatizada | Resultado |
|---|---|---|---|
| CP-08.1 | Happy path | `test_hu08_empleado_consulta_inventario_happy_path` | Pasó |
| CP-08.2 | Alterno | `test_hu08_empleado_no_ve_informacion_financiera_ni_modifica_alterno` (403 en panel, ventas, rentabilidad y crear insumo) | Pasó |

**HU-11 — Ver historial de ventas**

**CA:** Dado un conjunto de ventas registradas, cuando el administrador filtra por distribuidor o por rango de fechas, debe ver solo las ventas que cumplen el filtro; cuando el rango es inválido (desde posterior a hasta), debe recibir un error claro.

| CP | Tipo | Prueba automatizada | Resultado |
|---|---|---|---|
| CP-11.1 | Happy path | `test_hu11_historial_filtra_por_distribuidor_happy_path` | Pasó |
| CP-11.2 | Alterno | `test_hu11_rango_de_fechas_y_rango_invalido_alterno` (rango futuro vacío, rango válido, rango invertido 400) | Pasó |

**HU-15 — Ver rentabilidad por producto**

**CA:** Dado una receta con precio de venta definido, cuando el administrador consulta la rentabilidad, debe ver costo, precio, ganancia y margen correctos y la ganancia total según lo vendido; cuando la receta no tiene precio, la ganancia y el margen deben ser 0 (no se inventa un margen).

| CP | Tipo | Prueba automatizada | Resultado |
|---|---|---|---|
| CP-15.1 | Happy path | `test_hu15_rentabilidad_calcula_margen_y_ganancia_total_happy_path` (costo 100, precio 150, margen 33.3%, 4 vendidas = 200) | Pasó |
| CP-15.2 | Alterno | `test_hu15_sin_precio_de_venta_el_margen_es_cero_alterno` | Pasó |

**HU-17 — Ranking de productos**

**CA:** Dado productos con distintas ventas, cuando el administrador consulta el ranking, deben aparecer ordenados del más al menos vendido; cuando el límite es inválido o el usuario es empleado, debe rechazarse.

| CP | Tipo | Prueba automatizada | Resultado |
|---|---|---|---|
| CP-17.1 | Happy path | `test_hu17_ranking_ordena_por_unidades_happy_path` | Pasó |
| CP-17.2 | Alterno | `test_hu17_limite_invalido_y_rol_alterno` (400 con 0 y con 999, 403 para empleado, respeta el límite) | Pasó |

**HU-21 — Sugerir recetas a producir**

**CA:** Dado el inventario actual y las ventas de los últimos 30 días, cuando el administrador pide sugerencias, solo deben aparecer recetas que el inventario permite producir, con las unidades posibles y el insumo que limita; cuando no hay insumo suficiente para una receta, no debe sugerirse.

| CP | Tipo | Prueba automatizada | Resultado |
|---|---|---|---|
| CP-21.1 | Happy path | `test_hu21_sugiere_recetas_producibles_priorizando_demanda_happy_path` (1000 − 300 vendidos = 7 unidades posibles) | Pasó |
| CP-21.2 | Alterno | `test_hu21_no_sugiere_recetas_sin_insumo_suficiente_alterno` | Pasó |

**Evidencia de ejecución**

```
$ python3 -m pytest tests/ -v --cov=app
...
39 passed
Total coverage: 90.68%
```

39 de 39 pruebas pasaron (25 de Sprint 1 + 14 de Sprint 2) y no se encontraron errores ni comportamientos inesperados en esta ronda, por lo que no hay bugs reportados para el Sprint 2. Si una prueba falla en el futuro, se crea un issue en GitHub Projects referenciando el CP que lo detectó (trazabilidad HU → CA → CP → bug).















## Análisis de Resultados y Conclusiones: Pruebas de Usabilidad (La Amassadera 2.0)

Este documento sintetiza los resultados obtenidos en las sesiones de pruebas de usabilidad con público objetivo (Clientes y Administradores) para la plataforma **La Amassadera 2.0**, un sistema enfocado en la administración y venta al por mayor para tiendas y supermercados.

---

1. Resumen de Pruebas Realizadas

| Fecha / Hora | Módulo / Requisito | Rol | Resultado | Tiempo (s) | Satisfacción (1-5) | Entorno de Prueba |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **21/10/2026** 11:03 | **Registro de insumo** | Cliente | Exitosa (con ayuda) | 12 s | 5 / 5 | Acer Nitro 5, Opera GX, Windows 11 |
| **21/10/2026** 11:10 | **Registrar venta** | Cliente | Exitosa (sin ayuda) | 41 s | 5 / 5 | Acer Nitro 5, Opera GX, Windows 11 |
| **21/10/2026** 19:57 | **Añadir nueva receta** | Administrador | Exitosa (sin ayuda) | 70 s | 5 / 5 | PC Escritorio, Chrome, Windows 11 |
| **21/10/2026** 20:01 | **Ver recomendaciones IA** | Cliente | Exitosa (sin ayuda) | 10 s | 5 / 5 | Acer Nitro 5, Opera GX, Windows 11 |

---

 **2. Análisis Detallado por Requisito Funcional**

 2.1. Registro de Insumos Nuevos
* **Resultado:** Exitosa con ayuda.
* **Observaciones:** 
  * El usuario no ubicó de entrada la sección de insumos en la navegación.
  * Una vez indicado que el menú contenía el acceso, realizó el proceso con alta agilidad (12 segundos).
* **Feedback del usuario:** La funcionalidad se percibe simple y bien estructurada, pero sugieren **aumentar el tamaño de la fuente** para facilitar la lectura.

 2.2. Registrar Venta
* **Resultado:** Exitosa sin ayuda.
* **Observaciones:**
  * El usuario completó la tarea de forma intuitiva y rápida (41 segundos).
  * Se realizó una prueba límite (*edge case*) intentando cargar una factura externa (tiendas D1). El sistema no procesó este comprobante, lo cual es esperado dado que la herramienta está diseñada específicamente para facturas internas generadas hacia el cliente.
* **Feedback del usuario:** Interfaz transparente y fácil de entender.

 2.3. Añadir Nueva Receta
* **Resultado:** Exitosa sin ayuda.
* **Observaciones:**
  * El usuario con rol Administrador comprendió sin dificultades el flujo para completar el formulario extenso en 70 segundos.
  * La navegación paso a paso facilitó el registro de la información.
* **Feedback del usuario:** Estructura clara e instrucciones comprensibles. No se solicitaron cambios inmediatos.

 2.4. Evidenciar Recomendaciones de la IA
* **Resultado:** Exitosa sin ayuda.
* **Observaciones:**
  * Acceso casi inmediato a través del menú (10 segundos).
* **Feedback del usuario:** El módulo es claro e intuitivo. Se solicitó agregar una opción para **gestionar, archivar o eliminar notificaciones** a medida que pasa el tiempo para evitar la acumulación visual.

---

 3. Principales Fortalezas Identificadas

1. **Alta Usabilidad General:** 3 de las 4 pruebas se realizaron de forma 100% autónoma.
2. **Excelente Valoración de Usuario:** Todos los participantes otorgaron la puntuación máxima ($5/5$) en nivel de satisfacción.
3. **Baja Curva de Aprendizaje:** Los tiempos de interacción para tareas cotidianas oscilaron entre 10 y 41 segundos.

---

**4. Plan de Acción y Sugerencias de Mejora**

| Prioridad | Módulo / Componente | Acción Sugerida |
| :---: | :--- | :--- |
| **Baja** | Interfaz / CSS | Incrementar el tamaño base de la fuente para mejorar la accesibilidad visual. |
| **Baja** | Menú / Navegación | Mejorar la iconografía o visibilidad de la opción "Insumos" para usuarios de primer ingreso. |
| **Baja** | Módulo IA | Añadir funcionalidad para descartar o eliminar notificaciones leídas. |
| **Baja** | Carga de Facturas | Incluir un mensaje informativo que aclare que el lector está optimizado para formatos de factura propios. |

---

**5. Conclusión**

Las pruebas realizadas demuestran que **La Amassadera 2.0** cumple satisfactoriamente con los estándares de usabilidad requeridos. Los flujos de trabajo principales para los roles de **Cliente** y **Administrador** son intuitivos y eficientes. Los ajustes identificados corresponden a detalles menores de accesibilidad y experiencia de usuario (UX), los cuales pueden abordarse en las siguientes iteraciones del desarrollo.
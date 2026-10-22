# Análisis de Resultados y Conclusiones: Pruebas de Usabilidad (La Amassadera 2.0)

Este documento sintetiza los resultados obtenidos en las sesiones de pruebas de usabilidad con público objetivo (Clientes y Administradores) para la plataforma **La Amassadera 2.0**, un sistema enfocado en la administración y venta al por mayor para tiendas y supermercados.

---

## 1. Resumen de Pruebas Realizadas

| Fecha / Hora | Módulo / Requisito | Rol | Resultado | Tiempo (s) | Satisfacción (1-5) | Entorno de Prueba |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **21/10/2026** 11:03 | **Registro de insumo** | Cliente | Exitosa (con ayuda) | 12 s | 5 / 5 | Acer Nitro 5, Opera GX, Windows 11 |
| **21/10/2026** 11:10 | **Registrar venta** | Cliente | Exitosa (sin ayuda) | 41 s | 5 / 5 | Acer Nitro 5, Opera GX, Windows 11 |
| **21/10/2026** 19:57 | **Añadir nueva receta** | Administrador | Exitosa (sin ayuda) | 70 s | 5 / 5 | PC Escritorio, Chrome, Windows 11 |
| **21/10/2026** 20:01 | **Ver recomendaciones IA** | Cliente | Exitosa (sin ayuda) | 10 s | 5 / 5 | Acer Nitro 5, Opera GX, Windows 11 |

---

## 2. Análisis Detallado por Requisito Funcional

### 2.1. Registro de Insumos Nuevos
* **Resultado:** Exitosa con ayuda.
* **Observaciones:** 
  * El usuario no ubicó de entrada la sección de insumos en la navegación.
  * Una vez indicado que el menú contenía el acceso, realizó el proceso con alta agilidad (12 segundos).
* **Feedback del usuario:** La funcionalidad se percibe simple y bien estructurada, pero sugieren **aumentar el tamaño de la fuente** para facilitar la lectura.

### 2.2. Registrar Venta
* **Resultado:** Exitosa sin ayuda.
* **Observaciones:**
  * El usuario completó la tarea de forma intuitiva y rápida (41 segundos).
  * Se realizó una prueba límite (*edge case*) intentando cargar una factura externa (tiendas D1). El sistema no procesó este comprobante, lo cual es esperado dado que la herramienta está diseñada específicamente para facturas internas generadas hacia el cliente.
* **Feedback del usuario:** Interfaz transparente y fácil de entender.

### 2.3. Añadir Nueva Receta
* **Resultado:** Exitosa sin ayuda.
* **Observaciones:**
  * El usuario con rol Administrador comprendió sin dificultades el flujo para completar el formulario extenso en 70 segundos.
  * La navegación paso a paso facilitó el registro de la información.
* **Feedback del usuario:** Estructura clara e instrucciones comprensibles. No se solicitaron cambios inmediatos.

### 2.4. Evidenciar Recomendaciones de la IA
* **Resultado:** Exitosa sin ayuda.
* **Observaciones:**
  * Acceso casi inmediato a través del menú (10 segundos).
* **Feedback del usuario:** El módulo es claro e intuitivo. Se solicitó agregar una opción para **gestionar, archivar o eliminar notificaciones** a medida que pasa el tiempo para evitar la acumulación visual.

---

## 3. Principales Fortalezas Identificadas

1. **Alta Usabilidad General:** 3 de las 4 pruebas se realizaron de forma 100% autónoma.
2. **Excelente Valoración de Usuario:** Todos los participantes otorgaron la puntuación máxima ($5/5$) en nivel de satisfacción.
3. **Baja Curva de Aprendizaje:** Los tiempos de interacción para tareas cotidianas oscilaron entre 10 y 41 segundos.

---

## 4. Plan de Acción y Sugerencias de Mejora

| Prioridad | Módulo / Componente | Acción Sugerida |
| :---: | :--- | :--- |
| **Baja** | Interfaz / CSS | Incrementar el tamaño base de la fuente para mejorar la accesibilidad visual. |
| **Baja** | Menú / Navegación | Mejorar la iconografía o visibilidad de la opción "Insumos" para usuarios de primer ingreso. |
| **Baja** | Módulo IA | Añadir funcionalidad para descartar o eliminar notificaciones leídas. |
| **Baja** | Carga de Facturas | Incluir un mensaje informativo que aclare que el lector está optimizado para formatos de factura propios. |

---

## 5. Conclusión

Las pruebas realizadas demuestran que **La Amassadera 2.0** cumple satisfactoriamente con los estándares de usabilidad requeridos. Los flujos de trabajo principales para los roles de **Cliente** y **Administrador** son intuitivos y eficientes. Los ajustes identificados corresponden a detalles menores de accesibilidad y experiencia de usuario (UX), los cuales pueden abordarse en las siguientes iteraciones del desarrollo.
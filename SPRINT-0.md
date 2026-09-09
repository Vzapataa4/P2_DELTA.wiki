
## DEFINICIÓN DEL PRODUCTO

**SECCIÓN 1: GENERALIDADES DEL PROYECTO**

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


**SECCIÓN 2: DETERMINACIÓN DE NECESIDADES**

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


## DISEÑO DE LA ARQUITECTURA

**Alcance**

El MVP a desarrollar en el Sprint 1 cubre las funcionalidades priorizadas como esenciales: autenticación, gestión de inventario de insumos (registro, consulta y alertas de nivel mínimo), registro de ventas/pedidos con descuento automático de insumos, registro y costeo de recetas, panel de control con inventario/ventas/costos, y el asistente de IA para análisis de consumo histórico y recomendación de reabastecimiento.

El resto de las funcionalidades identificadas en el backlog (gestión avanzada de usuarios y permisos, generación de facturas, historial de ventas y rankings de productos, sugerencia de recetas y marketing con IA, e integración con WhatsApp Business para distribuidores) no quedan descartadas del semestre: se desarrollarán en los sprints posteriores, una vez esté construido y validado el MVP inicial.

**Dimensiones del sistema y Requisitos No Funcionales**

- **Usuarios concurrentes esperados:** 1 a 3 (el dueño y uno o dos empleados) — es un sistema de uso interno para un solo negocio, no una plataforma masiva.
- **Tiempos de respuesta:** menor a 2 segundos para operaciones normales (consultas, registros). Las recomendaciones de IA pueden tardar algunos segundos más (hasta 5s) por depender de una llamada a un servicio externo.
- **Volumen de peticiones:** bajo, del orden de decenas de peticiones al día.
- **Disponibilidad:** se espera disponibilidad durante el horario de operación del negocio; no se requiere alta disponibilidad crítica 24/7 para el MVP.
- **Seguridad:** autenticación con usuario/contraseña, contraseñas almacenadas con hash, comunicación vía HTTPS.
- **Usabilidad:** interfaz sencilla e intuitiva — requisito explícito del cliente (calificó su necesidad de simplicidad con 7/10), pensada para usuarios sin conocimientos técnicos.
- **Accesibilidad:** la aplicación debe poder usarse desde cualquier dispositivo con navegador (diseño responsive), incluyendo celular.
- **Escalabilidad:** no es crítica para el MVP, pero la arquitectura debe permitir escalar a más negocios en el futuro (modelo SaaS).

**Modelado del Dominio**

Entidades principales: Usuario, Venta, Distribuidor, Receta, RecetaInsumo (relación N:M entre Receta e Insumo), Insumo y Proveedor.

<p align="center">
  <img width="850" alt="Modelado del Dominio" src="https://github.com/user-attachments/assets/046b89eb-0460-4527-ab6d-d94c2ebce717" />
</p>

**Descripción de los Componentes**

- **Cliente Web (React + Vite + Tailwind CSS):** interfaz de usuario donde el dueño/empleado interactúa con el sistema (login, dashboard, formularios de inventario, ventas y recetas).
- **API REST / Backend (Python + FastAPI):** contiene la lógica de negocio del sistema, dividida en dos módulos:
  - **Módulo de Negocio:** gestión de inventario, ventas, recetas y costeo.
  - **Módulo de IA:** analiza el consumo histórico y se comunica con la API de Claude para generar las recomendaciones de reabastecimiento en lenguaje natural.
- **Base de Datos (PostgreSQL):** almacena usuarios, insumos, recetas, ventas y proveedores.
- **API de Claude (Anthropic):** servicio externo de IA que el Módulo de IA consulta para generar las recomendaciones.

**Diagrama de Componentes del Sistema**

Se optó por una arquitectura cliente-servidor de 3 capas (presentación, lógica de negocio, datos), con un componente adicional que se comunica con un servicio externo de IA. Este diseño es adecuado para el bajo volumen de usuarios esperado, y facilita el desarrollo con un equipo pequeño al separar claramente las responsabilidades entre frontend y backend.

<p align="center">
  <img width="800" alt="Diagrama de Componentes" src="https://github.com/user-attachments/assets/e5a8e295-cfc1-41ad-911f-39d981de9e70" />
</p>


## MOCKUPS

[Mockup_LaAmassadera.html](https://github.com/user-attachments/files/30881496/Mockup_LaAmassadera.html)

**Inicio de sesión**

<p align="center">
  <img width="700" alt="Inicio de sesión" src="https://github.com/user-attachments/assets/1b0b2733-f2af-4903-8d19-f943c2f45ec0">
</p>

**Panel principal**

<p align="center">
  <img width="700" alt="Panel principal" src="https://github.com/user-attachments/assets/7a35bdc2-80f9-461d-9e59-fbbada74e176">
</p>

**Inventario**

<p align="center">
  <img width="700" alt="Inventario" src="https://github.com/user-attachments/assets/832378d4-d163-4b49-9517-dc3e1f8fe1a0">
</p>

**Registrar venta**

<p align="center">
  <img width="700" alt="Registrar venta" src="https://github.com/user-attachments/assets/40ad1c9f-66c6-4dc2-b4ae-e5ff9842a078">
</p>

**Recetas**

<p align="center">
  <img width="700" alt="Recetas" src="https://github.com/user-attachments/assets/f2b1a611-fba0-40cd-a1b4-cfd643623bd1">
</p>

**Recomendaciones IA**

<p align="center">
  <img width="700" alt="Recomendaciones IA" src="https://github.com/user-attachments/assets/618059d6-fd1a-4546-97b8-19c9a3b3d845">
</p>

**SEGURIDAD**

- Autenticación con JWT (tokens de 8 horas)
- Autorización RBAC (Admin/Empleado) con validación backend
- Contraseñas hasheadas con bcrypt (12 rondas)
- Manejo de secretos con variables de entorno

**MANEJO DE FALLOS**

- API de Claude falla → Sistema sigue operando sin recomendaciones (no bloquea negocio)
- BD no disponible → Error genérico al usuario, logs detallados
- Timeouts de red → Frontend reintentos automáticos
- Logging exhaustivo con niveles (DEBUG, INFO, WARNING, ERROR, CRITICAL)

 **PRIVACIDAD & IA**

- Datos anonimizados enviados a Claude (sin correos, sin precios, sin identidad del usuario)
- Retención de datos: Logs rotan cada 7 días, se eliminan a los 3 meses
- Conformidad: GDPR + Ley LSCA colombiana
- Auditoría: Tabla de eventos registra quién hizo qué y cuándo

**MATRIZ DE ALINEACIÓN**

Conecta cada requisito funcional (RF-01 a RF-10) con el mecanismo de seguridad real implementado en la arquitectura.


A nivel técnico, la arquitectura de La Amassadera Inteligente debe garantizar que el sistema sea seguro, confiable y respetuoso con la privacidad de los datos del cliente. Esta sección documenta los mecanismos de seguridad, gestión de roles, estrategias de tolerancia a fallos y consideraciones de privacidad asociadas al uso de la IA, alineándose explícitamente con los requisitos del producto y las mejores prácticas de seguridad.

---

## 1. SEGURIDAD

### 1.1 Autenticación

**Mecanismo:** JWT (JSON Web Tokens) con tokens de corta duración.

**Implementación técnica:**
- Usuario inicia sesión con correo y contraseña
- Backend valida credenciales contra base de datos (contraseñas hasheadas con bcrypt, 12 rondas)
- Sistema genera JWT con payload: `{sub: correo, exp: timestamp+8h, iat: timestamp}`
- Token se almacena en `sessionStorage` del navegador (NO en localStorage para mayor seguridad ante XSS)
- Cada request al backend incluye: `Authorization: Bearer <token>`
- Token expira automáticamente después de 8 horas (se requiere re-login)

**Justificación:**
- JWT es stateless (no requiere sesiones en servidor)
- Corta duración (8 horas) minimiza daño si token es comprometido
- sessionStorage se borra al cerrar pestaña del navegador (mejor que localStorage)
- Contraseñas nunca viajan en texto plano ni se almacenan sin hash

**Código relevante:**
```python
# backend/app/auth.py
def create_access_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
```

### 1.2 Autorización (Control de Acceso)

**Modelo:** Role-Based Access Control (RBAC) con dos roles iniciales:

| Rol | Permisos | Acceso |
|-----|----------|--------|
| **ADMIN** | Crear/editar/eliminar usuarios, ver reportes financieros, acceder a todas las funciones | Panel completo |
| **EMPLEADO** | Ver inventario, registrar ventas, consultar recetas (solo lectura) | Módulos limitados |

**Implementación técnica:**
- Modelo `RolUsuario` enum: `ADMIN`, `EMPLEADO` (extensible para Sprint 2)
- Cada Usuario tiene un campo `rol` en la BD
- Endpoint protegido valida rol antes de procesar:
```python
def get_current_user(token: str = Depends(oauth2_scheme), db: Session = Depends(get_db)) -> Usuario:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        correo = payload.get("sub")
        if correo is None: raise HTTPException(status_code=401)
        user = db.query(Usuario).filter_by(correo=correo).first()
        if not user: raise HTTPException(status_code=401)
        return user
    except JWTError:
        raise HTTPException(status_code=401, detail="Token inválido")

def require_admin(user: Usuario = Depends(get_current_user)) -> Usuario:
    if user.rol != RolUsuario.ADMIN:
        raise HTTPException(status_code=403, detail="Requiere permisos de administrador")
    return user
```

**Validación en frontend:**
- Rutas protegidas redirigen a login si `session.token` no existe
- Botones/menús se ocultan si `session.rol != ADMIN`
- **Importante:** Validación en frontend es cosmética; la verdadera validación ocurre en backend

**Escalabilidad para Sprint 2:**
- Agregar permisos granulares: `PermisosUsuario` tabla con flags (crear_venta, ver_reportes, etc.)
- Permitir múltiples distribuidores en un tenant SaaS futuro

---

## 2. MANEJO DE FALLOS

### 2.1 Estrategia de Resiliencia

**Escenarios de fallo anticipados:**

#### 2.1.1 Fallo de la API de Claude (IA)

**Escenario:** El asistente de IA no responde o retorna error.

**Comportamiento esperado:**
- El sistema **NO bloquea** operaciones de negocio (inventario, ventas, recetas)
- Las recomendaciones de IA son **opcionales**, no críticas
- Al llamar `/api/ia/recomendaciones` y fallar Claude, el backend:
  1. Captura la excepción
  2. Registra el error en logs
  3. Retorna respuesta HTTP 200 con campo `recomendaciones: null` y `error: "Servicio de IA no disponible. Intenta más tarde."`

#### 2.1.2 Fallo de la Base de Datos

**Escenario:** PostgreSQL/SQLite no responde o está corrupta.

**Comportamiento esperado:**
- El servidor retorna HTTP 500 con mensaje genérico (no expone detalles técnicos)
- Logs registran el error con stack trace completo
- Cliente muestra: "Error del servidor. Intenta de nuevo más tarde."

#### 2.1.3 Fallo de Red (Timeout en Cliente)

**Escenario:** El cliente pierde conexión o el servidor tarda más de 30 segundos.

**Comportamiento esperado:**
- Fetch timeout en cliente (frontend configura timeout de 30 segundos)
- Se muestra error al usuario: "No se pudo conectar con el servidor..."
- Usuario puede reintentar la operación

### 2.2 Registro de Errores (Logging)

**Estándar:** Todos los errores se registran en logs con:
- Timestamp
- Nivel (DEBUG, INFO, WARNING, ERROR, CRITICAL)
- Usuario (si aplica)
- Descripción del error
- Stack trace (excepto errores esperados)


## 3. PRIVACIDAD Y USO RESPONSABLE DE IA

### 3.1 Minimización de Datos Enviados a Claude

**Principio:** Solo se envía a Claude la información necesaria para generar recomendaciones; NO se envían datos sensibles de usuarios.

**Datos que SÍ se envían a Claude:**
- Consumo histórico de insumos (últimos 30 días): `{insumo: "Harina", consumido: 150kg, fecha: [...]}`
- Nivel actual de inventario: `{insumo: "Harina", disponible: 50kg, minimo: 30kg}`
- Histórico de ventas agregado: `{receta: "Pan Mantequilla", unidades_vendidas: 50, tendencia: "estable"}`

**Datos que NO se envían a Claude:**
- Nombres/correos de usuarios
- Precios o márgenes de ganancia (información financiera sensible)
- Identidad del distribuidor o cliente
- Detalles de proveedores (contactos, negociaciones)
- Contraseñas o tokens
  
    # Prompt sin información personal ni financiera
    prompt = f"""
    Analiza estos datos de inventario y consumo de una panadería:
    
    Consumo últimos 30 días:
    {json.dumps(insumos_resumen, indent=2)}
    
    Niveles actuales de inventario:
    {json.dumps(inventario_resumen, indent=2)}
    
    Recomendaciones:
    1. ¿Qué insumos están por debajo del nivel mínimo?
    2. ¿Cuándo se debe reabastecer, según el consumo histórico?
    3. ¿Hay patrones de consumo que sugieran cambios en producción?
    
    Responde en español, de forma clara y accionable.
    """
    return prompt
```

### 3.2 Retención y Eliminación de Datos

**Política de retención:**
- **Registros de ventas:** Se conservan indefinidamente (necesarios para auditoría financiera)
- **Logs de sistema:** Se rotan cada 7 días, se eliminan después de 3 meses
- **Tokens JWT:** Se descartan automáticamente al expirar (8 horas)
- **Contraseñas antiguas:** Solo se almacena el hash actual; cambios antiguos se sobrescriben

**Eliminación de usuario (futuro):**
- Si un usuario solicita eliminar su cuenta (Sprint 2):
  1. Se marcan todas sus transacciones como "anónimas" (reemplazar correo con hash)
  2. Se eliminan logs personales > 3 meses
  3. Datos de inventario/recetas se conservan (propiedad del negocio)
  4. Cuenta se marca como INACTIVA, no se elimina completamente

### 3.3 Conformidad con Regulaciones

**GDPR (si aplica en Europa):**
- Derecho al acceso: Usuario puede solicitar un export de sus datos
- Derecho al olvido: Se puede anonimizar/eliminar datos personales con solicitud formal
- Consentimiento: Se requiere aceptación de política de privacidad al registrarse

**Normativa colombiana (LSCA - Ley de Servicio de Ciberseguridad):**
- Datos personales encriptados en tránsito (HTTPS obligatorio)
- Contraseñas hasheadas (bcrypt, nunca en texto plano)
- Logs de acceso se preservan para auditoría
- Acceso a datos limitado a personal autorizado (roles ADMIN)

## 4. GESTIÓN DE SECRETOS Y CONFIGURACIÓN SENSIBLE

### 4.1 Variables de Entorno

**Variables críticas:**
| Variable | Uso | Almacenamiento Seguro |
|----------|-----|----------------------|
| `SECRET_KEY` | Firma de JWT | `.env` local (nunca en git) |
| `ANTHROPIC_API_KEY` | Acceso a Claude | `.env` local, rotado cada 6 meses |
| `DATABASE_URL` | Conexión a BD | `.env` local |
| `CORS_ORIGINS` | Dominios permitidos | `.env` local |


### 4.2 Auditoría de Acceso

**Eventos auditados:**
- Login exitoso / fallido
- Cambio de rol de usuario
- Creación/edición/eliminación de recetas (quién, cuándo, qué cambió)
- Llamadas a IA (cuándo se hizo, qué entrada se envió)
- Acceso a reportes financieros


## 5. MATRIZ DE SEGURIDAD: REQUISITOS DEL PRODUCTO ALINEADOS CON ARQUITECTURA

| Requisito Funcional | Aspecto Seguridad | Mecanismo Implementado |
|---------------------|-------------------|------------------------|
| RF-01: Inventario en tiempo real | Autorización | Solo ADMIN puede crear insumos; EMPLEADO ve solo lectura |
| RF-02: Alertas de nivel mínimo | Integridad | Descuentos de insumos se validan antes de confirmar venta |
| RF-03: Registro de pedidos | Auditoría | Cada pedido registra quién lo creó, cuándo, y qué cambios tuvo |
| RF-04: Registro de ventas | Autenticación + Auditoría | Solo usuarios autenticados; toda venta queda en log |
| RF-05: Cálculo de costo por receta | Integridad de datos | Costos se recalculan solo si insumos cambian; sin modificación manual |
| RF-06: Panel de control | Autorización | Solo datos del usuario autenticado, no de otros negocios (future SaaS) |
| RF-07: Proyección de IA | Privacidad | Datos anonimizados enviados a Claude; sin información personal/financiera |
| RF-08: Sugerencias de IA | Resilencia | Si Claude falla, sistema sigue funcionando sin la recomendación |
| RF-09: Múltiples usuarios + roles | Autorización | RBAC con validación en frontend (UX) y backend (seguridad real) |
| RF-10: Análisis por proveedor | Autorización | Solo ADMIN accede a reportes financieros por proveedor |


## Conclusión

La arquitectura de La Amassadera Inteligente está diseñada para ser segura, resiliente y respetuosa con la privacidad desde el MVP. Cada decisión técnica (JWT, bcrypt, validación en backend, datos anonimizados para IA) está justificada por un requisito del producto o una mejor práctica de seguridad. Los mecanismos de manejo de fallos garantizan que el sistema siga operativo aunque componentes externos (Claude, BD) fallen temporalmente, minimizando la interrupción del negocio.

La combinación de autenticación robusta, autorización basada en roles, registro exhaustivo de auditoría y minimización de datos personales asegura que el sistema cumpla con estándares de seguridad y privacidad esperados para una aplicación que maneja datos financieros y operativos de un negocio real.

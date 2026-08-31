<!-- title: REMS — Fase 1: Análisis -->

# RiTech Export Management System (REMS)
### Fase 1 — Análisis crítico, propuesta y hoja de ruta

*Preparado para RiTech SAS · Exportación de café y cacao Colombia → Unión Europea*
*Estado del documento: **Primera versión — sujeta a validación con RiTech SAS***

> Este documento corresponde exclusivamente a la etapa de **ANÁLISIS**, según el orden de trabajo solicitado (Análisis → Arquitectura → Base de datos → Backend → Frontend → Integración → Pruebas → Documentación). No contiene código ni implementación. Su objetivo es fijar un entendimiento común antes de diseñar la base de datos o escribir la primera línea de backend.
>
> Toda afirmación de tipo legal/normativo que no pueda confirmarse con una fuente oficial está marcada explícitamente como **⚠ Requiere validación normativa**, junto con qué dato exacto habría que verificar antes de convertirlo en una regla del sistema.

---

## Tabla de contenido

A. [Análisis crítico de la idea](#a-análisis-crítico-de-la-idea)
B. [Propuesta profesional del producto](#b-propuesta-profesional-del-producto)
C. [Alcance](#c-alcance)
D. [Actores](#d-actores)
E. [Módulos priorizados](#e-módulos-priorizados)
F. [Requisitos funcionales (RF) — primer catálogo](#f-requisitos-funcionales-rf--primer-catálogo)
G. [Requisitos no funcionales (RNF) — primer catálogo](#g-requisitos-no-funcionales-rnf--primer-catálogo)
H. [Historias de usuario — primera versión](#h-historias-de-usuario--primera-versión)
I. [Arquitectura recomendada](#i-arquitectura-recomendada)
J. [Stack tecnológico](#j-stack-tecnológico)
K. [Estructura profesional del repositorio](#k-estructura-profesional-del-repositorio)
L. [Documentación a producir](#l-documentación-a-producir)
M. [Roadmap](#m-roadmap)
N. [Riesgos](#n-riesgos)
O. [Preguntas para RiTech SAS](#o-preguntas-para-ritech-sas)
P. [Conclusión y siguiente paso](#p-conclusión-y-siguiente-paso)

*(Nota: el prompt original numera esta sección como "N. Preguntas" sin incluir letra para riesgos; aquí se separan Riesgos (N) y Preguntas (O) para que cada una tenga su propio espacio, y se añade P como cierre operativo.)*

---

## A. Análisis crítico de la idea

### A.1 Lo que está bien planteado

- El dominio está bien acotado: una empresa, dos productos (café, cacao), un corredor comercial claro (Colombia → UE). Esto evita la trampa de construir "un ERP genérico".
- La trazabilidad de extremo a extremo (finca → lote → calidad → inventario → pedido → exportación → embarque → cliente) es el activo correcto para poner en el centro del diseño de datos: casi todos los demás módulos son metadatos alrededor de esa cadena.
- El pedido explícito de no inventar normas legales y marcar **"Requiere validación normativa"** es la decisión correcta. La alternativa (codificar reglas legales supuestas) es el error más común y más costoso en este tipo de proyectos.
- La lista de roles cubre razonablemente toda la cadena de valor, incluyendo auditoría, lo cual es infrecuente en proyectos académicos y suma seriedad.

### A.2 Ambigüedades y problemas que hay que resolver antes de diseñar la base de datos

1. **¿Mono-empresa o multi-empresa?** Todo el prompt está escrito como si REMS fuera un sistema interno de RiTech (single-tenant). Si en algún momento se piensa en licenciarlo a otros exportadores, la arquitectura de datos cambia por completo (aislamiento por organización). Asumo **single-tenant** para todo este análisis; lo confirmo como pregunta obligatoria en la sección O.
2. **"Pagos" es ambiguo.** En comercio exterior B2B, lo habitual es *registrar y conciliar* pagos recibidos por transferencia bancaria internacional (SWIFT), anticipos y saldos contra factura — no una pasarela de tarjeta de crédito. Si REMS necesitara procesar pagos con tarjeta, entraría en alcance PCI-DSS, lo cual es una categoría de complejidad y costo totalmente distinta. **Asumo conciliación de pagos, no pasarela**, salvo que RiTech indique lo contrario.
3. **Falta la etapa comercial previa al pedido.** No hay "Cotización/Oferta" en la lista original. En exportación es normal cotizar contra precio de referencia de bolsa (café: contrato "C" ICE; cacao: ICE Londres/NY) antes de confirmar un pedido en firme. Sin este paso, "Pedido" tendría que cargar responsabilidades que no le corresponden (negociación de precio).
4. **Unidades de medida no están contempladas.** Café y cacao se manejan en sacos (60 kg estándar internacional, 70 kg en Colombia para café pergamino), quintales, kilogramos, toneladas y, para logística, contenedores (TEU/FEU). Sin un módulo de conversión de unidades, el inventario y los pedidos producirán errores aritméticos silenciosos.
5. **"Lote → Pedido" no es 1 a 1.** Un lote de café o cacao normalmente se puede *mezclar* (blend) con otros lotes o *dividirse* entre varios pedidos. El modelo debe soportar una relación muchos-a-muchos con cantidades parciales (`DetallePedido` referenciando `Lote` + cantidad), no un lote "consumido" por un único pedido.
6. **Certificaciones no están explícitas.** Orgánico, Fair Trade, Rainforest Alliance / UTZ, Comercio Justo son, en la práctica, uno de los principales requisitos comerciales (no solo legales) que exige un comprador europeo. Deben modelarse como entidad propia, asociable a Proveedor, Finca y/o Lote, con vigencia y documento soporte — encajan naturalmente en el "motor de requisitos" que ya se pidió en el punto 18 del prompt original.
7. **Reglamento UE contra la deforestación (EUDR).** El prompt pide, correctamente, no asumir el detalle legal. La implicación **arquitectónica** que sí puedo anticipar sin asumir la norma es: si aplica, se necesitará **geolocalización del punto o polígono de la finca de origen** y una fecha de corte de producción. Por eso el modelo de `Finca` debe incluir campos de coordenadas (lat/long) desde el MVP, aunque su uso normativo quede marcado como pendiente. ⚠ **Requiere validación normativa**: fecha de entrada en vigor aplicable a RiTech según su tamaño de empresa, código(s) arancelario(s) exactos de café y cacao cubiertos, y si aplica a la totalidad de las fincas proveedoras o solo a ciertos volúmenes.
8. **Protección de datos personales transfronteriza.** REMS almacenará datos de contacto de clientes europeos y los procesará desde Colombia. ⚠ **Requiere validación normativa**: si RiTech, por operar exclusivamente B2B con personas jurídicas europeas desde Colombia, cae dentro del alcance territorial del RGPD/GDPR, y qué obligaciones exactas de la Ley 1581 de 2012 (Colombia, habeas data) aplican a la transferencia internacional de estos datos. Mientras se valida, el sistema debe diseñarse ya con principios de minimización de datos y control de acceso (esto no depende de la respuesta normativa, es buena práctica de todas formas).
9. **Portales externos (Cliente Europeo, Proveedor/Productor) añaden una superficie de complejidad grande**: autenticación externa, control de qué puede ver cada tercero, internacionalización, y una superficie de ataque adicional expuesta a Internet. Mi recomendación: **no incluirlos en el MVP**. El 80% del valor ("el cliente sabe en qué va su pedido") se puede lograr en el MVP con notificaciones por correo y reportes/documentos compartidos por enlace, sin necesidad de que el cliente inicie sesión en el sistema.
10. **Auditoría no debería tratarse como "un módulo más".** Si se implementa como una pantalla aislada donde alguien registra manualmente lo que cambió, será inconsistente y quedará desactualizada. Debe ser un **mecanismo transversal** (interceptor/listener a nivel de framework) que registre automáticamente cualquier cambio en cualquier entidad relevante. Sí conserva una pantalla de consulta, pero la captura de datos no depende de que un módulo de negocio "decida" auditar.
11. **Falta un módulo de costeo de exportación** (flete internacional, seguro de carga, aranceles de destino, gastos portuarios, comisión de agencia de aduanas). Sin esto, Finanzas no puede calcular rentabilidad real por exportación, que es una de las preguntas de negocio típicas de este dominio.
12. **Conectividad rural.** El control de calidad y el registro de cosecha suelen ocurrir en fincas con conectividad limitada. No es un requisito del MVP, pero condiciona el diseño futuro (una futura app de campo debería considerarse offline-first). Lo dejo marcado como fase futura, no como riesgo a resolver ahora.
13. **Entidad certificadora colombiana no especificada.** El prompt no indica si el control de calidad/exportación pasa por Federación Nacional de Cafeteros, Almacenes Generales de Depósito, Fedecacao, ICA o INVIMA. ⚠ **Requiere validación normativa** — y adicionalmente **es un dato operativo que solo RiTech puede dar** (ver sección O), no algo que deba inventarse ni siquiera como supuesto de diseño.

### A.3 Riesgo de alcance del propio prompt

La lista original contempla 22–34 módulos, un motor de reglas normativas, portales externos para tres tipos de terceros, pagos, y documentación exhaustiva. Es una visión de producto correcta a 2–3 años, pero **no es un MVP** ni algo abordable por un equipo pequeño en un semestre académico. La sección M (Roadmap) y la definición de MVP en la sección C recortan esto de forma explícita y justificada — no por reducir ambición, sino porque un MVP sobredimensionado es la causa más común de que estos proyectos no lleguen a producción.

---

## B. Propuesta profesional del producto

**REMS** es un sistema de gestión interno (tipo ERP ligero especializado, *no* una plataforma multiempresa ni un marketplace) para uso del personal de RiTech SAS, con un módulo opcional de solo-consulta para clientes en fases posteriores.

**Propuesta de valor central:** convertir la trazabilidad de cada lote de café o cacao — desde la finca de origen hasta la entrega al cliente europeo — en información consultable en segundos, con un historial de auditoría inalterable, y en un checklist documental configurable por producto/país/tipo de operación que reemplace las hojas de cálculo y carpetas de correos que hoy gestionan este proceso manualmente.

**No es:**
- Una plataforma para múltiples exportadores (single-tenant).
- Una pasarela de pagos.
- Un sistema de comercio electrónico B2C.
- Un motor legal que tome decisiones automáticas de cumplimiento normativo (siempre asistivo, nunca bloqueante, salvo reglas que RiTech confirme explícitamente).

---

## C. Alcance

### Dentro del alcance (MVP + fase cercana)
Gestión maestra (usuarios/roles, clientes, proveedores, fincas, productos, certificaciones), lotes con estado, control de calidad, inventario por lote/bodega con unidades de medida, cotizaciones y pedidos con estados, exportaciones ligadas a pedidos con checklist documental configurable, gestión documental con vencimientos, logística/embarques, conciliación de pagos, trazabilidad consultable, auditoría transversal, reportes y dashboard operativo.

### Fuera del alcance inicial (explícitamente diferido)
- Portales externos con login para Cliente Europeo y Proveedor/Productor (fase futura).
- Pasarela de pagos con tarjeta / procesamiento PCI-DSS.
- Integración EDI real con aduanas (DIAN), navieras o agencias de carga.
- App móvil offline para captura de datos en finca.
- Motor normativo que bloquee operaciones automáticamente por ley.
- Multi-empresa / multi-tenant.
- Internacionalización completa (MVP en español; inglés se evalúa en fase 2 solo si hay portal de cliente).
- Analítica predictiva / machine learning.

---

## D. Actores

| Actor | Tipo | ¿Usuario del sistema en el MVP? |
|---|---|---|
| Administrador | Interno | Sí |
| Exportador (comercial) | Interno | Sí |
| Control de Calidad | Interno | Sí |
| Logística | Interno | Sí |
| Finanzas | Interno | Sí |
| Responsable documental | Interno (puede coincidir con Exportador en equipos pequeños) | Sí |
| Auditor | Interno o externo (contable/revisor) | Sí (solo lectura) |
| Proveedor/Productor | Externo | **No en MVP** — sus datos los captura el personal de RiTech; portal propio queda para fase futura |
| Cliente Europeo | Externo | **No en MVP** — recibe información por correo/enlace; portal propio queda para fase futura |

En un equipo pequeño es normal que una misma persona cubra varios roles (p. ej. Exportador + Responsable documental). El sistema debe permitir asignar múltiples roles a un mismo usuario desde el diseño de RBAC, en vez de asumir una persona por rol.

---

## E. Módulos priorizados

Se reorganizan y justifican cambios respecto a la lista original de 22 módulos.

| # | Módulo | Cambio respecto al original | Prioridad |
|---|---|---|---|
| 1 | Autenticación y autorización (RBAC) | Igual | MVP |
| 2 | Usuarios y roles | Igual | MVP |
| 3 | Clientes | Igual | MVP |
| 4 | Proveedores / Fincas | **Fusionado**: Finca es sub-entidad de Proveedor, no módulo independiente | MVP |
| 5 | Productos (+ Certificaciones) | Certificaciones incorporadas aquí como sub-entidad | MVP |
| 6 | Lotes | Igual, con soporte de mezcla/división | MVP |
| 7 | Control de calidad | Igual | MVP |
| 8 | Inventario (+ unidades de medida) | Se añade conversión de unidades | MVP |
| 9 | Comercial: Cotizaciones | **Nuevo módulo**, no estaba en la lista original | Fase 2 |
| 10 | Pedidos | Igual | MVP |
| 11 | Exportaciones | Igual | MVP |
| 12 | Documentos | Igual | MVP |
| 13 | Motor de requisitos de exportación y cumplimiento | **Fusión** de "Gestión de requisitos" + "Cumplimiento" (punto 21+22 originales) | MVP (versión simple) |
| 14 | Logística (incluye Embarques) | **Fusionado**: Embarque es entidad dentro de Logística | Fase 2 |
| 15 | Pagos (conciliación) | Redefinido como conciliación, no pasarela | Fase 2 |
| 16 | Costeo y rentabilidad | **Nuevo módulo**, no estaba en la lista original | Fase 2 |
| 17 | Trazabilidad | Igual — vista transversal sobre los módulos anteriores, no una tabla aislada | MVP |
| 18 | Auditoría | **Reclasificado** de "módulo de negocio" a mecanismo transversal + pantalla de consulta | MVP (motor) |
| 19 | Notificaciones | Igual (email en MVP; SMS/push queda para fase futura) | Fase 2 |
| 20 | Reportes | Igual | Fase 2 (básicos ya en MVP) |
| 21 | Dashboard | Igual | Fase 2 |
| 22 | Configuración | Igual | MVP (mínima) |
| — | Portal Proveedor / Portal Cliente | Diferido a fase futura | Futuro |

---

## F. Requisitos funcionales (RF) — primer catálogo

Formato completo para los requisitos núcleo del MVP; el resto del catálogo (RF-011 en adelante) se entrega en formato resumido y se detallará por completo en `docs/requirements/` durante el desarrollo de cada módulo, siguiendo la regla de trabajar por etapas.

### RF-001 — Autenticación de usuarios
- **Actor:** Todos los usuarios internos
- **Precondiciones:** El usuario existe y tiene una cuenta activa
- **Flujo principal:** El usuario ingresa correo/usuario y contraseña → el sistema valida credenciales → genera un token JWT → redirige al dashboard según su rol
- **Flujos alternativos:** Credenciales inválidas → mensaje de error genérico (sin indicar si el usuario existe o no, por seguridad); cuenta bloqueada tras N intentos fallidos → mensaje específico de bloqueo temporal
- **Resultado esperado:** Sesión autenticada con token válido y expiración definida
- **Prioridad:** Alta (MVP)

### RF-002 — Control de acceso basado en roles (RBAC)
- **Actor:** Sistema / Administrador
- **Precondiciones:** Usuario autenticado
- **Flujo principal:** Cada endpoint valida el token y el/los rol(es) del usuario contra los permisos requeridos antes de ejecutar la operación
- **Flujos alternativos:** Rol insuficiente → HTTP 403 con mensaje estándar de error (ver sección de gestión de errores)
- **Resultado esperado:** Ningún usuario puede ejecutar una acción fuera de los permisos de su(s) rol(es)
- **Prioridad:** Alta (MVP)

### RF-003 — Registro de proveedor y finca
- **Actor:** Exportador, Administrador
- **Precondiciones:** Usuario autenticado con permiso de gestión de proveedores
- **Flujo principal:** Se registra el proveedor con sus datos y al menos una finca asociada (nombre, ubicación, coordenadas si están disponibles, área cultivada)
- **Flujos alternativos:** Proveedor sin fincas asociadas → el sistema permite guardar el proveedor pero marca "sin finca registrada" en reportes de trazabilidad
- **Resultado esperado:** Proveedor y finca(s) quedan disponibles para asociar a lotes
- **Prioridad:** Alta (MVP)

### RF-004 — Registro de producto
- **Actor:** Exportador, Administrador
- **Precondiciones:** Usuario autenticado
- **Flujo principal:** Se registra un producto (café/cacao) con variedad, presentación y unidad de medida base
- **Flujos alternativos:** —
- **Resultado esperado:** Producto disponible para asociar a lotes y pedidos
- **Prioridad:** Alta (MVP)

### RF-005 — Registro de lote
- **Actor:** Exportador, Proveedor (dato capturado por Exportador en MVP)
- **Precondiciones:** Existen producto y finca de origen registrados
- **Flujo principal:** Se crea un lote asociado a producto + finca + fecha de cosecha/recepción + cantidad, en estado `REGISTRADO`
- **Flujos alternativos:** Cantidad ≤ 0 → el sistema rechaza el registro
- **Resultado esperado:** Lote creado, trazable desde su finca de origen
- **Prioridad:** Alta (MVP)

### RF-006 — Registro de control de calidad
- **Actor:** Control de Calidad
- **Precondiciones:** Lote existe en estado `REGISTRADO` o `EN_CONTROL`
- **Flujo principal:** Se registran resultados de inspección/análisis → el sistema cambia el estado del lote a `APROBADO` o `RECHAZADO` según el resultado ingresado
- **Flujos alternativos:** Resultado parcial/pendiente → el lote permanece en `EN_CONTROL`
- **Resultado esperado:** Estado del lote reflejado en inventario y trazabilidad
- **Prioridad:** Alta (MVP)

### RF-007 — Reserva de inventario al crear un pedido
- **Actor:** Exportador
- **Precondiciones:** Cliente existe; hay lote(s) `APROBADO` con cantidad disponible suficiente en la unidad solicitada
- **Flujo principal:** Al confirmar el pedido, el sistema reserva la cantidad del/los lote(s) seleccionados y actualiza el inventario disponible
- **Flujos alternativos:** Inventario insuficiente → el sistema rechaza la reserva y sugiere la cantidad máxima disponible
- **Resultado esperado:** Pedido creado con lote(s) reservados de forma consistente (sin sobreventa)
- **Prioridad:** Alta (MVP)

### RF-008 — Creación de exportación y checklist documental
- **Actor:** Exportador, Responsable documental
- **Precondiciones:** Pedido en estado `LISTO_PARA_EXPORTAR`
- **Flujo principal:** El sistema genera automáticamente el checklist de documentos aplicable según producto + país destino + tipo de operación (configurado en el motor de requisitos) → cada documento inicia en estado `PENDIENTE`
- **Flujos alternativos:** No existe configuración de requisitos para esa combinación producto/país → el sistema lo marca como `SIN_CONFIGURAR` y notifica al Responsable documental para definirla manualmente (nunca bloquea silenciosamente)
- **Resultado esperado:** Exportación creada con checklist visible y su estado de avance
- **Prioridad:** Alta (MVP)

### RF-009 — Carga de documentos
- **Actor:** Responsable documental
- **Precondiciones:** Exportación existe con checklist generado
- **Flujo principal:** Se sube el archivo asociado a un ítem del checklist → cambia su estado a `CUMPLIDO`
- **Flujos alternativos:** Formato de archivo no permitido → error de validación; documento con fecha de vencimiento → el sistema calcula y muestra la fecha de expiración
- **Resultado esperado:** Documento asociado, versionado y consultable
- **Prioridad:** Alta (MVP)

### RF-010 — Consulta de trazabilidad de un lote
- **Actor:** Todos los roles internos, Auditor
- **Precondiciones:** El lote existe
- **Flujo principal:** El usuario consulta un lote y el sistema arma la línea de tiempo completa: finca de origen → controles de calidad → movimientos de inventario → pedido(s) que lo usan → exportación → embarque → cliente
- **Flujos alternativos:** Lote sin exportación asociada aún → la línea de tiempo se muestra parcial, sin error
- **Resultado esperado:** Vista única y cronológica de todo el historial del lote
- **Prioridad:** Alta (MVP)

### Catálogo resumido — RF-011 a RF-030

| ID | Nombre | Actor principal | Prioridad |
|---|---|---|---|
| RF-011 | Gestión de clientes (alta/edición/consulta) | Exportador | MVP |
| RF-012 | Gestión de usuarios y asignación de roles | Administrador | MVP |
| RF-013 | Cambio de estado de pedido con validación de transición | Exportador | MVP |
| RF-014 | Cambio de estado de lote con validación de transición | Control de Calidad | MVP |
| RF-015 | Registro de certificaciones de finca/proveedor/lote | Exportador | MVP |
| RF-016 | Conversión entre unidades de medida (kg, sacos, quintales) | Sistema | MVP |
| RF-017 | Registro de embarque y datos de transporte | Logística | Fase 2 |
| RF-018 | Actualización de estado de tránsito del embarque | Logística | Fase 2 |
| RF-019 | Registro y conciliación de pagos recibidos | Finanzas | Fase 2 |
| RF-020 | Cálculo de costeo de exportación (flete, seguro, aranceles) | Finanzas | Fase 2 |
| RF-021 | Configuración de requisitos por producto/país/operación | Administrador / Responsable documental | MVP |
| RF-022 | Alertas de documentos próximos a vencer | Sistema (notificación) | Fase 2 |
| RF-023 | Notificación por correo de cambios de estado de pedido/exportación | Sistema | Fase 2 |
| RF-024 | Generación de reportes (exportaciones por período/país/producto) | Finanzas, Administrador | Fase 2 |
| RF-025 | Dashboard operativo con indicadores clave | Todos los roles internos | Fase 2 |
| RF-026 | Consulta de historial de auditoría por entidad | Auditor, Administrador | MVP |
| RF-027 | Cotización previa a pedido con precio de referencia | Exportador | Fase 2 |
| RF-028 | Búsqueda y filtrado avanzado de lotes/pedidos/exportaciones | Todos los roles internos | MVP |
| RF-029 | Exportación de reportes a PDF/Excel | Finanzas, Administrador | Fase 2 |
| RF-030 | Gestión de configuración general del sistema (catálogos, parámetros) | Administrador | MVP |

---

## G. Requisitos no funcionales (RNF) — primer catálogo

Cada valor propuesto incluye su justificación; ninguno es arbitrario.

| ID | Categoría | Requisito | Justificación |
|---|---|---|---|
| RNF-001 | Seguridad | Contraseñas almacenadas con hashing BCrypt (factor de costo ≥ 10) | Estándar de facto en Spring Security; factor 10 balancea seguridad y tiempo de cómputo en hardware típico de 2026 |
| RNF-002 | Seguridad | Tokens JWT con expiración ≤ 30 minutos y renovación mediante refresh token | Limita la ventana de uso de un token robado sin forzar reautenticación constante |
| RNF-003 | Seguridad | Todo tráfico servido exclusivamente sobre HTTPS/TLS 1.2+ | Los datos incluyen información comercial y de clientes; TLS 1.2+ es el mínimo aceptado por navegadores y proveedores cloud actuales |
| RNF-004 | Seguridad | Validación de entrada en frontend y backend (nunca confiar solo en el cliente) | Previene inyección SQL/XSS; el backend es la última línea de defensa real |
| RNF-005 | Auditoría | Todo cambio en entidades de negocio (crear/editar/eliminar) registra usuario, fecha, valor anterior y nuevo | Requisito explícito de trazabilidad del negocio (sección 16 del prompt) |
| RNF-006 | Rendimiento | Consultas de trazabilidad de un lote deben responder en ≤ 2 s con un volumen de hasta ~50.000 lotes históricos | Volumen realista para una pyme exportadora en varios años de operación; 2 s es el umbral habitual de percepción de "respuesta inmediata" en apps de gestión |
| RNF-007 | Disponibilidad | Objetivo de disponibilidad 99% en horario laboral colombiano (no 24/7 crítico) | REMS es un sistema interno de una pyme, no un servicio de misión crítica 24/7; exigir 99.9% sería sobreingeniería y costo innecesario en esta etapa |
| RNF-008 | Escalabilidad | La arquitectura debe soportar crecimiento del catálogo de clientes/proveedores/lotes sin rediseño de esquema (uso de paginación e índices desde el MVP) | Evita que el crecimiento normal del negocio obligue a reescribir el sistema |
| RNF-009 | Mantenibilidad | Cobertura de pruebas unitarias ≥ 70% en capa de servicios (lógica de negocio) | Cubre la lógica crítica (transiciones de estado, reservas de inventario) sin exigir 100%, que suele ser contraproducente en un equipo pequeño |
| RNF-010 | Usabilidad | Formularios críticos (pedido, lote, exportación) deben poder completarse por un usuario ya capacitado en ≤ 5 minutos | Los usuarios internos no son técnicos; la usabilidad se mide contra el flujo real de trabajo, no contra estándares genéricos de UX |
| RNF-011 | Accesibilidad | Interfaz cumple criterios WCAG 2.1 nivel AA en contraste y navegación por teclado | Nivel AA es el estándar razonable para software empresarial interno, sin el sobrecosto de AAA |
| RNF-012 | Compatibilidad | Frontend soportado en las dos últimas versiones mayores de Chrome, Edge y Firefox | Cubre el entorno realista de una oficina/pyme sin comprometerse a navegadores legados |
| RNF-013 | Respaldo | Copias de seguridad diarias automáticas de la base de datos, retenidas 30 días | Estándar mínimo razonable para datos comerciales que no son de misión crítica en tiempo real, pero sí de alto valor histórico |
| RNF-014 | Recuperación | RPO ≤ 24 horas, RTO ≤ 8 horas laborales | Consistente con el respaldo diario (RNF-013) y con que el sistema no es 24/7 crítico (RNF-007) |
| RNF-015 | Privacidad | Datos personales de clientes/contactos accesibles solo a roles con necesidad de conocerlos (principio de mínimo privilegio) | Buena práctica aplicable independientemente del resultado de la validación normativa GDPR/Habeas Data (ver sección A.2, punto 8) |
| RNF-016 | Integridad | Restricciones de integridad referencial a nivel de base de datos (no solo en la aplicación) | Evita estados inconsistentes aunque exista un error de programación en la capa de servicios |
| RNF-017 | Observabilidad | Registro estructurado (logs) de errores y operaciones críticas, con correlación por request-id | Permite depurar incidentes en producción sin exponer información sensible en los logs |
| RNF-018 | Gestión de secretos | Ninguna credencial, clave o secreto en el código fuente; uso de variables de entorno / gestor de secretos | Requisito explícito de la sección 29 del prompt original; también buena práctica OWASP |
| RNF-019 | Portabilidad | El sistema debe poder ejecutarse completo en un entorno local vía Docker Compose | Facilita evaluación académica, onboarding de nuevos desarrolladores y pruebas locales sin depender de infraestructura cloud |
| RNF-020 | Manejo de archivos | Validación de tipo MIME real (no solo extensión) y límite de tamaño por documento cargado | Previene subida de archivos maliciosos disfrazados de PDF/imagen (requisito OWASP de manejo seguro de archivos) |

---

## H. Historias de usuario — primera versión

| ID | Historia | Prioridad | Dependencias |
|---|---|---|---|
| HU-001 | Como **Administrador**, quiero crear usuarios y asignarles uno o más roles, para controlar quién accede a cada módulo. | Alta | RF-001, RF-002 |
| HU-002 | Como **Exportador**, quiero registrar un proveedor y su(s) finca(s), para poder asociar lotes a un origen verificable. | Alta | RF-003 |
| HU-003 | Como **Exportador**, quiero registrar un lote asociado a un producto y una finca, para iniciar su trazabilidad. | Alta | RF-004, RF-005 |
| HU-004 | Como **Control de Calidad**, quiero registrar el resultado de inspección de un lote, para que solo los lotes aprobados puedan reservarse en pedidos. | Alta | RF-006 |
| HU-005 | Como **Exportador**, quiero crear un pedido seleccionando cliente y lote(s) disponibles, para reservar inventario de forma consistente. | Alta | RF-007 |
| HU-006 | Como **Exportador**, quiero que el sistema me indique qué documentos exige la combinación producto/país de destino, para no descubrir documentación faltante a último momento. | Alta | RF-008, RF-021 |
| HU-007 | Como **Responsable documental**, quiero subir un documento y asociarlo a un ítem del checklist de una exportación, para dejar evidencia de cumplimiento. | Alta | RF-009 |
| HU-008 | Como **cualquier rol interno**, quiero consultar la línea de tiempo completa de un lote, para responder en segundos de dónde viene y a dónde fue un producto. | Alta | RF-010 |
| HU-009 | Como **Auditor**, quiero consultar quién modificó un registro, cuándo y qué cambió, para verificar la integridad de la información. | Alta | RNF-005, RF-026 |
| HU-010 | Como **Logística**, quiero registrar un embarque asociado a una exportación, para dar seguimiento a su tránsito hasta el cliente. | Media | RF-017 (Fase 2) |
| HU-011 | Como **Finanzas**, quiero conciliar un pago recibido contra una factura de exportación, para conocer el estado de cobro real. | Media | RF-019 (Fase 2) |
| HU-012 | Como **Administrador**, quiero configurar qué documentos son obligatorios para una combinación producto + país + tipo de operación, sin que quede fijo en el código, para poder ajustarlo cuando cambien las condiciones comerciales o normativas. | Alta | RF-021 |
| HU-013 | Como **Exportador**, quiero recibir una alerta cuando un documento esté próximo a vencer, para renovarlo antes de que bloquee una exportación. | Media | RF-022 (Fase 2) |
| HU-014 | Como **gerencia (Administrador/Finanzas)**, quiero ver un panel con exportaciones activas, pedidos pendientes y documentos vencidos, para tomar decisiones sin recorrer módulo por módulo. | Media | RF-025 (Fase 2) |
| HU-015 | Como **Exportador**, quiero que el sistema impida transiciones de estado inválidas en un pedido (por ejemplo, pasar de `CREADO` directo a `EMBARCADO`), para que el flujo de trabajo real quede reflejado con precisión. | Alta | RF-013 |

**Ejemplo de criterios de aceptación (HU-005):**

```
Dado que existe un lote en estado APROBADO con cantidad disponible suficiente,
Cuando el Exportador crea un pedido solicitando una cantidad menor o igual a la disponible,
Entonces el sistema reserva esa cantidad del lote y reduce el inventario disponible en consecuencia.

Dado que un lote tiene menos cantidad disponible que la solicitada,
Cuando el Exportador intenta crear el pedido,
Entonces el sistema rechaza la operación e informa la cantidad máxima disponible.
```

---

## I. Arquitectura recomendada

**Decisión: monolito modular por capas, con principios de puertos y adaptadores solo en los puntos de integración externa.** No microservicios, no hexagonal "puro" en toda la aplicación.

**Por qué no microservicios:** el sistema es single-tenant, lo opera un equipo pequeño, y no hay hoy ninguna razón de escalabilidad, despliegue independiente o equipos separados que lo justifique. Microservicios añadirían complejidad operativa (orquestación, comunicación entre servicios, consistencia eventual) sin ningún beneficio real en esta etapa — sería sobreingeniería, exactamente lo que el prompt original pide evitar.

**Por qué no hexagonal "puro" en todo el sistema:** aplicar puertos/adaptadores estrictos a cada entidad de negocio agrega una capa de abstracción (interfaces + implementaciones) que no se justifica cuando hay un único adaptador real (PostgreSQL) para la mayoría de los casos. Sí se aplica el patrón donde tiene valor real: **almacenamiento de documentos** (interfaz `DocumentStorage` con implementación local en el MVP, reemplazable por S3/MinIO sin tocar el resto del sistema) y **envío de notificaciones** (interfaz `NotificationSender`, implementación email en el MVP).

**Organización interna (monolito modular / *package by feature*):**

```
com.ritech.rems
├── auth/          (autenticación, JWT, RBAC)
├── users/
├── clients/
├── suppliers/     (incluye Finca como sub-paquete)
├── products/       (incluye Certificaciones)
├── lots/
├── quality/
├── inventory/
├── orders/
├── exports/
├── documents/
├── compliance/     (motor de requisitos configurable)
├── logistics/
├── payments/
├── audit/          (transversal — interceptor + repositorio de eventos)
├── notifications/
├── reports/
└── shared/          (DTOs comunes, manejo de errores, configuración)
```

Cada paquete sigue capas internas `controller → service → repository → domain`. Esto da modularidad real (bajo acoplamiento entre dominios) sin la complejidad operativa de servicios distribuidos, y **permite extraer un módulo a microservicio en el futuro si algún día hay una razón de negocio concreta** (patrón *strangler fig*), sin haber pagado ese costo por adelantado.

**Auditoría** se implementa como componente transversal (Hibernate Envers o un listener JPA propio + tabla de eventos), no como lógica repetida en cada servicio.

---

## J. Stack tecnológico

| Capa | Tecnología | Nota |
|---|---|---|
| Backend | Java + Spring Boot, Spring Security, Spring Data JPA, Hibernate, JWT | Confirmado según lo solicitado |
| Migraciones de BD | **Flyway** | No estaba en la lista original, pero es imprescindible: sin control de versiones del esquema, la base de datos y el código se desincronizan de forma silenciosa. Se añade como requisito, no como opción |
| Base de datos | PostgreSQL | Confirmado — buen soporte de tipos JSON (útil para el motor de requisitos configurable) e índices geoespaciales (`PostGIS`, opcional a futuro si se confirma la necesidad de EUDR) |
| Almacenamiento de documentos | Sistema de archivos local en MVP, tras interfaz `DocumentStorage` | Permite migrar a almacenamiento tipo S3/MinIO sin refactorizar el resto del sistema |
| Frontend | React + TypeScript | Confirmado |
| Documentación API | OpenAPI/Swagger vía springdoc-openapi | Confirmado |
| Testing backend | JUnit 5, Mockito, Testcontainers (para pruebas de integración contra PostgreSQL real) | Se añade Testcontainers: probar contra una base H2 en memoria oculta bugs específicos de PostgreSQL |
| DevOps | Docker, Docker Compose, Git, GitHub Actions | Confirmado |

No se recomienda introducir en esta etapa: colas de mensajería (Kafka/RabbitMQ), Redis, ni Kubernetes — ninguno tiene un caso de uso real en el MVP y todos añaden costo operativo. Se reevaluarán si el roadmap de integraciones futuras (sección M) lo justifica.

---

## K. Estructura profesional del repositorio

Se ajusta la propuesta original: se añade `docs/decisions/` (Architecture Decision Records — ADRs), práctica estándar en proyectos serios para dejar constancia de *por qué* se tomó cada decisión (por ejemplo, "por qué no microservicios"), y se aclara que `tests/` es solo para pruebas end-to-end/de contrato, ya que las pruebas unitarias e de integración de Java conviven con el código fuente por convención (`src/test/java`).

```
REMS/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CHANGELOG.md
├── .gitignore
├── .env.example
├── docker-compose.yml
│
├── docs/
│   ├── requirements/     (RF, RNF, HU, casos de uso)
│   ├── architecture/     (arquitectura general, backend, frontend, seguridad)
│   ├── decisions/        (ADRs numerados)
│   ├── uml/               (PlantUML: casos de uso, clases, secuencia, componentes, despliegue)
│   ├── api/               (openapi.yaml exportado)
│   ├── database/         (modelo ER, diccionario de datos)
│   └── business/         (glosario del dominio café/cacao, motor de requisitos)
│
├── backend/               (Spring Boot, package-by-feature, ver sección I)
│
├── frontend/               (React + TypeScript, feature folders)
│
├── database/               (migraciones Flyway, datos semilla ficticios)
│
├── tests/                   (pruebas end-to-end / de contrato de API)
│
└── .github/
    ├── workflows/           (CI: build, test, lint)
    ├── ISSUE_TEMPLATE/
    └── pull_request_template.md
```

**Glosario del dominio (`docs/business/glossary.md`)** se añade como documento explícito no solicitado originalmente: términos como "pergamino", "excelso", "quintal", "FOB/CIF", "carga" tienen significado técnico específico en el negocio cafetero/cacaotero y deben quedar definidos una sola vez para que código, base de datos y documentación usen el mismo vocabulario (importante también de cara a un jurado académico que no sea del sector).

---

## L. Documentación a producir

1. `README.md` (raíz) — visión general, instalación, ejecución.
2. `docs/requirements/` — catálogos completos RF, RNF, HU, casos de uso (esta primera versión se ampliará etapa por etapa).
3. `docs/architecture/overview.md` — arquitectura general con justificación (ampliación de la sección I).
4. `docs/decisions/ADR-000x-*.md` — decisiones clave (no-microservicios, no-portal-externo-en-MVP, pagos-como-conciliación, etc.).
5. `docs/database/data-model.md` — modelo entidad-relación y diccionario de datos.
6. `docs/uml/*.puml` — diagramas PlantUML (a producir en la etapa de Arquitectura/BD, no en esta).
7. `docs/api/openapi.yaml` — contrato de API (a producir en la etapa de Backend).
8. `docs/business/glossary.md` — glosario del dominio.
9. `SECURITY.md` — política de reporte de vulnerabilidades y prácticas aplicadas.
10. `CONTRIBUTING.md` — flujo de ramas, Conventional Commits, checklist de PR.

---

## M. Roadmap

| Fase | Contenido | Entregables |
|---|---|---|
| 1 — Análisis y diseño | Este documento + validación con RiTech (sección O respondida) + catálogo RF/RNF/HU completo | Documento de análisis aprobado |
| 2 — Arquitectura y base de datos | Diagramas UML (clases, componentes, despliegue), modelo ER definitivo, script SQL inicial, ADRs | `docs/architecture/`, `docs/database/`, migraciones Flyway iniciales |
| 3 — Backend núcleo | Auth/RBAC, datos maestros (usuarios, clientes, proveedores/fincas, productos, lotes), auditoría transversal | API funcional para módulos MVP básicos, pruebas unitarias |
| 4 — Backend de proceso | Calidad, inventario, pedidos, exportaciones, motor de requisitos, documentos | API completa del MVP |
| 5 — Frontend MVP | Interfaces para todos los módulos MVP, dashboard básico | Frontend funcional consumiendo la API |
| 6 — Integración y pruebas | Pruebas de integración end-to-end, Testcontainers, carga de datos ficticios | Suite de pruebas, entorno Docker Compose funcional |
| 7 — Seguridad y hardening | Revisión OWASP, rate limiting, manejo de errores global, gestión de secretos | Checklist de seguridad cumplido |
| 8 — Documentación y entrega | README final, documentación de arquitectura y API, video/demo si aplica | Repositorio listo para evaluación/presentación |
| 9 — Fase futura | Portal cliente/proveedor, pagos con pasarela, integraciones EDI, app de campo offline | Fuera del alcance de este ciclo |

---

## N. Riesgos

| Categoría | Riesgo | Mitigación propuesta |
|---|---|---|
| Técnico | Condiciones de carrera al reservar inventario con usuarios concurrentes (sobreventa de un lote) | Bloqueo optimista/pesimista a nivel de base de datos en la operación de reserva (RF-007) |
| Técnico | Migraciones de esquema descoordinadas entre desarrolladores | Flyway obligatorio desde el primer commit del backend |
| Operativo | Baja calidad de datos maestros (fincas/proveedores mal cargados) invalida la trazabilidad | Validaciones de captura obligatorias + proceso de carga inicial supervisado, no solo importación masiva sin revisión |
| Operativo | Adopción: usuarios no técnicos de campo perciben el sistema como una carga adicional | Mantener formularios simples (RNF-010) y no exigir captura directa por parte de Proveedor/Productor en el MVP |
| Legal/normativo | Reglas de EUDR, requisitos fito/zoosanitarios o de protección de datos asumidas incorrectamente | Todo lo no confirmado queda marcado ⚠ *Requiere validación normativa* y el motor de requisitos es configurable, no codificado |
| Legal/normativo | Cambio de normativa después de configurado el checklist | El motor de requisitos permite versionar y actualizar reglas sin despliegue de código |
| Seguridad | Exposición de documentos sensibles (contratos, facturas) por control de acceso deficiente | RBAC aplicado también a nivel de documento/exportación, no solo de módulo |
| Seguridad | Backups inexistentes o no probados | RNF-013/014 exigen respaldo diario y prueba periódica de restauración |
| Proyecto | Alcance original (34 módulos) es inabordable para un equipo pequeño en el tiempo disponible | MVP recortado explícitamente en la sección C; el resto queda en el roadmap como fases futuras, no eliminado del todo |
| Proyecto | Dependencia de respuestas de RiTech (sección O) para decisiones de arquitectura de datos (p. ej. mono/multi-empresa) | Se documentan los supuestos usados mientras no hay respuesta, para poder revisarlos sin rehacer el diseño desde cero |

---

## O. Preguntas para RiTech SAS

Agrupadas por impacto en el diseño, de mayor a menor urgencia.

**Modelo de negocio**
1. ¿REMS será de uso exclusivo de RiTech SAS, o existe intención de que en el futuro otras empresas exportadoras lo usen (multi-empresa)? Esto determina si el modelo de datos debe aislar información por organización desde ahora.
2. ¿Los Proveedores/Productores son personas o fincas con las que RiTech tiene relación directa y continua, o intermediarios/cooperativas que agregan producto de varias fincas?

**Comercial y pagos**
3. ¿Los pagos de clientes se reciben por transferencia bancaria internacional (SWIFT) u otro medio? ¿REMS debe *procesar* pagos o solo *registrar/conciliar* lo que ya se recibió por fuera del sistema?
4. ¿Los precios se fijan de forma independiente por contrato, o se referencian contra un precio de bolsa (por ejemplo, contrato "C" de café en ICE, o cacao en ICE Londres/Nueva York)?
5. ¿En qué moneda(s) se factura habitualmente (USD, EUR)?
6. ¿Qué Incoterms utiliza RiTech normalmente (FOB, CIF, EXW, otro)?

**Calidad, unidades y certificaciones**
7. ¿Qué unidades de medida usa RiTech en la práctica (sacos de 60/70 kg, quintales, toneladas)? ¿Hay una unidad estándar interna?
8. ¿Qué certificaciones maneja RiTech o sus proveedores actualmente (orgánico, Fair Trade, Rainforest Alliance, otra)? ¿Son solicitadas por los clientes o ya las posee la empresa?
9. ¿Quién realiza el control de calidad hoy — personal propio de RiTech, un laboratorio externo, o una entidad como la Federación Nacional de Cafeteros / Fedecacao?

**Documentación y cumplimiento**
10. ¿Cuáles son, hoy, los documentos que RiTech efectivamente prepara para una exportación típica (factura comercial, lista de empaque, certificado de origen, certificado fitosanitario, otros)? Esta lista real es la base del motor de requisitos configurable — no se inventará.
11. ¿RiTech ya identificó si el Reglamento UE de deforestación (EUDR) le aplica directamente, y si existe un plazo o umbral conocido? Si no, ¿hay un asesor legal/gremial (Federación Nacional de Cafeteros, Fedecacao, Procolombia) con quien validar esto antes de convertirlo en regla del sistema?
12. ¿RiTech tiene actualmente algún tratamiento formal de datos personales de clientes europeos (política de privacidad, contrato con cláusulas de protección de datos)?

**Logística**
13. ¿RiTech contrata directamente el transporte marítimo/agencia de carga, o trabaja con un agente de aduanas que gestiona esa parte? ¿Hasta qué punto necesita REMS reflejar el detalle logístico (contenedor, naviera, puerto) versus solo el estado general del embarque?

**Usuarios y operación**
14. ¿Cuántas personas usarían el sistema en el día a día, y qué roles cubre cada una hoy (para dimensionar si algunos roles del diseño deben fusionarse)?
15. ¿Los Proveedores/Productores tienen acceso a computador/internet de forma habitual, o toda su información la captura el personal de RiTech?
16. ¿Existe hoy algún sistema, hoja de cálculo o proceso que RiTech quiera que REMS reemplace explícitamente, del cual podamos partir como referencia de los datos reales que se manejan?

**Prioridad del MVP**
17. De los módulos propuestos en la sección E, ¿hay alguno que RiTech considere imprescindible desde el primer día y que aquí se haya clasificado como "Fase 2" (por ejemplo, pagos, logística detallada)?

---

## P. Conclusión y siguiente paso

Este documento cierra la etapa de **Análisis**. Antes de pasar a **Arquitectura y Base de Datos** (Fase 2 del roadmap), lo razonable es:

1. Revisar este documento y decirme qué ajustar, qué confirmar y qué descartar.
2. Responder las preguntas de la sección O que estén a su alcance (las que no, quedan marcadas como pendientes y no bloquean el avance — se diseñará de forma configurable donde haya incertidumbre).
3. Confirmar el recorte de MVP de la sección C, o ajustarlo.

Con eso resuelto, la Fase 2 producirá: diagramas UML (casos de uso, clases, componentes, despliegue) coherentes entre sí, el modelo entidad-relación definitivo y el script SQL inicial — sin escribir todavía código de backend, siguiendo el orden de trabajo por etapas solicitado.

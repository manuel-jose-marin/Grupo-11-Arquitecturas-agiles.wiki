<h1>ASR-SEC — Historias de Arquitectura de Seguridad</h1>
<p><strong>Proyecto:</strong> TravelHub — Transformación Digital de la Plataforma de Reservas Hoteleras<br>
<strong>Módulo:</strong> 6 — Seguridad<br>
<strong>Sprint:</strong> 2<br>
<strong>Grupo:</strong> 11<br>
<strong>Formato:</strong> <code>Como — Cuando — En — Quiero — Para — Esto debe suceder</code></p>
<hr>
<h2>Índice</h2>
<h3>Usuario 1: Viajero Registrado Malintencionado</h3>

ID | Historia | STRIDE | Atributo
-- | -- | -- | --
ASR-SEC-01 | Autenticación reforzada ante acceso sospechoso | Suplantación | Confidencialidad
ASR-SEC-02 | Cifrado extremo a extremo de datos financieros en tránsito | Divulgar Información | Confidencialidad
ASR-SEC-03 | Integridad de parámetros de reserva en tránsito | Alteración | Integridad
ASR-SEC-04 | Trazabilidad irrefutable de transacciones de pago | Repudio | Integridad
ASR-SEC-05 | Control de acceso estricto a recursos de otros usuarios (anti-IDOR) | Elevación de Privilegios | Confidencialidad
ASR-SEC-06 | Protección del inventario ante reservas provisionales masivas | Denegación de Servicio | Disponibilidad / Integridad


<hr>
<p><em>Universidad de los Andes — MISW4202 — 2026-11 — Grupo 11</em></p></body></html># ASR-SEC — Historias de Arquitectura de Seguridad

**Proyecto:** TravelHub — Transformación Digital de la Plataforma de Reservas Hoteleras  
**Módulo:** 6 — Seguridad  
**Sprint:** 2  
**Grupo:** 11  
**Formato:** `Como — Cuando — En — Quiero — Para — Esto debe suceder`

---

## Índice

### Usuario 1: Viajero Registrado Malintencionado
| ID | Historia | STRIDE | Atributo |
|---|---|---|---|
| [[ASR-SEC-01](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-01)](#asr-sec-01) | Autenticación reforzada ante acceso sospechoso | Suplantación | Confidencialidad |
| [[ASR-SEC-02](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-02)](#asr-sec-02) | Cifrado extremo a extremo de datos financieros en tránsito | Divulgar Información | Confidencialidad |
| [[ASR-SEC-03](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-03)](#asr-sec-03) | Integridad de parámetros de reserva en tránsito | Alteración | Integridad |
| [[ASR-SEC-04](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-04)](#asr-sec-04) | Trazabilidad irrefutable de transacciones de pago | Repudio | Integridad |
| [[ASR-SEC-05](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-05)](#asr-sec-05) | Control de acceso estricto a recursos de otros usuarios (anti-IDOR) | Elevación de Privilegios | Confidencialidad |
| [[ASR-SEC-06](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-06)](#asr-sec-06) | Protección del inventario ante reservas provisionales masivas | Denegación de Servicio | Disponibilidad / Integridad |

### Usuario 2: Administrador de Hotel Asociado Deshonesto
| ID | Historia | STRIDE | Atributo |
|---|---|---|---|
| [[ASR-SEC-07](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-07)](#asr-sec-07) | Autenticación multifactor obligatoria para acceso administrativo | Suplantación | Confidencialidad |
| [[ASR-SEC-08](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-08)](#asr-sec-08) | Validación criptográfica de mensajes de sincronización PMS | Alteración | Integridad |
| [[ASR-SEC-09](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-09)](#asr-sec-09) | Registro inmutable de confirmaciones de reserva con firma digital | Repudio | Integridad |
| [[ASR-SEC-10](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-10)](#asr-sec-10) | Aislamiento de datos por propiedad en el portal estratégico | Divulgar Información | Confidencialidad |
| [[ASR-SEC-11](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-11)](#asr-sec-11) | Rate limiting y circuit breaker en sincronización PMS masiva | Denegación de Servicio | Disponibilidad / Integridad |
| [[ASR-SEC-12](https://claude.ai/chat/140101e2-9a9e-4b86-9a57-0c275c0d501e#asr-sec-12)](#asr-sec-12) | Control de modificación de comisiones con aprobación auditada | Elevación de Privilegios | Integridad |

---

## Usuario 1: Viajero Registrado Malintencionado

> Usuario final con cuenta activa en TravelHub que, de forma deliberada o aprovechando vulnerabilidades del sistema, busca obtener ventajas indebidas: acceder a reservas ajenas, modificar precios, duplicar transacciones de pago o escalar privilegios para consultar información de otros viajeros o propiedades.

---

### ASR-SEC-01

**Autenticación reforzada ante acceso sospechoso**

| Campo | Descripción |
|---|---|
| **Atributo** | Confidencialidad |
| **STRIDE** | Suplantación |
| **Como** | viajero legítimo de TravelHub |
| **Cuando** | intento iniciar sesión desde un dispositivo, ubicación o dirección IP no reconocidos previamente en mi historial de accesos |
| **En** | el sistema de autenticación de TravelHub, operando en condiciones normales de producción |
| **Quiero** | que el sistema exija un segundo factor de autenticación (código OTP enviado a mi correo o SMS registrado) antes de conceder acceso a mi cuenta, reservas e información de pago, y que bloquee la sesión tras cinco intentos fallidos consecutivos |
| **Para** | garantizar que un atacante que haya robado o adivinado mis credenciales no pueda suplantar mi identidad ni acceder a mi historial de reservas, datos tokenizados de tarjeta ni preferencias personales |
| **Esto debe suceder** | el 100% de los intentos de inicio de sesión que presenten señales de contexto inusual (ubicación nueva, dispositivo desconocido, IP de alto riesgo) |

---

### ASR-SEC-02

**Cifrado extremo a extremo de datos financieros en tránsito**

| Campo | Descripción |
|---|---|
| **Atributo** | Confidencialidad |
| **STRIDE** | Divulgar Información |
| **Como** | viajero legítimo de TravelHub |
| **Cuando** | envío mis datos de pago (número de tarjeta, CVV, fecha de vencimiento) desde el navegador o la app móvil hacia el servicio de pagos de TravelHub durante el proceso de checkout |
| **En** | el canal de comunicación entre el cliente y el microservicio de pagos de TravelHub, en operación normal |
| **Quiero** | que toda la transmisión se realice cifrada bajo TLS 1.2 o superior, que los datos de tarjeta sean tokenizados en el cliente antes de enviarse, y que el servidor rechace cualquier conexión que no cumpla con estos estándares |
| **Para** | impedir que un atacante que explote endpoints enumerables o parámetros predecibles en la API pueda interceptar o leer mis datos financieros sensibles durante la transmisión |
| **Esto debe suceder** | el 100% de las transacciones de pago procesadas en la plataforma |

---

### ASR-SEC-03

**Integridad de parámetros de reserva en tránsito**

| Campo | Descripción |
|---|---|
| **Atributo** | Integridad |
| **STRIDE** | Alteración |
| **Como** | viajero legítimo de TravelHub |
| **Cuando** | envío una solicitud de creación o modificación de reserva (tarifa, número de habitación, fechas, política de cancelación) desde mi navegador o app móvil hacia el servidor de TravelHub |
| **En** | el canal HTTP/HTTPS entre el cliente y el microservicio de reservas, en condiciones normales de operación |
| **Quiero** | que el sistema firme criptográficamente los parámetros críticos de la transacción en el origen y los verifique en el servidor antes de persistir cualquier cambio, rechazando solicitudes cuya firma no coincida |
| **Para** | garantizar que ningún actor intermedio pueda modificar la tarifa, el tipo de habitación, las fechas o las políticas de cancelación durante el tránsito, ni inyectar parámetros maliciosos en la API de reservas |
| **Esto debe suceder** | el 100% de las solicitudes de creación y modificación de reservas |

---

### ASR-SEC-04

**Trazabilidad irrefutable de transacciones de pago**

| Campo | Descripción |
|---|---|
| **Atributo** | Integridad |
| **STRIDE** | Repudio |
| **Como** | TravelHub como plataforma procesadora de pagos |
| **Cuando** | un viajero autenticado confirma y autoriza el pago de una reserva |
| **En** | el servicio de pagos de TravelHub, integrado con los proveedores Stripe, Mercado Pago, OpenPay y PayPal, en operación normal |
| **Quiero** | que el sistema genere y almacene de forma inmutable un registro de auditoría firmado que incluya la identidad autenticada del usuario, timestamp exacto, dirección IP, huella del dispositivo, monto, moneda y referencia de transacción del proveedor de pago |
| **Para** | poder demostrar de forma irrefutable que el usuario autenticado fue quien autorizó el pago, impidiendo que un viajero inicie contracargos fraudulentos alegando no haber realizado la transacción |
| **Esto debe suceder** | el 100% de las transacciones de pago procesadas, exitosas o fallidas, en la plataforma |

---

### ASR-SEC-05

**Control de acceso estricto a recursos de otros usuarios (anti-IDOR)**

| Campo | Descripción |
|---|---|
| **Atributo** | Confidencialidad |
| **STRIDE** | Elevación de Privilegios |
| **Como** | viajero registrado de TravelHub |
| **Cuando** | realizo cualquier solicitud a la API REST de la plataforma (consulta de reservas, historial, datos de perfil, información de check-in/out) |
| **En** | la capa de autorización de los microservicios de TravelHub, en condiciones normales de operación |
| **Quiero** | que el sistema valide en cada petición no solo que el token JWT sea auténtico y vigente, sino también que el recurso solicitado pertenezca al usuario del token, rechazando con HTTP 403 cualquier intento de acceso a reservas, nombres, documentos o habitaciones de otros viajeros mediante parámetros manipulados o endpoints no documentados |
| **Para** | asegurar que ningún viajero con sesión activa pueda elevar sus privilegios o explotar referencias directas a objetos (IDOR) para acceder a información confidencial de otros usuarios de la plataforma |
| **Esto debe suceder** | el 100% de las peticiones recibidas por la API, sin excepción |

---

### ASR-SEC-06

**Protección del inventario ante reservas provisionales masivas**

| Campo | Descripción |
|---|---|
| **Atributo** | Disponibilidad / Integridad |
| **STRIDE** | Denegación de Servicio |
| **Como** | TravelHub como gestor del inventario hotelero |
| **Cuando** | un usuario genera de forma automatizada un volumen inusualmente alto de solicitudes de búsqueda o crea múltiples reservas provisionales (hold de 15 minutos) en un período corto de tiempo sin completarlas |
| **En** | el microservicio de reservas y el motor de inventario de TravelHub, especialmente durante temporadas de alta demanda (Semana Santa, Navidad, promociones especiales) |
| **Quiero** | que el sistema detecte patrones de comportamiento abusivo mediante rate limiting por usuario/IP, limite el número de reservas provisionales activas simultáneas por cuenta, y libere automáticamente los holds de forma prioritaria cuando se detecte comportamiento sospechoso |
| **Para** | impedir que un atacante agote el inventario temporal disponible, bloquee habitaciones reales para usuarios legítimos y sature la base de datos, garantizando la disponibilidad del servicio de reservas para todos los usuarios |
| **Esto debe suceder** | el 100% del tiempo que el sistema esté en operación, con respuesta de alerta en menos de 30 segundos ante detección de patrón abusivo |

---

## Usuario 2: Administrador de Hotel Asociado Deshonesto

> Representante de una propiedad hotelera con acceso al portal estratégico de TravelHub que, haciendo uso indebido de sus credenciales o explotando la integración PMS, manipula tarifas, disponibilidad o datos de reservas para obtener beneficios económicos, ocultar comisiones o sabotear la operación de la plataforma.

---

### ASR-SEC-07

**Autenticación multifactor obligatoria para acceso administrativo de hotel**

| Campo | Descripción |
|---|---|
| **Atributo** | Confidencialidad |
| **STRIDE** | Suplantación |
| **Como** | administrador legítimo de una propiedad hotelera asociada a TravelHub |
| **Cuando** | inicio sesión en el portal estratégico de TravelHub para gestionar reservas, tarifas, reportes de ocupación y contratos de comisión |
| **En** | el sistema de autenticación del portal estratégico de TravelHub, en condiciones normales de operación |
| **Quiero** | que el sistema exija autenticación multifactor (MFA) obligatoria en cada inicio de sesión, utilice tokens de sesión de vida corta con invalidación inmediata al cerrar sesión, y registre toda sesión activa con IP, dispositivo y timestamp para detección de sesiones duplicadas o usurpadas |
| **Para** | garantizar que un atacante que obtenga credenciales de otro hotel por ingeniería social o phishing no pueda suplantar su identidad en el portal y acceder a sus tarifas, contratos de comisión ni reservas confirmadas |
| **Esto debe suceder** | el 100% de los accesos al portal estratégico de TravelHub, sin excepción |

---

### ASR-SEC-08

**Validación criptográfica de mensajes de sincronización PMS**

| Campo | Descripción |
|---|---|
| **Atributo** | Integridad |
| **STRIDE** | Alteración |
| **Como** | TravelHub como receptor de actualizaciones de inventario hotelero |
| **Cuando** | recibo un mensaje de sincronización de disponibilidad o tarifas proveniente del sistema PMS de un hotel asociado a través de un webhook |
| **En** | el microservicio de integración PMS de TravelHub, en condiciones normales de operación |
| **Quiero** | que cada mensaje de sincronización entrante lleve una firma HMAC-SHA256 generada con una clave secreta exclusiva por hotel, que el sistema verifique dicha firma antes de aplicar cualquier cambio al inventario, y que rechace y alerte sobre cualquier mensaje cuya firma sea inválida o ausente |
| **Para** | asegurar que solo actualizaciones legítimas y no manipuladas provenientes del PMS autorizado de cada hotel modifiquen el inventario publicado en la plataforma, impidiendo que un administrador deshonesto inyecte tarifas infladas o marque habitaciones disponibles como ocupadas para sabotear la operación |
| **Esto debe suceder** | el 100% de los eventos de sincronización PMS recibidos por la plataforma |

---

### ASR-SEC-09

**Registro inmutable de confirmaciones de reserva con firma digital**

| Campo | Descripción |
|---|---|
| **Atributo** | Integridad |
| **STRIDE** | Repudio |
| **Como** | TravelHub como intermediario entre viajeros y hoteles asociados |
| **Cuando** | un hotel asociado confirma la disponibilidad de una habitación y acepta una reserva a través del portal estratégico o de la integración PMS |
| **En** | el servicio de auditoría y gestión de reservas de TravelHub, en condiciones normales de operación |
| **Quiero** | que cada confirmación de reserva quede registrada en un log de auditoría inmutable con firma digital del hotel, timestamp, referencia al contrato vigente, datos del huésped y monto acordado, almacenado en una tabla append-only no modificable por el hotel |
| **Para** | garantizar que ninguna confirmación de reserva pueda ser repudiada posteriormente por el hotel alegando que su PMS nunca recibió la confirmación, protegiendo al viajero de ser rechazado a su llegada y a TravelHub de pérdidas económicas y reputacionales |
| **Esto debe suceder** | el 100% de las confirmaciones, modificaciones y cancelaciones de reservas procesadas en la plataforma |

---

### ASR-SEC-10

**Aislamiento de datos por propiedad en el portal estratégico**

| Campo | Descripción |
|---|---|
| **Atributo** | Confidencialidad |
| **STRIDE** | Divulgar Información |
| **Como** | administrador de una propiedad hotelera asociada a TravelHub |
| **Cuando** | accedo al portal estratégico para consultar reportes de ocupación, ingresos, comisiones o feedback de clientes |
| **En** | la capa de control de acceso basado en roles (RBAC) del portal estratégico de TravelHub, en condiciones normales de operación |
| **Quiero** | que el sistema restrinja estrictamente todas mis consultas y reportes únicamente a los datos de mi propiedad registrada, rechazando con HTTP 403 cualquier petición que intente acceder —mediante parámetros manipulados o permisos excesivos de la API— a tasas de ocupación, valores de reserva promedio, datos de agencias o feedback de clientes de otros hoteles asociados |
| **Para** | asegurar que la información comercial y operativa de cada hotel permanezca confidencial y no pueda ser consultada por administradores de propiedades competidoras, evitando el espionaje comercial dentro de la plataforma |
| **Esto debe suceder** | el 100% de las consultas y solicitudes de reporte ejecutadas en el portal estratégico |

---

### ASR-SEC-11

**Rate limiting y circuit breaker en sincronización PMS masiva**

| Campo | Descripción |
|---|---|
| **Atributo** | Disponibilidad / Integridad |
| **STRIDE** | Denegación de Servicio |
| **Como** | TravelHub como gestor de la sincronización de inventario en tiempo real |
| **Cuando** | un PMS integrado de un hotel asociado envía un volumen anormalmente alto de eventos de actualización de disponibilidad con datos contradictorios (habitaciones alternando entre disponible y ocupado en intervalos menores a un segundo) |
| **En** | el microservicio de sincronización de inventario PMS de TravelHub, en condiciones normales de operación |
| **Quiero** | que el sistema aplique rate limiting por origen PMS, active un circuit breaker que suspenda automáticamente la sincronización de esa propiedad ante comportamiento abusivo, y genere una alerta operacional inmediata, sin afectar la sincronización de los demás hoteles |
| **Para** | prevenir que tormentas de eventos contradictorios saturen los microservicios de actualización, generen inconsistencias en el inventario global y degraden la disponibilidad del motor de búsqueda y reservas para todos los usuarios de la plataforma |
| **Esto debe suceder** | el 100% del tiempo que el sistema esté en operación, con activación del circuit breaker en menos de 10 segundos ante detección de patrón abusivo |

---

### ASR-SEC-12

**Control de modificación de comisiones y contratos con aprobación auditada**

| Campo | Descripción |
|---|---|
| **Atributo** | Integridad |
| **STRIDE** | Elevación de Privilegios |
| **Como** | TravelHub como custodio de los acuerdos comerciales con hoteles y agencias |
| **Cuando** | se intenta realizar cualquier modificación a los porcentajes de comisión, términos contractuales o configuraciones de pago asociados a una propiedad hotelera en la base de datos de TravelHub |
| **En** | el microservicio de gestión de contratos y comisiones de TravelHub, en condiciones normales de operación |
| **Quiero** | que dichas modificaciones solo puedan ser ejecutadas por usuarios con el rol `Administrador TravelHub` debidamente autenticado con MFA, que el sistema invalide y rechace tokens de sesión vencidos sin importar si el endpoint fue descubierto por parámetros no documentados, y que cada cambio quede registrado en un log de auditoría con el usuario responsable, valores anterior y nuevo, timestamp e IP |
| **Para** | garantizar que ningún administrador de hotel pueda elevar sus propios privilegios ni modificar sus condiciones contractuales fuera de los flujos de aprobación definidos, preservando la integridad de los acuerdos comerciales que sustentan los ingresos de la plataforma |
| **Esto debe suceder** | el 100% de los intentos de modificación de datos contractuales o de configuración de comisiones, aprobados o rechazados |

---

*Universidad de los Andes — MISW4202 — 2026-11 — Grupo 11*
# ASR-SEC — Historias de Arquitectura de Seguridad

## Índice

### Usuario 1: Viajero Registrado Malintencionado

| ID | Historia | STRIDE | Atributo |
|---|---|---|---|
| [ASR-SEC-01](#asr-sec-01) | Autenticación reforzada ante acceso sospechoso | Suplantación | Confidencialidad |
| [ASR-SEC-02](#asr-sec-02) | Cifrado extremo a extremo de datos financieros en tránsito | Divulgación de Información | Confidencialidad |
| [ASR-SEC-03](#asr-sec-03) | Integridad de parámetros de reserva en tránsito | Alteración | Integridad |
| [ASR-SEC-04](#asr-sec-04) | Trazabilidad irrefutable de transacciones de pago | Repudio | Integridad |
| [ASR-SEC-05](#asr-sec-05) | Control de acceso estricto a recursos de otros usuarios (anti-IDOR) | Elevación de Privilegios | Confidencialidad |
| [ASR-SEC-06](#asr-sec-06) | Protección del inventario ante reservas provisionales masivas | Denegación de Servicio | Disponibilidad / Integridad |

### Usuario 2: Administrador de Hotel Asociado Deshonesto

| ID | Historia | STRIDE | Atributo |
|---|---|---|---|
| [ASR-SEC-07](#asr-sec-07) | prevenir la suplantación de identidad en accesos administrativos. | Suplantación | Confidencialidad |
| [ASR-SEC-08](#asr-sec-08) | garantizar la integridad de los mensajes de sincronización con sistemas PMS| Alteración | Integridad |
| [ASR-SEC-09](#asr-sec-09) | Registro inmutable de confirmaciones de reserva con firma digital | Repudio | Integridad |
| [ASR-SEC-10](#asr-sec-10) | Aislamiento de datos por propiedad en el portal estratégico | Divulgación de Información | Confidencialidad |
| [ASR-SEC-11](#asr-sec-11) | Rate limiting y circuit breaker en sincronización PMS masiva | Denegación de Servicio | Disponibilidad / Integridad |
| [ASR-SEC-12](#asr-sec-12) | Control de modificación de comisiones con aprobación auditada | Elevación de Privilegios | Integridad |

---

## Usuario 1: Viajero Registrado Malintencionado

> Usuario final con cuenta activa que busca obtener ventajas indebidas: acceder a reservas ajenas, explotar fallas de control de acceso, manipular solicitudes en checkout, forzar estados de pago inconsistentes o abusar del “hold” del carrito para bloquear inventario temporal.

---

## ASR-SEC-01

**Autenticación reforzada ante acceso sospechoso**

| Campo | Descripción |
|---|---|
| **Atributo** | Confidencialidad |
| **STRIDE** | Suplantación |
| **Como** | viajero legítimo de TravelHub |
| **Cuando** | intento iniciar sesión desde un dispositivo, ubicación o dirección IP no reconocidos previamente en mi historial de accesos |
| **En** | el sistema de autenticación de TravelHub, operando normalmente |
| **Quiero** | que el sistema exija un segundo factor de autenticación (código OTP enviado a mi correo o SMS registrado) antes de conceder acceso a mi cuenta, reservas e información de pago, y que bloquee la sesión tras cinco intentos fallidos consecutivos |
| **Para** | garantizar que un atacante que haya robado o adivinado mis credenciales no pueda suplantar mi identidad ni acceder a mi historial de reservas, datos tokenizados de tarjeta ni preferencias personales |
| **Esto debe suceder** | el 100% de los intentos de inicio de sesión que presenten señales de contexto inusual (ubicación nueva, dispositivo desconocido, IP de alto riesgo) |

---

## ASR-SEC-02

**Cifrado extremo a extremo de datos financieros en tránsito**

| Campo | Descripción |
|---|---|
| **Atributo** | Confidencialidad |
| **STRIDE** | Divulgación de Información |
| **Como** | viajero legítimo de TravelHub |
| **Cuando** | envío mis datos de pago (número de tarjeta, CVV, fecha de vencimiento) desde el navegador o la app móvil hacia el servicio de pagos de TravelHub durante el proceso de checkout |
| **En** | el canal de comunicación entre el cliente y el microservicio de pagos de TravelHub, en operación normal |
| **Quiero** | que la transmisión de mis datos financieros se realice bajo cifrado TLS 1.2 o superior y que la plataforma utilice tokenización para que nunca se almacenen datos crudos de tarjeta en el sistema |
| **Para** | impedir que un atacante pueda interceptar o leer mis datos financieros sensibles durante la transmisión |
| **Esto debe suceder** | el 100% de las transacciones de pago procesadas en la plataforma |

---

## ASR-SEC-03

**Integridad de parámetros de reserva en tránsito**

| Campo | Descripción |
|---|---|
| **Atributo** | Integridad |
| **STRIDE** | Alteración |
| **Como** | viajero legítimo de TravelHub |
| **Cuando** | creo o modifico una reserva (tarifa, tipo de habitación, fechas, política de cancelación) desde mi navegador o app móvil |
| **En** | el flujo de comunicación entre el cliente y el microservicio de reservas, en condiciones normales de operación |
| **Quiero** | que TravelHub firme criptográficamente los valores críticos de la reserva a una validación de integridad emitida por el sistema (por ejemplo, un identificador de cotización/confirmación con sello de integridad) y que el servidor valide esa integridad antes de aplicar cualquier cambio |
| **Para** | evitar que un tercero o un error de integración altere la tarifa, las fechas, el tipo de habitación o la política de cancelación durante el tránsito o en la construcción de la solicitud, garantizando que el servidor solo persista información válida y autorizadas |
| **Esto debe suceder** | en el 100% de las solicitudes de creación y modificación de reservas |

---

## ASR-SEC-04

**Trazabilidad irrefutable de transacciones de pago**

| Campo | Descripción |
|---|---|
| **Atributo** | Integridad |
| **STRIDE** | Repudio |
| **Como** | TravelHub como plataforma procesadora de pagos |
| **Cuando** | un viajero autenticado confirma y autoriza el pago de una reserva |
| **En** | el servicio de pagos de TravelHub, integrado con proveedores (Stripe, Mercado Pago, OpenPay, PayPal), en operación normal |
| **Quiero** | que el sistema genere un registro de auditoría inmutable y verificable para cada intento de pago (exitoso o fallido), incluyendo: identidad autenticada del usuario, timestamp, IP/origen, huella del dispositivo (o identificador equivalente), reserva asociada, monto, moneda, proveedor, referencia del proveedor, y resultado/estado del pago |
| **Para** | poder demostrar de forma confiable quién autorizó el pago, cuándo y bajo qué contexto, reduciendo repudio y soportando investigación de contracargos y disputas |
| **Esto debe suceder** | en el 100% de las transacciones de pago procesadas (exitosas o fallidas) |

---

## ASR-SEC-05

**Control de acceso estricto a recursos de otros usuarios (anti-IDOR)**

| Campo | Descripción |
|---|---|
| **Atributo** | Confidencialidad |
| **STRIDE** | Elevación de Privilegios |
| **Como** | viajero registrado de TravelHub |
| **Cuando** | realizo cualquier solicitud a la API REST de la plataforma (consulta de reservas, historial, datos de perfil, información de check-in/out) |
| **En** | la capa de autorización de los microservicios de TravelHub, en condiciones normales de operación |
| **Quiero** | Quiero que el sistema valide en cada petición que el usuario solo pueda acceder a recursos de los cuales es propietario o está autorizado, rechazando cualquier intento de acceso a información de otros viajeros. |
| **Para** | asegurar que ningún viajero con sesión activa pueda elevar sus privilegios o explotar referencias directas a objetos (IDOR) para acceder a información confidencial de otros usuarios de la plataforma |
| **Esto debe suceder** | el 100% de las peticiones recibidas por la API, sin excepción |

---

## ASR-SEC-06

**Protección del inventario ante reservas provisionales masivas**

| Campo | Descripción |
|---|---|
| **Atributo** | Disponibilidad / Integridad |
| **STRIDE** | Denegación de Servicio |
| **Como** | TravelHub como gestor del inventario hotelero |
| **Cuando** | un usuario genera de forma automatizada un volumen inusualmente alto de solicitudes de búsqueda o crea múltiples reservas provisionales (hold de 15 minutos) en un período corto de tiempo sin completarlas |
| **En** | el microservicio de reservas y el motor de inventario de TravelHub, especialmente durante temporadas de alta demanda (Semana Santa, Navidad, promociones especiales) |
| **Quiero** | Quiero que el sistema prevenga el agotamiento del inventario temporal causado por comportamientos abusivos, garantizando la disponibilidad del servicio de reservas y la consistencia del inventario.|
| **Para** | impedir que un atacante agote el inventario temporal disponible, bloquee habitaciones reales para usuarios legítimos y sature la base de datos, garantizando la disponibilidad del servicio de reservas para todos los usuarios |
| **Esto debe suceder** | el 100% del tiempo que el sistema esté en operación, con respuesta de alerta en menos de 30 segundos ante detección de patrón abusivo |

---

## Usuario 2: Administrador de Hotel Asociado Deshonesto

> Representante de una propiedad con acceso al portal de aliados y/o integración PMS (webhooks/APIs) que puede manipular tarifas, disponibilidad, políticas o reservas para beneficio económico, ocultar comisiones, sabotear sincronización o extraer información comercial de terceros.

---

## ASR-SEC-07

** prevenir la suplantación de identidad en accesos administrativos.**

| Campo | Descripción |
|---|---|
| **Atributo** | Confidencialidad |
| **STRIDE** | Suplantación |
| **Como** | administrador legítimo de una propiedad hotelera asociada a TravelHub |
| **Cuando** | inicio sesión en el portal estratégico de TravelHub para gestionar reservas, tarifas, reportes de ocupación y contratos de comisión |
| **En** | el sistema de autenticación del portal estratégico de TravelHub, en condiciones normales de operación |
| **Quiero** | que el sistema prevenga la suplantación de identidad en accesos administrativos al portal estratégico. |
| **Para** | garantizar que un atacante que obtenga credenciales de otro hotel por ingeniería social o phishing no pueda suplantar su identidad en el portal y acceder a sus tarifas, contratos de comisión ni reservas confirmadas |
| **Esto debe suceder** | el 100% de los accesos al portal estratégico de TravelHub, sin excepción |

---

## ASR-SEC-08

** garantizar la integridad de los mensajes de sincronización con sistemas PMS**

| Campo | Descripción |
|---|---|
| **Atributo** | Integridad |
| **STRIDE** | Alteración |
| **Como** | TravelHub como receptor de actualizaciones de inventario hotelero |
| **Cuando** | recibo un mensaje de sincronización de disponibilidad o tarifas desde el PMS de un hotel asociado |
| **En** | el microservicio de integración PMS de TravelHub, en condiciones normales de operación |
| **Quiero** | que cada hotel tenga un mecanismo de autenticación e integridad **propio y exclusivo** para sus mensajes, y que TravelHub valide **obligatoriamente** que el mensaje proviene del hotel correcto y no fue modificado antes de aplicar cambios de inventario |
| **Para** | asegurar que solo actualizaciones legítimas del PMS autorizado modifiquen el inventario publicado y evitar manipulación o suplantación de mensajes |
| **Esto debe suceder** | el 100% de los eventos de sincronización PMS recibidos por la plataforma |

---

## ASR-SEC-09

**Registro inmutable de confirmaciones de reserva con firma digital**

| Campo | Descripción |
|---|---|
| **Atributo** | Integridad |
| **STRIDE** | Repudio |
| **Como** | TravelHub como intermediario entre viajeros y hoteles asociados |
| **Cuando** | un hotel confirma, modifica o cancela una reserva desde el portal o desde su integración PMS |
| **En** | el servicio de auditoría y gestión de reservas de TravelHub, en condiciones normales de operación |
| **Quiero** | qque cada confirmación/modificación/cancelación quede registrada en una bitácora inmutable y verificable, atribuida al hotel (identidad del hotel/cuenta/entidad), con timestamp, referencia al contrato vigente, datos relevantes de la reserva (huésped, habitación, fechas, monto acordado) y el resultado de la operación |
| **Para** | impedir el repudio posterior por parte del hotel, garantizando evidencia de que la acción fue ejecutada por su canal autorizado y bajo el contrato aplicable |
| **Esto debe suceder** | el 100% de las confirmaciones, modificaciones y cancelaciones de reservas procesadas en la plataforma |

---

## ASR-SEC-10

**Aislamiento de datos por propiedad en el portal estratégico**

| Campo | Descripción |
|---|---|
| **Atributo** | Confidencialidad |
| **STRIDE** | Divulgación de Información |
| **Como** | administrador de una propiedad hotelera asociada a TravelHub |
| **Cuando** | accedo al portal estratégico para consultar reportes de ocupación, ingresos, comisiones o feedback de clientes |
| **En** | la capa de control de acceso basado en roles (RBAC) del portal estratégico de TravelHub, en condiciones normales de operación |
| **Quiero** | que el sistema restrinja estrictamente todas mis consultas y reportes únicamente a los datos de mi propiedad registrada, rechazando con HTTP 403 cualquier petición que intente acceder a datos de otros hoteles asociados |
| **Para** | asegurar que la información comercial y operativa de cada hotel permanezca confidencial y no pueda ser consultada por administradores de propiedades competidoras |
| **Esto debe suceder** | el 100% de las consultas y solicitudes de reporte ejecutadas en el portal estratégico |

---

## ASR-SEC-11

**Rate limiting y circuit breaker en sincronización PMS masiva**

| Campo | Descripción |
|---|---|
| **Atributo** | Disponibilidad / Integridad |
| **STRIDE** | Denegación de Servicio |
| **Como** | administrador de la plataforma TravelHub responsable del inventario |
| **Cuando** | un PMS integrado de un hotel asociado envía un volumen anormalmente alto de eventos de actualización de disponibilidad con datos contradictorios |
| **En** | el servicio de sincronización de inventario de TravelHub, operando normalmente |
| **Quiero** | que el sistema limite automáticamente solicitudes anómalas provenientes de un PMS, suspenda temporalmente su sincronización ante comportamientos abusivos y garantice que la operación de los demás hoteles no se vea afectada |
| **Para** | prevenir tormentas de eventos que saturen los microservicios, generen inconsistencias en el inventario global y degraden la disponibilidad del motor de búsqueda y reservas |
| **Esto debe suceder** | el 100% del tiempo que el sistema esté en operación, con activación del circuit breaker en menos de 10 segundos ante detección de patrón abusivo |

---

## ASR-SEC-12

**Control de modificación de comisiones y contratos con aprobación auditada**

| Campo | Descripción |
|---|---|
| **Atributo** | Integridad |
| **STRIDE** | Elevación de Privilegios |
| **Como** | administrador de plataforma TravelHub responsable de contratos y comisiones |
| **Cuando** | se intenta realizar cualquier modificación a los porcentajes de comisión, términos contractuales o configuraciones de pago asociados a una propiedad hotelera |
| **En** | el sistema de gestión de contratos y comisiones de TravelHub, operando normalmente |
| **Quiero** | que dichas modificaciones solo puedan ser ejecutadas por usuarios autorizados con autenticación reforzada y que cada cambio quede debidamente registrado en un mecanismo de auditoría |
| **Para** | garantizar que ningún administrador de hotel pueda elevar privilegios ni modificar sus condiciones contractuales fuera de los flujos de aprobación definidos |
| **Esto debe suceder** | el 100% de los intentos de modificación de datos contractuales o de configuración de comisiones, aprobados o rechazados |
# Requisitos No Funcionales (Arquitectura) — TravelHub

## Matriz de Requisitos (ARQ)

| ID     | Fuente              | Estímulo                 | Ambiente           | Respuesta                    | Medida            |
|--------|----------------------|--------------------------|--------------------|------------------------------|-------------------|
| [ARQ-01](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/1) | Usuario final        | Busca hospedaje          | Operación normal   | Ver resultados               | < 800 ms (p95)    |
| [ARQ-02](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/2) | Usuario final        | Busca hospedaje          | Pico de carga      | Ver resultados               | < 1 s (p95)       |
| [ARQ-03](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/3) | Sistema de Reservas  | Consulta disponibilidad  | Operación normal   | Disponibilidad actualizada   | < 200 ms (p99)    |
| [ARQ-04](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/4) | Sistema de Reservas  | Selecciona habitación    | Alta concurrencia  | Bloqueo temporal             | < 100 ms          |
| [ARQ-05](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/5) | Usuario final        | Confirma reserva         | Operación normal   | Reserva confirmada           | < 1.5 s (p95)     |
| [ARQ-06](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/6) | Usuario final        | Realiza pago             | Operación normal   | Pago exitoso                 | < 3 s (p95)       |
| [ARQ-07](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/7) | Sistema de Reservas  | Falla proveedor pago     | Operación normal   | Reserva pendiente            | Sin impacto       |
| [ARQ-08](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/8) | Plataforma           | Aumento de usuarios      | Pico de tráfico    | Escala horizontal            | 800 TPM           |
| [ARQ-09](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/9) | Usuario final        | Falla región             | Desastre           | Redirección tráfico          | RTO < 15 min      |
| [ARQ-10](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/10) | Seguridad            | Procesa tarjetas         | Operación normal   | Datos protegidos             | PCI-DSS 100%      |

---

## Historias de Calidad (Quality Attribute Scenarios)

### 1. Rendimiento de Búsqueda (Usuario Final) — [ARQ-01](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/1)
**Como** Usuario final,  
**cuando** busco hospedaje,  
**en** condiciones normales de operación,  
**quiero** ver los resultados de búsqueda,  
**en** menos de **800 ms (p95)**.

### 2. Rendimiento de Búsqueda en Pico de Carga — [ARQ-02](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/2)
**Como** Usuario final,  
**cuando** busco hospedaje,  
**en** picos de carga estacional (Semana Santa, Navidad),  
**quiero** recibir resultados sin errores ni rechazos,  
**en** menos de **1 segundo (p95)**.

### 3. Disponibilidad en Tiempo Real — [ARQ-03](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/3)
**Como** Sistema de Reservas,  
**cuando** consulta disponibilidad de una habitación,  
**en** operación normal,  
**quiero** obtener disponibilidad actualizada,  
**en** menos de **200 ms (p99)**.

### 4. Prevención de Overbooking — [ARQ-04](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/4)
**Como** Sistema de Reservas,  
**cuando** un usuario selecciona una habitación,  
**en** escenarios de alta concurrencia,  
**quiero** bloquear temporalmente la habitación,  
**en** menos de **100 ms** desde la selección.

### 5. Creación de Reserva — [ARQ-05](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/5)
**Como** Usuario final,  
**cuando** confirmo una reserva,  
**en** condiciones normales,  
**quiero** recibir confirmación de la reserva,  
**en** menos de **1.5 segundos (p95)**.

### 6. Procesamiento de Pago Exitoso — [ARQ-06](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/6)
**Como** Usuario final,  
**cuando** realizo un pago,  
**en** operación normal,  
**quiero** que el pago se procese correctamente,  
**en** menos de **3 segundos (p95)**.

### 7. Resiliencia ante Fallos de Pago — [ARQ-07](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/7)
**Como** Sistema de Reservas,  
**cuando** un proveedor de pago falla,  
**en** operación normal,  
**quiero** mantener la reserva en estado **pendiente**,  
**sin** afectar búsquedas ni otras reservas activas.

### 8. Escalabilidad de Búsquedas — [ARQ-08](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/8)
**Como** Plataforma TravelHub,  
**cuando** aumenta la carga de usuarios concurrentes,  
**en** picos de tráfico,  
**quiero** escalar horizontalmente el servicio de búsqueda,  
**para** soportar hasta **800 transacciones por minuto (TPM)**.

### 9. Alta Disponibilidad ante Fallos Regionales — [ARQ-09](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/9)
**Como** Usuario final,  
**cuando** una región de infraestructura falla,  
**en** escenario de desastre,  
**quiero** seguir accediendo a la plataforma,  
**con** un tiempo de recuperación menor a **15 minutos (RTO)**.

### 10. Seguridad y Cumplimiento en Pagos — [ARQ-10](https://github.com/manuel-jose-marin/Grupo-11-Arquitecturas-agiles/issues/10)
**Como** responsable de Seguridad,  
**cuando** se procesan datos de tarjetas,  
**en** operación normal,  
**quiero** que los datos no se almacenen en texto plano,  
**cumpliendo** **PCI-DSS 3.2.1 al 100%**.

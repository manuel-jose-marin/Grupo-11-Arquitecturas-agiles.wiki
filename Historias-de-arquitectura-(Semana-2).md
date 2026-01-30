# ASR — TravelHub (12)

> Formato estándar: **Como / Cuando / Dado que / Yo quiero / Para que / Esto debe suceder**

---

## ASR enfocados únicamente en **Disponibilidad** 

### ASR-DISP-01 — Disponibilidad mensual objetivo
- **Como** usuario final  
- **Cuando** uso TravelHub para buscar, consultar disponibilidad o gestionar una reserva  
- **Dado que** la plataforma debe operar 24/7 y la disponibilidad es crítica  
- **Yo quiero** que el servicio esté disponible de forma consistente durante el mes  
- **Para que** pueda completar mis operaciones sin interrupciones  
- **Esto debe suceder** con una **disponibilidad objetivo: ≥ 99.95% mensual (máximo 21.6 minutos downtime/mes)**.

---

### ASR-DISP-02 — Redundancia geográfica y operación multi-región
- **Como** plataforma TravelHub  
- **Cuando** se presenta una falla de infraestructura en una región o zona  
- **Dado que** la operación no puede depender de una sola región  
- **Yo quiero** que el sistema opere con redundancia geográfica real  
- **Para que** la caída de una región no implique indisponibilidad del servicio  
- **Esto debe suceder** con **redundancia geográfica: replicación activo-activo en ≥ 2 regiones por continente**.

---

### ASR-DISP-03 — Recuperación ante desastre total (RTO)
- **Como** usuario final  
- **Cuando** ocurre un desastre o falla total que interrumpe la operación en una región  
- **Dado que** el sistema debe recuperarse rápido ante fallos severos  
- **Yo quiero** que la plataforma se recupere rápidamente  
- **Para que** el servicio vuelva a estar disponible sin demoras excesivas  
- **Esto debe suceder** con un **RTO (Recovery Time Objective): ≤ 15 minutos ante fallo total**.

---

### ASR-DISP-04 — Pérdida máxima de datos (RPO)
- **Como** plataforma TravelHub  
- **Cuando** ocurre una falla grave que requiere recuperación o failover  
- **Dado que** las reservas, pagos y cambios no pueden perderse significativamente  
- **Yo quiero** limitar la pérdida de datos al mínimo posible  
- **Para que** la operación no quede inconsistente frente a clientes, hoteles y agencias  
- **Esto debe suceder** con un **RPO (Recovery Point Objective): ≤ 5 minutos (pérdida máxima de datos)**.

---

### ASR-DISP-05 — Despliegues sin downtime con canary y validación progresiva
- **Como** equipo de operaciones/DevOps  
- **Cuando** despliego una nueva versión de código a producción  
- **Dado que** el sistema debe actualizarse sin afectar la disponibilidad  
- **Yo quiero** desplegar sin interrupción del servicio y con verificación gradual  
- **Para que** podamos detectar fallas temprano y revertir sin indisponibilidad  
- **Esto debe suceder** con **Zero-downtime deployment** y **despliegues “blue-green” o “canary” donde la versión nueva se prueba con 5% del tráfico antes de llevar 100%**.

---

### ASR-DISP-06 — Monitoreo activo (health checks) para sostener disponibilidad
- **Como** equipo de operaciones/DevOps  
- **Cuando** el sistema está en ejecución continua  
- **Dado que** se requiere detectar fallas operacionales de manera recurrente  
- **Yo quiero** que existan verificaciones periódicas de salud del sistema  
- **Para que** podamos identificar degradaciones y actuar antes de una caída  
- **Esto debe suceder** con **Health checks cada 10 segundos**.

---

## ASR de **Rendimiento** 

### ASR-PERF-01 — Rendimiento de búsqueda de hospedaje
- **Como** usuario final  
- **Cuando** busco hospedaje aplicando filtros (ubicación, fechas, capacidad, amenidades y precio)  
- **Dado que** el usuario espera resultados rápidos y la competencia establece estándares estrictos  
- **Yo quiero** ver los resultados de búsqueda rápidamente  
- **Para que** pueda evaluar opciones y avanzar hacia la reserva sin fricción  
- **Esto debe suceder** en **Búsqueda de hospedaje ≤ 800ms (p95)**.

---

### ASR-PERF-02 — Rendimiento de detalle de propiedad
- **Como** usuario final  
- **Cuando** abro el detalle de una propiedad desde los resultados  
- **Dado que** la exploración de propiedades es un flujo crítico de conversión  
- **Yo quiero** que el detalle cargue rápidamente  
- **Para que** pueda revisar información sin esperas  
- **Esto debe suceder** en **Detalle de propiedad ≤ 500ms (p95)**.

---

### ASR-PERF-03 — Rendimiento de consulta de disponibilidad
- **Como** usuario final  
- **Cuando** consulto disponibilidad en tiempo real para fechas específicas  
- **Dado que** la disponibilidad debe responder con latencia muy baja  
- **Yo quiero** obtener la disponibilidad de forma inmediata  
- **Para que** el proceso de reserva no se degrade ni genere errores  
- **Esto debe suceder** en **Consulta de disponibilidad ≤ 200ms (p99)**.

---

### ASR-PERF-04 — Rendimiento de creación de reserva
- **Como** usuario final  
- **Cuando** confirmo una reserva después de seleccionar una propiedad y fechas  
- **Dado que** la reserva es el paso de mayor sensibilidad a fallos y tiempos de espera  
- **Yo quiero** obtener confirmación de la creación de la reserva rápidamente  
- **Para que** pueda finalizar el proceso sin abandonar la compra  
- **Esto debe suceder** en **Creación de reserva ≤ 1.5s (p95)**.

---

### ASR-PERF-05 — Rendimiento de procesamiento de pago
- **Como** usuario final  
- **Cuando** realizo el pago de una reserva  
- **Dado que** el pago es un punto crítico del flujo y debe operar con baja latencia  
- **Yo quiero** que el pago se procese rápidamente  
- **Para que** la compra se complete sin fricción  
- **Esto debe suceder** en **Procesamiento de pago ≤ 3s (p95)**.

---

### ASR-PERF-06 — Rendimiento del histórico de reservas
- **Como** usuario final  
- **Cuando** consulto mi histórico de reservas  
- **Dado que** es una funcionalidad frecuente y debe cargar con baja latencia  
- **Yo quiero** ver mi histórico rápidamente  
- **Para que** pueda revisar mis reservas sin demoras  
- **Esto debe suceder** en **Histórico de reservas ≤ 1s (p95)**.

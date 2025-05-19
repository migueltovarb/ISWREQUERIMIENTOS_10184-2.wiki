A continuación se presenta una lista de los requisitos no funcionales del sistema.
# 5.1 Objetivos de negocio

### Objetivo 1. 
| |Objetivo de negocio|
|---|----------------|
|Descripción del negocio| Reducción del tiempo promedio de resolución de reclamos en un 25%|
|Tipo de cumplimiento| 1 año, anualmente|
|Mejora esperada al negocio| Aumento en la satisfacción del cliente y mejora en la reputación de servicio|4

### Objetivo 2. 
| |Objetivo de negocio|
|---|----------------|
|Descripción del negocio| Aumento del 20% en el número de reclamos gestionados por agente|
|Tipo de cumplimiento| 1 año, anualmente|
|Mejora esperada al negocio| Mayor eficiencia operativa del personal y reducción de costos de atención|

### Objetivo 3. 
| |Objetivo de negocio|
|---|----------------|
|Descripción del negocio| Envío automático del 100% de notificaciones de estado por correo y WhatsApp|
|Tipo de cumplimiento| 6 meses |
|Mejora esperada al negocio| Mejora en la comunicación con el cliente y reducción de incertidumbre en el proceso|

# 5.2 restricciones de negocio

### Restricción 1.
||Restricciones de negocio|
|--|----------------------|
|Descripción de la restricción| El sistema debe permitir enviar mensajes por WhatsApp|
|Usuario que expresa esta restricción| Dueños | 
|Justificación para esta restricción| Es el medio de comunicación más utilizado por los clientes y facilitará mantenerlos informados|

### Restricción 2. 
||Restricciones de negocio|
|--|----------------------|
|Descripción de la restricción| La información de los clientes debe mantenerse confidencial|
|Usuario que expresa esta restricción| Dueños | 
|Justificación para esta restricción| Es necesario cumplir con las leyes para proteger los datos personales y evitar problemas legales|

### Restricción 3. 
||Restricciones de negocio|
|--|----------------------|
|Descripción de la restricción| Debe existir una copia de seguridad de la información todos los días|
|Usuario que expresa esta restricción| Departamento de sistemas| 
|Justificación para esta restricción| Para no perder los datos importantes en caso de errores o fallas técnicas|

# 5.3 Restricciones tecnológicas
||Restricciones de tecnología|
|--|----------------------|
|Descripción de la restricción| La plataforma debe poder funcionar desde celulares y computadores|
|Usuario que expresa esta restricción| Dirección general| 
|Justificación para esta restricción| La mayoría de los usuarios accede a internet desde su celular, por lo que debe ser accesible desde allí|

# 5.4 Atributos de Calidad del Software
* Usabilidad: La interfaz debe cumplir con principios de diseño accesible (WCAG 2.1 nivel AA) para personas con discapacidad.
* Disponibilidad: La plataforma debe estar disponible al menos el 99.5% del tiempo mensual, incluyendo fines de semana y festivos.
* Mantenibilidad: El sistema debe tener una arquitectura modular para facilitar actualizaciones o correcciones sin afectar el servicio.
* Portabilidad: La aplicación debe funcionar tanto en navegadores web modernos como en sistemas Android e iOS.
* Escalabilidad: Debe permitir crecimiento horizontal para soportar mayor carga sin rediseño profundo.
* Interoperabilidad: Debe integrarse con sistemas externos (CRM, ERP) vía API RESTful.
* Confiabilidad: Los errores deben ser gestionados de forma controlada, mostrando mensajes claros y evitando pérdidas de información.
* Pruebas: El sistema debe tener al menos un 85% de cobertura de pruebas automatizadas en los módulos críticos.

# 5.5 Reglas de Negocio
* Solo los usuarios autenticados pueden registrar y hacer seguimiento a reclamos.
* Un reclamo solo puede ser cerrado por un agente autorizado y debe incluir una nota de resolución.
* Los clientes no pueden modificar los datos del reclamo una vez enviado, pero sí pueden agregar comentarios o archivos complementarios.
* Cada reclamo debe ser asignado automáticamente si no se gestiona en un lapso de 2 horas, según el tipo y urgencia.
* Los reclamos deben tener una prioridad asignada (alta, media, baja) basada en su categoría e impacto.
* Se debe registrar un historial inmutable de cada reclamo para fines legales y de trazabilidad.
* Los administradores pueden generar reportes personalizados filtrando por fechas, estado, tipo de reclamo.
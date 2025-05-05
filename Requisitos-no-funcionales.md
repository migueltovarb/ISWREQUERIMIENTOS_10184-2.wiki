# 5.1  Requisitos de Rendimiento
* La aplicación debe permitir el registro de reclamos en menos de 3 segundos en condiciones de carga estándar.
* El sistema debe ser capaz de manejar al menos 500 usuarios concurrentes sin degradar el rendimiento.
* Las notificaciones (correo, SMS o WhatsApp) deben enviarse en un tiempo máximo de 5 segundos luego de un cambio de estado del reclamo.
* El tiempo de respuesta del backend para consultas de seguimiento no debe superar los 2 segundos.
* La carga inicial del panel de administración (dashboard) no debe exceder los 4 segundos, incluso con más de 10.000 registros activos.
* Para sistemas en tiempo real (mensajería interna o chat), la latencia máxima aceptable es de 1 segundo.

# 5.2 Requisitos de Seguridad
* Los datos personales del cliente (nombre, contacto, dirección, etc.) deben estar cifrados tanto en tránsito (TLS/SSL) como en reposo (AES-256).
* El sistema debe tener copias de seguridad automáticas diarias con retención mínima de 30 días.
* Deben existir mecanismos de prevención contra ataques comunes (XSS, CSRF, SQL Injection).
* El acceso a los datos debe estar restringido mediante control de roles y permisos, asegurando que solo personal autorizado vea o modifique información sensible.
* Las sesiones deben expirar tras 30 minutos de inactividad para evitar accesos no autorizados.
* Se debe cumplir con la Ley de Protección de Datos Personales local (por ejemplo, Ley Habeas Data en Colombia o RGPD 

# 5.3 Requisitos de Privacidad
* Los usuarios deben autenticarse mediante contraseña segura y/o autenticación de dos factores (2FA) en el caso de administradores y agentes.
* Toda actividad sensible (inicio de sesión, edición de reclamos, cierre de casos) debe quedar registrada en un log de auditoría.
* Deben implementarse políticas de privacidad claras, accesibles y aceptadas por el usuario en el primer inicio de sesión.
* Las notificaciones deben evitar revelar información sensible si no hay autenticación previa del usuario.
* El sistema debe cumplir con normas de privacidad como ISO/IEC 27701 si aplica para certificación.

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
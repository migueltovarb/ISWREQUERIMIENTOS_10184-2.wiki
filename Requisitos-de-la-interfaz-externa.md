# 3.1 Interfaces de usuario
La aplicación contará con dos interfaces principales: una para usuarios finales (web y móvil) y otra para personal interno administrativo (web).

## Características Generales:
* Diseño responsivo basado en estándares modernos (Material Design o Bootstrap).
* Interfaz amigable y accesible, con navegación clara e íconos representativos.
* Compatibilidad con navegadores web modernos y dispositivos móviles Android/iOS.

## Componentes de UI

### Pantallas de usuario final:
* Registro e inicio de sesión.
* Formulario de reclamo/sugerencia.
* Consulta y seguimiento de estado.
* Acceso al chatbot 24/7.
* Sección de ayuda y contacto.

### Pantallas del panel administrativo:

* Dashboard de métricas.
* Gestión de reclamos y respuestas.
* Administración de usuarios internos.
* Generación de reportes.
* Configuración general del sistema.

### Botones y funciones estándar:
* Enviar, Editar, Cancelar, Volver, Cerrar sesión.
* Ícono de ayuda (?) en todas las pantallas.
* Mensajes de error amigables.
* Atajos de teclado básicos (Ctrl + S para guardar, Esc para cancelar en formularios).

### Mensajes de error y alertas:
Se mostrarán mediante notificaciones emergentes ("toast") o cuadros de diálogo.

# 3.2 Interfaces de hardware
Para la comunicación con el software se hará uso de los siguientes componentes de hardware. 

|Tipo| Funcionalidad|
|----|--------------|
|Pantalla| Permite visualizar la información de la App|
|Teclado| Permite la entrada de información del usuario al software|
|Mouse| Permite la navegación y selección en formularios, botones y elementos interactivos|
|Micrófono| Permite la interacción por voz con el Chatbot|
|Cámara| Permite la entrada de información mediante imágenes o videos como soporte de reclamo|
|Altavoz| Permite la retroalimentación auditiva y lectura de mensajes del Chatbot|

# 3.3 Interfaces de software
El software debe comunicarse con los siguientes sistemas. 

Tabla 5. 

|Nombre| Descripción| 
|------|------------|
|Sistema Operativo Web (Windows, macOS, Linux)| Entornos compatibles donde se ejecuta el navegador para acceder a la versión web|
|Base de datos SQLite| Almacena la información de los reclamos, sugerencias, usuarios, respuestas del personal y estadísticas del sistema|
|API REST| Interfaz de comunicación entre el frontend (web y móvil) y el backend para enviar y recibir datos sobre nuevos reclamos o actualizaciones|
|Servicio de Correo Electrónico| Utilizado para enviar correos automáticos con confirmaciones, respuestas a reclamos o estados del mismo|
|WhatsApp API| Envío de notificaciones automáticas al usuario sobre actualizaciones de reclamos, respuestas y alertas, directamente a su número de WhatsApp| 
|API de chatGPT| Implementa un Chatbot que ofrece asistencia automática 24/7 para responder preguntas frecuentes y guiar a los usuarios en el proceso de reclamos| 
|Django| Administra la lógica del servidor, manejo de usuarios, validaciones y procesamiento de los datos| 

# 3.4 Interfaces de comunicación 
A continuación se presenta la tabla 
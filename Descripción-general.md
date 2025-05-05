# 2.1 Perspectiva del producto
 La aplicación es un sistema nuevo diseñado para operar de forma independiente como plataforma centralizada para el registro, seguimiento y gestión de reclamos y sugerencias por parte de los clientes. No se trata de una evolución de un sistema existente, aunque está diseñada con una arquitectura flexible que permitirá, en el futuro, su integración con sistemas CRM o ERP ya implementados por la empresa.

El sistema proporcionará dos interfaces principales:

* Una aplicación web y móvil con una interfaz intuitiva, orientada a los usuarios finales para facilitar la creación y consulta de reclamos y sugerencias.

* Un panel de administración robusto para uso interno, que permitirá al personal gestionar los reclamos, generar reportes y mantener contacto con los usuarios.

Adicionalmente, el sistema incluirá un Chatbot de asistencia virtual 24/7 integrado tanto en la versión web como en la móvil. Este chatbot proporcionará:

* Respuestas automáticas a preguntas frecuentes.
* Asistencia guiada para el registro de reclamos o sugerencias.
* Seguimiento de estado de trámites iniciados.

El Chatbot también servirá como herramienta para mejorar la experiencia del usuario y reducir la carga operativa del equipo de atención al cliente.

A futuro, se proyecta la expansión del sistema para incluir funcionalidades adicionales como la recepción de solicitudes de nuevos productos o servicios, consultas comerciales y atención postventa.



# 2.2 Funciones del producto
Las funciones principales del sistema incluyen:

### DIAGRAMA DE CLASES 
Imagen diagrama de clases: (https://github.com/user-attachments/assets/5cb4a7a0-ec9f-4296-9262-3d1478ffc538)


# 2.3 Clases de usuario y características
A continuación se muestra una tabla donde se especifican los usuarios que interactúan con el sistema y sus características.  

Tabla 1. 
|NOMBRE|CARACTERISTICA|
|------|--------------|
|Clientes|usuario finales que interactuar con el sistema (hacen reclamos y sugerencias)|
|Administradores| controlan el flujo de reclamos y quejas dentro del sistema| 
|Dueños|Dueños del producto (Tienen acceso a todo el sistema| 

# 2.4 ¿Dónde va a operar el sistema? 
## 2.4.1 Para el servidor: 
El servidor donde se desarrolle este producto de software debe contar con las siguientes características. 

Tabla 2. 
|Componente | Especificación|
|---------- | --------------|
|Sistema Operativo | Ubuntu Server 22.04 LTS o Windows Server 2019/2022|
|Memoria RAM | 8 GB mínimo (ideal 16 GB para producción estable)|
|Almacenamiento (SSD) | 256 GB SSD mínimo (ideal 512 GB si el producto de software almacena muchas evidencias)|
|Número de núcleos CPU | 4 núcleos mínimo (ideal 8 núcleos pata un producción estable)|
|Conexión de red | 1 Gbps o superior|

### Otros requisitos
* Recomendable tener sistema de backups automático (snapshot diarios/semanales).
* Debería contar con un firewall y protocolos de seguridad (SSL/TLS).
* Escalabilidad vertical u horizontal en caso de aumento de usuarios.

## 2.4.2 Para el cliente:
El entorno operativo de los clientes o usuarios que interactúen con el software debe contar con las siguientes características: 

Tabla 3. 
|Componente | Especificación|
|---------- | --------------|
|Sistema Operativo | Windows 10 o superior, macOS 11 o superior, Linux reciente (Ubuntu 20.04+)|
|Memoria RAM | 4 GB mínimo (ideal 8 GB para fluidez)|
|Almacenamiento (SSD) | 128 GB SSD mínimo (suficiente para navegación y carga de archivos)|
|Número de núcleos CPU | 2 núcleos mínimo (ideal 4 núcleos para rendimiento multitarea)|
|Conexión a internet| Mínimo de 5 Mbps de velocidad para un uso fluido del sistema|
|Resolución de pantalla| 1280x720 píxeles o superior|


### Navegadores web soportado

Tabla 4. 
|Navegador | Versión mínima recomendada|
|--------- | --------------------------|
|Google Chrome | Versión 100 o superior|
|Mozilla Firefox | Versión 100 o superior|
|Microsoft Edge | Versión 100 o superior|
|Safari | Versión 14 o superior (en macOS)|

### Otros requisitos: 
* Se recomienda que los navegadores estén actualizados para soportar correctamente WebSockets, notificaciones push, y tecnologías modernas (HTML5, CSS3, JavaScript ES6+, Django).
* Habilitación de cookies y JavaScript en el navegador.
* En caso de usar autenticación en dos pasos, tener acceso a un correo electrónico o dispositivo móvil para recibir códigos.
* Para app móvil, sería Android 10+ o iOS 13+

# 2.5 Restricciones de diseño e implementación

A continuación se muestran las restricciones para el equipo de desarrolladores: 
* Debe ser desarrollado en lenguaje Python. 
* Deben usar Django con framework.
* Debe usar una base de datos tipo SQLite. 
* La App web debe ser responsive (adaptable a diferentes dispositivos). 
* El código debe estar escrito en español. 

# 2.6 Documentación de usuario

### 2.6.1. Manual de usuario (PDF y en linea)
* Descripción general del sistema.
* Proceso de registro e inicio de sesión.
* Como crear un nuevo reclamo o sugerencia.
* Como hacer el seguimiento de un reclamo.
* Como recibir notificaciones o respuestas.
* Preguntas frecuentes.

### 2.6.2. Manual de administrador (PDF y en linea)
* Gestión de reclamos y sugerencias.
* Asignación de casos a responsables.
* Generación de reportes.
* Configuración del sistema y usuarios. 

### 2.6.3. Chatbot de asistencia en linea 
* Chatbot integrado en la aplicación para responder preguntas frecuentes, guiar al usuario en el uso del sistema y asistir en la creación o seguimiento de reclamos.
* Disponible el 99.9% del tiempo. 

# 2.7 Supuestos y dependencias

### 2.7.1 Supuestos 
* Se supone que los usuarios siempre tendrán acceso a una conexión de red confiable para utilizar la aplicación web.
* Se supone que habrá personal capacitado disponible para resolver problemas técnicos o asistir a usuarios.
* Se supone que los usuarios aceptarán las políticas de manejo de datos personales conforme a las leyes locales . 
* Se supone que habrá personal capacitado disponible para resolver problemas técnicos o asistir a usuarios.
* Se asume que la base de datos se gestionará en un entorno accesible y seguro, ya sea en la nube o en los servidores del cliente.4

### 2.7.2 Dependencias 
* Plataformas de Correo o Notificación.
* Chatbot o Asistente Virtual.
* Base de Datos Compartida o Centralizada.
* Frameworks y Bibliotecas. 


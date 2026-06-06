# Documentación proyecto ISO II

## Integrantes
| Nombre | Correo |
|----------|----------|
| David Blanco Bodas | David.Blanco5@alu.uclm.es |
| Guillermo Juárez García | Guillermo.Juarez@alu.uclm.es |
| Jaime Montalvo Alfageme | Jaime.Montalvo1@alu.uclm.es |
| Javier Rojo Salinas | Javier.Rojo3@alu.uclm.es |


## Descripción general
Se pretende desarrollar un sistema similar a Airbnb donde particulares puedan reservar y alquilar sus alojamientos.
Tanto inquilinos como propietarios deben registrarse previamente para utilizar el sistema
* **Los propietarios**, tras loguearse pueden dar de alta propiedades ofertandolas para ser alquiladas. Pueden definir si se permite la reserva directa o si desean confirmar o rechazar la reserva
* **Los inquilinos**, pueden primero buscar alojamiento con opciones como fecha, tipo de alojamiento o destino e incluso aplicar filtros avanzados para por ejemplo: ver aquellos alojamientos que ofrecen reserva directa
* Para la busqueda de alojamiento no es necesario haber iniciado sesión, pero no pueden realizar acciones como realizar una reserva o consultar las notificaciones
* Aquellos inquilinos logueados pueden completar la reserva con el método de pago preferido y en caso de no permitirse reserva directa se realiza una solicitud de reserva que deberá ser confirmada o rechazada por el propietario. Finalmente se notificará al inquilino el resultado en la sección de notificaciones

## Requisitos
### Funcionales

### 1. Gestión de usuarios
* Registro de usuarios (inquilinos y propietarios)
* Inicio y cierre de sesión
* Gestión de perfil (métodos de pago, datos personales, preferencias, etc)

### 2. Gestión de propiedades
* Alta de propiedades por parte de propietarios autenticados
* Clasificación de propiedades según el tipo
* Configuración de disponibilidad, precios y políticas de cancelación
* Opción para permitir reserva directa o solicitudes de reserva

### 3. Busqueda y filtrado de alojamientos
* Busqueda por destino, fechas, tipo de inmueble, etc
* Filtros avanzados: reserva inmediata, comodidades, politica de cancelacion, etc
* Visualización de resultados con detalles de cada propiedad

### 4. Lista de deseos
* Usuarios registrados pueden añadir propiedades a su lista de deseos

### 5. Proceso de reserva
* Inquilinos logueados pueden iniciar una reserva
* Si la propiedad permite reserva inmediata: se realiza el pago con el método preferido
* Si la propiedad requiere realizar la solicitud:
  * Se realiza la solicitud tras realizar el pago
  * El propietario recibe la solicitud y decide confirmar o rechazarla
  * El resultado de la solicitud se notifica al inquilino

### 6. Notificaciones
* Notificaciones automáticas en la plataforma para:
  * Gestionar solicitudes de reserva
  * Cambios en el estado de propiedades o solicitudes

### No funcionales

### 1. Usabilidad
- Interfaz intuitiva y fácil de usar para todos los perfiles de usuario. 
- Accesibilidad desde dispositivos móviles y de escritorio

### 2. Rendimiento
- Respuesta rápida en búsquedas y navegación. 
- Capacidad para manejar múltiples usuarios y transacciones simultáneamente

### 3. Seguridad
- Autenticación segura de usuario
- Protección de datos personales y financieros
- Procesamiento seguro de pagos (PCI-DSS)

### 4. Disponibilidad
- Alta disponibilidad desl sistema (24/7)
- Mecanismo de recuperación ante fallos

### 5. Escalabilidad
- Capacidad para crecer en número de usuarios, propiedades y transacciones sin degradar el rendimiento

### 6. Mantenibilidad
- Código modular y documentado para facilitar futuras mejoras o correcciones
- Registro de logs para auditoría y diagnóstico de errores

### 7. Compatibilidad
- Compatible con los principales navegadores web
- Integración con pasarelas de pago (Visa, MasterCard, PayPal)


## Objetivo
Desarrollar un sistema similar a Airbnb con el que particulares puedan dar de alta sus propiedades y así puedan ser reservadas por usuarios con rol de inquilino

## Roles del Sistema
* **Propietario**: encargado de publicar sus propiedades, administrar la disponibilidad de sus inmuebles y confirmar las reservas.
* **Inquilino**: usuario que puede buscar alojamientos, realizar reservas y efectuar pagos dentro de la plataforma
* Cabe recalcar que un usuario puede cambiar de rol, teniendo propiedades dadaas de alta tiene rol de propietario pero puedo cambiar a vista de inquilino para reservar propiedades

## Funcionalidades Principales
```text
Funcionalidades Prinicipales
|
├── Gestion de Usuarios
|   |
│   ├── Registro de Propietarios e Inquilinos
|   |
│   └── Autenticacion segura de acceso
|
├── Gestion de Propiedades
|    |
|    ├── Alta y edición de propiedades por parte de propietarios
|    |
|    └── Administración de disponibilidad y detalles del inmueble
|
├── Busqueda de inmuebles
|    |
|    ├── Filtros avanzados
|    |    |
|    |    ├── Reserva inmediata
|    |    |
|    |    ├── Comodidades especificas
|    |    |
|    |    └── Politicas de cancelacion
|    |
|    └── Resultados dinámicos y actualizados
|
├── Reserva y pagos
|    |
|    ├── Reserva inmediata o mediante solicitud
|    |
|    ├── Procesamiento de pagos electrónicos
|    |
|    └── Confirmación y notificación de estado de reserva
|
├── Lista de Deseos
|    |
|    ├── Creacion por parte del usuario
|    |
|    └── Almacenamiento de alojamientos favoritos
|
└── Notificaciones automáticas
     |
     ├── Confirmación de reservas
     |
     └── Rechazo o cancelación de solicitudes
```

## Tecnologia usada
Para este proyecto usaremos como base de datos H2, (se ha cambiado a postgreSQL en servidor AWS) y java 21 como lenguaje de programación junto con Springboot React y Maven




















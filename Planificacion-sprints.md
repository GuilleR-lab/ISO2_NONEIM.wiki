Planificacion Sprints
=================================================
Para el desarrollo del proyecto se emplea una combinación de la metodología Scrum con un panel Kanban para el seguimiento de tareas. Cada sprint tiene una duración de una semana.

---------------------

## Sprint 0 - Preparación inicial
   - Objetivo: establecer la base del proyecto y preparar el entorno de desarrollo.
   - Tareas realizadas:

      - Creación del backend y frontend básicos sobre los que se iterará.

      - Configuración del repositorio y del panel Kanban.

      - Definición inicial del backlog del producto.

---------------------

## Sprint 1 - Requisitos y configuración
   - Objetivo: definir requisitos funcionales y preparar la infraestructura del proyecto.
   - Tareas realizadas:

      - Recopilación de requisitos funcionales y no funcionales.

      - Creación del plan de gestión de la configuración.

      - Generación de documentación en el directorio /docs.

      - Diseño e implementación de la base de datos.

      - Inicio de la modificación de los formularios de login y registro en el frontend.

---------------------

## Sprint 2 - Desarrollo del backend y mejoras en frontend
   - Objetivo: avanzar en la implementación de la lógica del backend y conectar con el frontend.
   - Tareas realizadas:

      - Creación de las entidades necesarias en el backend.

      - Implementación y mejora de los formularios del frontend.

      - Modificación y extensión de la API REST de usuarios.

---------------------
## Sprint 3 - SonarCloud y Gestión de sesiones
   - Objetivo: añadir la gestión de sesiones en frontend y añadir SonarCloud al proyecto
   - Tareas realizadas:
    
      - Añadir la configuracion en UsuarioController

      - Añadir la configuracion en las clases de servicio del usuario

      - Actualizar las clases de frontend con la configuracion oportuna


---------------------

## Sprint 4 - Opciones de usuario y gestion de sesiones
   - Objetivo: añadir opciones del usuario como la posibilidad de acceder a la vista de propietario, perfil de usuario, agregar opciones del buscador y solucionar problemas de sesion
   - Tareas realizadas:

      - Completar diagrama UML

      - Agregar filtros de fechas, destino y viajeros para el buscador

      - Agregar opcion "hazte propietario" para inquilinos

      - Gestionar cookies para la sesion de usuario

      - Solucionar problemas con la sesion en frontend

---------------------

## Sprint 5 - Gestion de inmuebles y rediseño de Usuario
   - Objetivo: comenzar con la gestión de los inmueble y rediseñar atributos de usuario
   
   - Tareas realizadas:
  
      - Agregar opción de reserva para cada alojamiento disponible

      - Opcion para ver la disponibilidad de cada alojamiento

      - Añadir metodo de pago para realizar la reserva

      - Rediseño de Usuario:
          
          - Añadir el campo Nombre de Usuario, para diferenciar entre Nombre de usuario y nombre completo(de persona)

          - Descomponer el campo direccion en diferentes campos(calle, ciudad, codigo postal, edificio...)

---------------------

## Sprint 7 - Gestión de inmuebles, lista de deseos y gestión de usuarios
   - Objetivo: Añadir los diferentes formularios y componentes para llevar a cabo la gestion de los inmuebles, implementar la funcionalidad de lista de deseos y añadir la vista de inquilino y de propietario

   - Tareas realizadas:
       
      - Formulario de alta de inmueble para propietario en pagina de perfil

      - Gestion de solicitudes para el propietario (aceptar/rechazar)

      - Notificaciones al inquilino cuando se acepta o rechaza la solicitud

      - Lista de deseos (añadir/quitar inmuebles)

      - Pagina de confirmacion de reserva

      - Gestion de pagos

      - Flujo de solicitud de reserva

      - Flujo de reserva directa

      - Rol de inquilino / propietario en el login

      - Añadir funcionalidad de botones para editar o eliminar un inmueble

---------------------

## Sprint 8 - Reservas, formulario de inmuebles y arreglo de logica de reserva y rol de propietario
   - Objetivo:

   - Tareas realizadas:

      - Formulario de alta y edición de inmuebles (revisión del sprint 7)

      - Modelo Reserva actualizado con campo inquilino

      - Modelo SolicitudReserva actualizado con fechaInicio y fechaFin

      - Seccion Mis Reservas en perfil del inquilino

      - Pagina /reservar/:id con seleccion de fechas y metodos de pago

      - Validacion de fechas solapadas al reservar

      - Endpoint POST /api/reservas/reservar con flujo directo y mediante solicitud
 
      - Botones para editar y eliminar un inmueble (revisión del sprint 7)

      - Cambio efectivo de rol (revisión del sprint 7)

      - Cambio de lógica en la reserva (tanto inquilimos como propietarios pueden reservar, siempre q no intenten reserva su propio inmueble)

---------------------

## Sprint 9 - Notificaciones, vista de inquilino y gestion de solicitudes
   - Objetivo: implementar en frontend la vista de inquilino y completar el flujo de solicitudes aceptadas o rechazadas desde la perspectiva de inquilino mediante la notificacion del resultado

   - Tareas realizadas:

      - Modificacion de entidades
      
      - Modificaciones de Controller, Service y Repository

      - Añadir la pagina de gestion de solicitudes (vista de propietario)

      - Añadir las funciones de solicitudes de reserva (inquilino)

      - Implementar la vista de inquilino en el frontend

      - Gestion de notificaciones de peticiones y solicitudes (fix)

      - Solucionar solapamiento de Mis Reservas en el perfil (fix)

---------------------

## Sprint 10 - Configuración de SonarQube
   - Objetivo: de forma similar a como se hizo en el sprint 3 con SonarCloud, establecer la configuración y añadir reglas de calidad en SonarQube

   - Tareas realizadas:
      
      - Configurar el análisis de Sonar para el proyecto

      - Añadir nuevas reglas en SonarQube

---------------------

## Sprint 11 - Testing
   - Objetivo: Realizar los tests oportunos del backend para las clases de model, service y controller

   - Tareas realizadas:
      
      - Tests de Model

      - Tests de Service

      - Tests de Controller

---------------------

## Sprint 12 - Gestion de contraseñas y de sesion
   - Objetivo: se realiza este sprint para llevar a cabo una mejor gestion de la sesion con cookies y almacenar contraseñas hasheadas. También se lleva a cabo el cambio de BD de H2 a un servidor AWS con PostgreSQL

   - Tareas realizadas:

      - Almacenar contraseñas hasheadas en lugar de texto plano

      - Gestion de la sesion con cookies

      - Migracion de H2 a PostgreSQL

      - Testing controller (estos tests se planificaron en el sprint anterior, pero no se terminaron)

---------------------



















## Project finish level

Level 9 of the requirements sheet

## Application description

FastMusik es un punto de encuentro para los amantes de la música donde los usuarios pueden buscar sus canciones favoritas y encontrar otras nuevas, conocer datos interesantes de cualquier single, dar like a aquellos que más te gusten, conversar con otros usuarios con tus mismos gustos musicales y todo ello navegando con seguridad gracias al sistema de soporte

El proyecto se ha desarrollado usando como stack tecnológico el conocido como MERN (Mongo, Express, React y Nodejs). En el apartado de despliegue e integración continua, se utilizaron Jest, Github Actions y Okteto. Por último, para la gestión del código se ha utilizado una organización de Github con multi-repo y usando Github Flow para los cambios. 

## Microservice descomposition

La aplicación se divide en 5 microservicios: canciones, usuarios, mensajería, soporte y, por último, una API Gateway. Todos ellos se integran a través del backend para compartir y completar la información. Estos se integran a su vez con APIs externas como DeepL, Spotify, SendGrid y PurgoMalum. Se deben comentar las características de la API Gateway, como su función de centralizadora de operaciones y para la autenticación de usuarios

### Microservicio de usuarios

El modelado de datos de este microservicio se basa en una única entidad, llamada Usuarios, que contiene toda la información necesaria para la gestión de los mismos. Con ella se presentan las siguientes funcionalidades: operaciones CRUD de la entidad, gestión de credenciales, registro y control de usuarios en los clientes y comprobación de texto ofensivo. Como puntos destacables, está el uso de una API externa, PurgoMalum, para comprobar los textos que se introducen en el sistema; la autenticación que permite el control de la sesión del usuario y la centralización de la información de los usuarios.

### Microservicio de canciones

El modelado de datos de este microservicio se basa en las entidades de Likes y Canciones, las cuales contienen toda la información necesaria para almacenar la música. Este servicio presenta funcionalidades como la obtención de canciones desde Spotify, un sistema colaborativo de información de canciones, operaciones CRUD de las entidades y reproducción multimedia. Como puntos destacables, está el uso de la API de Spotify para alimentar la base de datos propia y la integración con otros microservicios para mostrar los gustos de los usuarios y el envío automático de correcciones en los errores de información

### Microservicio de mensajes

El modelado de datos de este microservicio se basa en las entidades de Salas y Mensajes, las cuales contienen toda la información para posibilitar las conversaciones entre usuarios del sistema. Este servicio presenta funcionalidades como la recuperación de entidades con paginación, la traducción del texto de los mensajes, las operaciones CRUD de ambas entidades y el reporte de mensajes ofensivos. Como puntos destacables, el uso de la API externa de DeepL para la traducción y la integración interna para los reportes usando mecanismos de rollback ante fallos.

### Microservicio de soporte

El modelado de datos de este microservicio se basa en las entidades de Tickets y Reports, las cuales contienen toda la información necesaria para mantener el control y el buen funcionamiento del sistema. Este servicio presenta funcionalidades como el envío de notificaciones a los usuarios, las operaciones CRUD con las entidades y la gestión de incidencias. Como puntos destacables están el uso de una API externa para enviar correos, la tolerancia a fallos desplegando un cliente aparte para la gestión de incidencias y el mecanismo de rollback incluido en la integración con los diferentes microservicios.

### Aspectos relevantes

Como aspectos relevantes de la aplicación en general se tiene el despliegue en un mismo cliente con rutas y navegación, el uso de Redux en gran parte del frontend, la cobertura de varios componentes de la interfaz de usuario, la documentación mediante swagger de todas las APIs, el uso de una API Gateway que controla la autenticación de los usuarios y, por último, el despliegue común en un mismo namespace de Oktet

## Customer agreement

## Capacity analysis

## REST description

## Requirements description

## Effort analysis
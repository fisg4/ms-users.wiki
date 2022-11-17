El microservicio de Usuario es el responsable de gestionar todas las peticiones de conexión con la aplicación para la autenticación de datos personales de los usuarios de la aplicación. En concreto, se tramitarán las conexiones de los usuarios para mantener un histórico de sus datos, canciones y reportes.


# Entidades 
## Usuario

    user_id
    name
    surname
    phone
    mail

# CRUD

    (CREATE) Create user
    (READ) List users (only for admin)
    (UPDATE) Edit user
    (DELETE) Delete user

# Endpoints

    GET /users
    GET /users/:id
    POST /users
    PATCH /users/:id
    DELETE /users/:id

# Integración con APIs internas

Usuario se conecta directamente con las APIs de mensajería, canciones y soporte. La ocasión en las que se ejecuta la integración es la siguiente:

    Un Report es aceptado por un técnico como ofensivo, se elimina el mensaje y se actualiza el Usuario aumentando el número de mensajes eliminados:
        (Messages) DELETE messages
        (Users) PATCH users

# Integración con API externa

Usuario está asociada con una API de login, Google OAuth. Esta se emplea para autenticar usuarios más rapidamente, sin necesidad de pasar por un formulario propio y reaprovechar las cuentas Google de los usuarios.
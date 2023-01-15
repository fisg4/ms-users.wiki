The User MS is responsible for managing all connection requests to the application for the authentication of personal data of the application users. Specifically, it will process user connections to maintain a history of their data, songs and reports.


# Entities 
## User
User MS defines an "User" entity with the following attributes:

    (int) user_id
    (str) username
    (str) mail
    (str) password
    (str) role
    (str) plan

# CRUD
## CREATE
- Create user

## READ
- List user info (own user)

## UPDATE
- Update user info (own user)

## DELETE
- Delete user (own user)

# Endpoints
 The endpoint documentation is accesible through: [Swagger UI](https://users-fastmusik-marmolpen3.cloud.okteto.net/api-docs/)

# Integration with internal APIs

User connects directly to the messaging, songs and support APIs. The occasion in which the integration is executed is as follows:

1. A Report is accepted by a technician as offensive, the message is deleted and User is updated by increasing the number of deleted messages:
        
    (Messages) DELETE messages

    (Users) PATCH users

# Integration with external APIs

User is associated with a Bad Word Checker API, [Purgo Malum](https://rapidapi.com/community/api/purgomalum-1/). This is used to check if users have introduced bad words in the create and update form. In this way, we let all this validation to an external agent, that will be updated with any new bad word without us needing to update anything.
# API документация

Каждый сервис содержит OpenAPI спецификацию:

- Auth Service: /Auth_Service/openapi.yaml
- User Service: /User_Service/openapi.yaml
- Request Service: /Request_Service/openapi.yaml

## Основные endpoints

### Auth

POST /auth/login  
POST /auth/register  

### Users

GET /users  
POST /users  
PUT /users/{id}  

### Requests

GET /requests  
POST /requests  

## Формат данных

Все ответы возвращаются в формате JSON.
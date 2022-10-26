# Общая информация
Backend содержит в себе HTTP REST API и WebSocket-сервер.

HTTP REST API будет использоваться только для двух функций:
1. Регистрация
2. Авторизация

После успешной регистрации/авторизации установится WebSocket-соединение и дальнейшее общение с сервером будет происходить только по протоколу WebSocket.

# HTTP REST API
### Обработка ошибок от сервера
В случае ошибки сервер вернет HTTP статус код не равный 200 и объект ошибки в виде JSON:
```json
{
  "status": 0,
  "error": {
    "code": 105,
    "message": "user not found"
  }
}
```
где
status = 0 означает ошибку (в случае успеха status будет 1)

error - объект ошибки, который содержит числовой код ошибки и описание ошибки на английском языке.

Сервер всегда будет возвращать одинаковый объект ошибки.

Планируется составить список возможных кодов ошибок на отдельной странице.

### Метод регистрации

API-метод: POST https://renju24.com/api/v1/sign_up

Тело запроса (JSON):
```json
{
	"username": "username",
	"email": "email@email.com",
	"password": "password1",
	"repeated_password": "password1"
}
```
Тело ответа (JSON):
```json
{
	"status": 1,
	"token": "<JWT_TOKEN>"
}
```
Полученный JWT_TOKEN нужно надежно сохранить в мобильном приложении и добавлять его в заголовок Authorization: Bearer <JWT_TOKEN> при последующих запросах.

На фронте ничего делать не надо, так как сервер сам установит токен в защищенную http-only куку.

Возможные коды ошибок и их описания:
```
Код 100 (invalid JSON body)             Неправильное тело запроса. Ошибка на стороне приложения или сайта.
Код 101 (internal server error)         Внутреняя ошибка сервера (например, если база данных упала).
Код 200 (username is required)          Забыли прислать username.
Код 201 (username is already taken)     Username уже занят.
Код 202 (email is required)             Забыли прислать email.
Код 203 (email is already taken)        Email уже занят.
Код 204 (password is required)          Забыли прислать пароль.
Код 205 (repeated_password is required) Забыли прислать повторный пароль.
Код 206 (invalid username length)       Невалидная длина username. Разрешено от 4 до 32.
Код 207 (invalid email)                 Невалидный email.
Код 208 (invalid email length)          Невалидная длина email. Разрешено от 5 до 84.
Код 209 (invalid password length)       Невалидная длина пароля. Разрешено от 8 до 64.
Код 210 (invalid password character)    Пароль содержит недопустимые символы. Разрешены только латиница и цифры.
Код 211 (missing letter character)      Пароль должен содержать хотя бы одну букву.
Код 214 (missing digit character)       Пароль должен содержать хотя бы одну цифру.
Код 215 (passwords are not equal)       Пароли не совпадают.
```
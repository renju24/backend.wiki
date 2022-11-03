# Общая информация
Backend состоит из:
1. HTTP REST API ```https://renju24.com/api/v1/<api_method>```
2. WebSocket API ```wss://renju24.com/connection/websocket```

HTTP REST API используется только для следующих задач:
1. Регистрация: ```POST https://renju24.com/api/v1/sign_up```
2. Авторизация: ```POST https://renju24.com/api/v1/sign_in```
3. Пинг серера: ```GET https://renju24.com/api/v1/ping```

После успешной регистрации/авторизации нужно будет установить WebSocket-соединение с сервером и дальше общаться через него.

Смотреть раздел [Документация WebSocket API](https://github.com/renju24/backend/wiki#%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-websocket-api).

# Документация HTTP REST API
### Обработка ошибок от сервера
Если API вернул HTTP статус код != 200, значит в теле ответа будет лежать объект ошибки в виде JSON:
```json
{
	"error": {
		"code": 105,
		"description": "user not found"
	}
}
```
code - числовой код ошибки

description - описание ошибки на английском языке.

В зависимости от кода ошибки фронту и мобильному приложению нужно будет исполнять дальнейшую логику.

### Регистрация

```POST https://renju24.com/api/v1/sign_up```

Тело запроса (JSON):
```json
{
	"username": "username",
	"email": "email@email.com",
	"password": "password1",
	"repeated_password": "password1"
}
```
Успешный ответ от сервера (JSON):
```json
{
	"token": "TOKEN"
}
```
Полученный token нужно надежно сохранить в мобильном приложении. В дальнейшем он потребуется для подключения к WebSocket серверу.

На фронте сохранять необязательно, так как сервер сам установит токен в защищенную http-only куку.

Возможные коды ошибок и их описания:
```
Код 100 (invalid JSON body)             Неправильный JSON в теле запроса. Ошибка на стороне приложения или сайта.
Код 101 (internal server error)         Ошибка на стороне сервера (например, если база данных упала).
Код 200 (username is required)          При регистрации не прислали username.
Код 202 (email is required)             При регистрации не прислали email.
Код 204 (password is required)          При регистрации не прислали пароль.
Код 205 (repeated_password is required) При регистрации не прислали повторный пароль.
Код 201 (username is already taken)     Пользователь с таким username уже зарегистрирован.
Код 203 (email is already taken)        Пользователь с таким email уже зарегистрирован.
Код 206 (invalid username length)       Невалидная длина username. Разрешено от 4 до 32 символов.
Код 207 (invalid email)                 Невалидный email. Например, если не содержит символ @.
Код 208 (invalid email length)          Невалидная длина email. Разрешено от 5 до 84 символов.
Код 209 (invalid password length)       Невалидная длина пароля. Разрешено от 8 до 64 символов.
Код 210 (invalid password character)    Пароль содержит недопустимые символы. Разрешены только латиница и цифры.
Код 211 (missing letter character)      Пароль должен содержать хотя бы одну букву.
Код 214 (missing digit character)       Пароль должен содержать хотя бы одну цифру.
Код 215 (passwords are not equal)       Пароли не совпадают.
```
### Авторизация

```POST https://renju24.com/api/v1/sign_in```

Тело запроса (JSON):
```json
{
	"login": "username или email",
	"password": "пароль"
}
```
Успешный ответ от сервера (JSON):
```json
{
	"token": "TOKEN"
}
```

Возможные коды ошибок и их описания:
```
Код 100 (invalid JSON body)     Неправильный JSON в теле запроса. Ошибка на стороне приложения или сайта.
Код 101 (internal server error) Ошибка на стороне сервера (например, если база данных упала).
Код 103 (invalid credentials)   Неправильный пароль.
Код 105 (user not found)        Пользователь с таким логином не найден.
```
### Пинг

```GET https://renju24.com/api/v1/ping```

Метод нужен, чтобы быстро глянуть через браузер, жив ли сервер или нет.

Успешный ответ от сервера (Строка):
```PONG```

# Документация WebSocket API

Сервер написан с использованием библиотеки [centrifuge](https://github.com/centrifugal/centrifuge).

Для общения с сервером по протоколу WebSocket нужно использовать следующие библиотеки:

Для фронта https://github.com/centrifugal/centrifuge-js

Для Android https://github.com/centrifugal/centrifuge-java

Изучение библиотек не займет много времени (час-два). По всем непонятным вопросам обращаться к Арману.

### Подключение к WebSocket серверу
WebSocket API находится по адресу ```wss://renju24.com/connection/websocket```

Примеры подключения можно посмотреть в указанных выше клиентских библиотеках.

В мобильном приложении нужно не забыть вызвать метод centrifuge.setToken("TOKEN") перед подключением.

На фронте это необязательно - сервер возьмет токен из куки.

После успешного подключения, сервер вернет информацию о пользователе в виде JSON:
```json
{
	"id": 2,
	"username": "user2",
	"email": "user2@gmail.com",
	"ranking": 400
}
```

### Получение информации о пользователе
Метод может использоваться, если нужно получить информацию как о себе (личный кабинет), так и о другом пользователе - например, если мы зашли на страницу другого пользователя и нужно показать его username и рейтинг.

RPC метод ```get_user```

Тело запроса (JSON):
```json
{
	"username": "user4"
}
```
Ответ (JSON):
```json
{
	"id": 4,
	"username": "user4",
	"email": "email придет если получаем инфу о самом себе, у других пользователей email не показывается",
	"ranking": 400
}
```
### Получение истории партий

Метод может использоватья для получения как собственной истории партий, так и любого другого игрока по его username.

RPC метод ```game_history```

Тело запроса (JSON):
```json
{
	"username": "user4"
}
```
Ответ (JSON):
```json
{
	"games": [
		{
			"id": 1,
			"black_username": "user1",
			"white_username": "user4",
			"winner": "user1"
		},
		{
			"id": 13843,
			"black_username": "user4",
			"white_username": "user3",
			"winner": null
		}
	]
}
```
### Поиск пользователей
RPC метод ```find_users```

Метод может использоваться для поиска всех или одного пользователя по username.

Например, если у нас есть пользователи user1, user3, great_user, то при поиске по строке uSeR мы должны будем получить всех этих пользователей.

Тело запроса (JSON):
```json
{
	"username": "uSeR"
}
```
Ответ (JSON):
```json
{
	"users": [
		{
			"id": 1,
			"username": "user1",
			"ranking": 100
		},
		{
			"id": 3,
			"username": "user3",
			"ranking": 300
		},
		{
			"id": 15,
			"username": "great_user",
			"ranking": 607
		}
	]
}
```
### Вызов пользователя на игру
RPC метод ```call_for_game```

Тело запроса (JSON):
```json
{
	"username": "username того, кого вызываем на игру"
}
```
Ответ (JSON):
```json
{
	"status": "ok"
}
```
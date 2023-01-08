# Общая информация
Backend состоит из:
1. HTTP REST API ```https://renju24.com/api/v1/<api_method>```
2. WebSocket API ```wss://renju24.com/connection/websocket```

HTTP REST API используется для следующих задач:
1. Регистрация (плейн): ```POST https://renju24.com/api/v1/sign_up```
2. Авторизация (плейн): ```POST https://renju24.com/api/v1/sign_in```
3. OAuth2 авторизация: ```GET https://renju24.com/api/v1/oauth2/<platform>/<service>```
4. Пинг сервера: ```GET https://renju24.com/api/v1/ping```

После успешной регистрации/авторизации нужно будет установить WebSocket-соединение с сервером и дальше общаться через него.

Смотреть раздел [Документация WebSocket API](https://github.com/renju24/backend/wiki#%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-websocket-api).

# OAuth2 Авторизация
Можно протестировать тут https://renju24.com.

#### Поддерживаемые платформы
1. Google
2. Яндекс
3. ВК

#### Общая информация
Вся логика авторизации происходит на стороне бекенда.

Все, что нужно сделать на клиенте или на сайте - это показать кнопку, которая при нажатии будет вести на одну из ссылок выше.

Когда пользователь перейдет по ссылке, запустится процесс авторизации и в случае успеха, произойдет редирект либо на сайт, либо в приложение.
### Получение доступных сервисов OAuth2 авторизации:
```GET https://renju24.com/api/v1/oauth2/<platform>/services```
#### Описание
Метод используется для получения доступных сервисов OAuth2 авторизации для конкретной платформы (web или android).

Метод вернет картинку (иконку) сервиса и его URL, на который нужно перевести пользователя при клике на картинку.
#### Ответ
Пример ответа для ```GET https://renju24.com/api/v1/oauth2/web/services```
```json
[
	{
		"name": "google",
		"image": "https:/renju24.com/assets/images/logos/google.svg",
		"url": "https://renju24.com/api/v1/oauth2/web/google"
	},
	{
		"name": "yandex",
		"image": "https:/renju24.com/assets/images/logos/yandex.svg",
		"url": "https://renju24.com/api/v1/oauth2/web/yandex"
	},
	{
		"name": "vk",
		"image": "https:/renju24.com/assets/images/logos/vk.svg",
		"url": "https://renju24.com/api/v1/oauth2/android/yandex"
	}
]
```
Пример ответа для ```GET https://renju24.com/api/v1/oauth2/android/services```
```json
[
	{
		"name": "google",
		"image": "https:/renju24.com/assets/images/logos/google.svg",
		"url": "https://renju24.com/api/v1/oauth2/android/google"
	},
	{
		"name": "yandex",
		"image": "https:/renju24.com/assets/images/logos/yandex.svg",
		"url": "https://renju24.com/api/v1/oauth2/android/yandex"
	},
	{
		"name": "vk",
		"image": "https:/renju24.com/assets/images/logos/vk.svg",
		"url": "https://renju24.com/api/v1/oauth2/android/yandex"
	}
]
```
# Документация HTTP REST API
### Обработка ошибок от сервера
Если API вернул HTTP статус код != 200, значит в теле ответа будет лежать объект ошибки в виде JSON:
```json
{
	"error": {
		"code": 414,
		"message": "email is already taken",
		"temporary": false 
	}
}
```
**code** - числовой код ошибки

**message** - описание ошибки на английском языке.

**temporary** - флаг, показывающий, временная ли ошибки или нет. (Например, если база упала, то это временная ошибка, а если пароль неправильный, то постоянная)

В зависимости от кода ошибки фронту и мобильному приложению нужно будет исполнять дальнейшую логику.
### Регистрация
```POST https://renju24.com/api/v1/sign_up```
#### Описание
После успешной регистрации метод вернет токен, который нужно сохранить в мобильном приложении. В дальнейшем он потребуется для подключения к WebSocket серверу.

На фронте сохранять не нужно, так как сервер сам установит токен в защищенную http-only куку.
#### Запрос
```json
{
	"username": "username",
	"email": "email@email.com",
	"password": "password1",
	"repeated_password": "password1"
}
```
#### Ответ
```json
{
	"token": "TOKEN"
}
```
#### Возможные ошибки
```
Код 100 (internal server error)         Ошибка на стороне сервера (например, если база данных упала).
Код 107 (bad request)                   Плохой запрос (ошибка на стороне фронта или мобильного приложения).

Код 401 (username is required)          Не прислали username.
Код 402 (email is required)             Не прислали email.
Код 403 (password is required)          Не прислали пароль.
Код 404 (repeated_password is required) Не прислали повторный пароль.
Код 405 (invalid username length)       Невалидная длина username. Разрешено от 4 до 32 символов.
Код 418 (invalid username character)    Username содержит недопустимые символы. Разрешены только a-z, 0-9, . и _.
Код 406 (invalid email)                 Невалидный email. Например, если не содержит символ @.
Код 407 (invalid email length)          Невалидная длина email. Разрешено от 5 до 84 символов.
Код 408 (invalid password length)       Невалидная длина пароля. Разрешено от 8 до 64 символов.
Код 409 (invalid password character)    Пароль содержит недопустимые символы. Разрешены только латиница и цифры.
Код 410 (missing letter character)      Пароль должен содержать хотя бы одну букву.
Код 411 (missing digit character)       Пароль должен содержать хотя бы одну цифру.
Код 412 (passwords are not equal)       Пароли не совпадают.
Код 413 (username is already taken)     Пользователь с таким username уже зарегистрирован.
Код 414 (email is already taken)        Пользователь с таким email уже зарегистрирован.
Код 415 (invalid credentials)           Неправильный пароль.
Код 416 (user not found)                Пользователь с таким логином не найден.
```
### Авторизация
```POST https://renju24.com/api/v1/sign_in```
#### Описание
После успешной авторизации метод вернет токен, который нужно сохранить в мобильном приложении. В дальнейшем он потребуется для подключения к WebSocket серверу.

На фронте сохранять не нужно, так как сервер сам установит токен в защищенную http-only куку.
#### Запрос
```json
{
	"login": "username или email",
	"password": "пароль"
}
```
#### Ответ
```json
{
	"token": "TOKEN"
}
```
#### Возможные ошибки
```
Код 100 (internal server error) Ошибка на стороне сервера (например, если база данных упала).
Код 107 (bad request)           Плохой запрос (ошибка на стороне фронта или мобильного приложения).

Код 415 (invalid credentials)   Неправильный пароль.
Код 416 (user not found)        Пользователь с таким логином не найден.
```
### Пинг
```GET https://renju24.com/api/v1/ping```
#### Описание
Метод нужен, чтобы быстро глянуть через браузер, жив ли сервер или нет.

# Документация WebSocket API

Сервер написан с использованием библиотеки [centrifuge](https://github.com/centrifugal/centrifuge).

Для общения с сервером по протоколу WebSocket нужно использовать следующие библиотеки:

Для фронта https://github.com/centrifugal/centrifuge-js

Для Android https://github.com/centrifugal/centrifuge-java

Изучение библиотек не займет много времени (час-два). По всем непонятным вопросам обращаться к Арману.

## Подключение к WebSocket серверу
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
## RPC методы
### Получение информации о пользователе
Метод ```get_user```
#### Описание
Метод может использоваться, если нужно получить информацию как о себе (личный кабинет), так и о другом пользователе - например, если мы зашли на страницу другого пользователя и нужно показать его username и рейтинг.
#### Запрос
```json
{
	"username": "user4"
}
```
#### Ответ
```json
{
	"id": 4,
	"username": "user4",
	"email": "email придет если получаем инфу о самом себе, у других пользователей email не показывается",
	"ranking": 400
}
```
#### Возможные ошибки
```
Код 100 (internal server error) Ошибка на стороне сервера (например, если база данных упала).
Код 101 (unauthorized)          Пользователь не авторизован. Нужно вернуть его на страницу входа.
Код 107 (bad request)           Плохой запрос (ошибка на стороне фронта или мобильного приложения).

Код 401 (username is required)  Не прислали username.
Код 416 (user not found)        Пользователь с таким username не найден.
```
### Получение истории партий
Метод ```game_history```
#### Описание
Метод может использоватья для получения как собственной истории партий, так и любого другого игрока по его username.
#### Запрос
```json
{
	"username": "user4"
}
```
#### Ответ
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
#### Возможные ошибки
```
Код 100 (internal server error) Ошибка на стороне сервера (например, если база данных упала).
Код 101 (unauthorized)          Пользователь не авторизован. Нужно вернуть его на страницу входа.
Код 107 (bad request)           Плохой запрос (ошибка на стороне фронта или мобильного приложения).

Код 401 (username is required)  Не прислали username.
```
### Поиск пользователей
Метод ```find_users```
#### Описание
Метод может использоваться для поиска всех или одного пользователя по username.

Например, если у нас есть пользователи user1, user3, great_user, то при поиске по строке uSeR мы должны будем получить всех этих пользователей.

#### Запрос
```json
{
	"username": "uSeR"
}
```
#### Ответ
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
#### Возможные ошибки
```
Код 100 (internal server error) Ошибка на стороне сервера (например, если база данных упала).
Код 101 (unauthorized)          Пользователь не авторизован. Нужно вернуть его на страницу входа.
Код 107 (bad request)           Плохой запрос (ошибка на стороне фронта или мобильного приложения).

Код 401 (username is required)  Не прислали username.
```
### Получение топ 10 игроков
Метод ```top_10```
#### Ответ
```json
{
	"users": [
		{
			"id": 3,
			"username": "user3",
			"ranking": 700
		},
		{
			"id": 1,
			"username": "user1",
			"ranking": 350
		},
		{
			"id": 2,
			"username": "great_user",
			"ranking": 280
		}
	]
}
```
#### Возможные ошибки
```
Код 100 (internal server error) Ошибка на стороне сервера (например, если база данных упала).
Код 101 (unauthorized)          Пользователь не авторизован. Нужно вернуть его на страницу входа.
```
### Вызов пользователя на игру
Метод ```call_for_game```
#### Запрос
```json
{
	"username": "username того, кого вызываем на игру"
}
```
#### Ответ
```json
{
	"game_id": 42
}
```
#### Возможные ошибки
```
Код 100 (internal server error)           Ошибка на стороне сервера (например, если база данных упала).
Код 101 (unauthorized)                    Пользователь не авторизован. Нужно вернуть его на страницу входа.
Код 107 (bad request)                     Плохой запрос (ошибка на стороне фронта или мобильного приложения).

Код 401 (username is required)            Не прислали username.
Код 416 (user not found)                  Пользователь с таким username не найден.
Код 417 (can't call yourself for a game)  Пользователь пытается вызвать на игру самого себя.
Код 419 (inviter already playing a game)  Пользователь (инвайтер) уже играет партию на другом устройстве.
Код 420 (opponent already playing a game) Пользователь (противник) уже играет партию.
```
### Отказ пользователя от игры
Метод ```decline_game_invitation```
#### Запрос
```json
{
	"game_id": 42
}
```
#### Ответ
```json
{}
```
#### Возможные ошибки
```
Код 100 (internal server error) Ошибка на стороне сервера (например, если база данных упала).
Код 101 (unauthorized)          Пользователь не авторизован. Нужно вернуть его на страницу входа.
Код 103 (permission denied)     Пользователь не имеет доступа к этой партии.
Код 107 (bad request)           Плохой запрос (ошибка на стороне фронта или мобильного приложения).
```
### Согласие пользователя на игру. Начало партии.
Метод ```accept_game_invitation```
#### Запрос
```json
{
	"game_id": 42
}
```
#### Ответ
```json
{}
```
#### Возможные ошибки
```
Код 100 (internal server error) Ошибка на стороне сервера (например, если база данных упала).
Код 101 (unauthorized)          Пользователь не авторизован. Нужно вернуть его на страницу входа.
Код 103 (permission denied)     Пользователь не имеет доступа к этой партии.
Код 107 (bad request)           Плохой запрос (ошибка на стороне фронта или мобильного приложения).
```
### Отправка хода
Метод ```make_move```
#### Запрос
```json
{
	"game_id": 42,
	"x_coordinate": 0,
	"y_coordinate": 14
}
```
#### Ответ
```json
{}
```
#### Возможные ошибки
```
Код 100 (internal server error)                     Ошибка на стороне сервера (например, если база данных упала).
Код 101 (unauthorized)                              Пользователь не авторизован. Нужно вернуть его на страницу входа.
Код 103 (permission denied)                         Пользователь не имеет доступа к этой партии.
Код 107 (bad request)                               Плохой запрос (ошибка на стороне фронта или мобильного приложения).

Код 421 ("game not found")                          Игра не найдена.
Код 422 ("game is not active")                      Игра больше не активна.
Код 423 ("first move should be made by black user") Первый ход должны делать черные.
Код 424 ("first move should be in board's center")  Первый ход должен быть в центр доски.
Код 425 ("coordinates outside the board")           Координаты выходят за пределы доски.
Код 426 ("field is already taken")                  Поле уже занято.
Код 427 ("invalid turn")                            Не ваш ход.
```
# События
Все события имеют следующей вид JSON:
```json
{
	"event_type": "название события",
	"data": {}
}
```
**data** - необязательный объект, содержащий полезные данные.

### События для топиков пользователя (канал user_<ID>)
```game_invitation``` - пришло приглашение на игру
```json
{
	"event_type": "game_invitation",
	"data": {
		"game_id": 432,
		"inviter": "username того, кто пригласил вас на игру",
		"invited_at": "время приглашения"
	}
}
```
### События для топика игры (канал game_<ID>)
```decline_game_invitation``` - от вашего приглашения отказались или истекло время ожидания соперника (1 минута)
```json
{
	"event_type": "decline_game_invitation"
}
```
```game_started``` - ваше приглашение приняли и игра началась.
```json
{
	"event_type": "game_started"
}
```
```move``` - новый ход в партии.
```json
{
	"event_type": "move",
	"data": {
		"user_id": 1,
		"x_coordinate": 0,
		"y_coordinate": 14
	}
}
```
```game_ended_with_winner``` - игра закончилась с победителем.
```json
{
	"event_type": "game_ended_with_winner",
	"data": {
		"winner_id": 1
	}
}
```
```game_ended_in_draw``` - игра закончилась без победителя (ничья).
```json
{
	"event_type": "game_ended_in_draw"
}
```
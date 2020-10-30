# Пользователи:

## Получить данные пользователя с idUser = {id} (только для авторизованных)
### GET /user/:id?

Если {:id} отсутствует (запрос на /user/) вернет авторизованного пользователя

Пример запроса: http://localhost:8000/user/1

Пример ответа:
|         key    | data            |
| -------------  | -------------   |
|         idUser |1                |
|       LastName |Klemeshov        |
|       FirstName|Dima             |
|           Email|dima-0510@mail.ru|
|RegistrationDate|2020-09-28T18:26:54.000Z|



## Создать пользователя
### POST /user/

В запросе необходимо указать: LastName, FirstName, Email, Password

При ошибки создания нового пользователя вернется объект вида:

|         key    | data            |
| -------------  | -------------   |
|       isCreated|false            |
|           error|(вызваная ошибка)|

Пример запроса: http://localhost:8000/user <br/>
Body:
|         key    | data            |
| -------------  | -------------   |
|        LastName|Иванов           |
|       FirstName|Иван             |
|           Email|Ivan@ivanov.com  |
|        Password|ivanov228        |

Пример ответа:

|         key    | data            |
| -------------  | -------------   |
|       isCreated|true             |

## Удалить пользователя с idUser = {id} (только для авторизованных)
### DELETE /user/:id?

Если {:id} отсутствует (запрос на /user/) удалит авторизованного пользователя

При ошибки удаления пользователя вернется объект вида:

|         key    | data            |
| -------------  | -------------   |
|       isDeleted|false            |
|           error|(вызваная ошибка)|

Пример запроса: http://localhost:8000/user/
Пример ответа:
|         key    | data            |
| -------------  | -------------   |
|       isDeleted|true             |

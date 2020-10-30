# Авторизация
## Авторизован ли?
### GET /auth/

Пример запроса: http://localhost:8000/auth/

Пример хорошего ответа:
|         key    | data            |
| -------------  | -------------   |
|          isAuth|true             |
|          idUser|2                |
|        LastName|Неумоина         |
|       FirstName|Лиза             |
|           Email|st823275@student.spbu.ru|
|RegistrationDate|2020-09-28T18:26:54.000Z|

Пример плохого ответа:
|         key    | data            |
| -------------  | -------------   |
|          isAuth|false            |

## Авторизация
### POST /auth/
Необходимо передать 3 поля: Email, Password, rememberMe

Пример запроса: http://localhost:8000/auth/
BODY:
|         key    | data            |
| -------------  | -------------   |
|           Email|dima-0510@mail.ru|
|        Password|Lama1200         |
|      rememberMe|true             |

Пример хорошего ответа:
|         key    | data            |
| -------------  | -------------   |
|          isAuth|true             |
|          idUser|9                |
|        LastName|Клемешов         |
|       FirstName|Дмитрий          |
|           Email|dima-0510@mail.ru|
|RegistrationDate|2020-09-28T18:26:54.000Z|

Пример плохого ответа:
|         key    | data            |
| -------------  | -------------   |
|          isAuth|false            |
|           error|(ошибка)         |

## Выход
### DELETE /auth/

Пример запроса: http://localhost:8000/auth/

Пример ответа:
|         key    | data            |
| -------------  | -------------   |
|          isAuth|false            |
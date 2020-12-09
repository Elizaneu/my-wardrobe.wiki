# Коллаж:

## Получить коллажи авторизированного пользователя
### GET /collage/:category?

Если :category указана фильтрация будет происходить по ней, иначе по style, season, dresscode

#### URI параметры:

limit - количество вещей надо прислать(default = 10)<br>
offset - количество вещей которое надо пропустить(default = 0)<br>
style - стиль вещей которые надо прислать(default = "")<br>
season- сезон вещей которые надо прислать(default = "")<br>
dresscode- дресс код вещей которые надо прислать(default = "")<br>

sort - Параметр по которому надо отсортировать вещи(в обратном порядке)<br> 
sort = ""||Likes||Style||Dresscode||Season||CreationDate  (default = "")<br>

Пример запроса: http://localhost:8000/collage/?limit=2&offset=0&season=Лето

Пример ответа:
|         key    | data            |
| -------------  | -------------   |
|           count|4                |
|            rows|[...]            |

**Где rows - это массив из двух объектов(limit = 2) вида**
|         key    | data            |
| -------------  | -------------   |
|       idCollage|12               |
|           Style|bla              |
|       Dresscode|bla              |
|          Season|bla              |
|           Photo|....             |
|    CreationDate|2020-11-15T17:24:22.000Z|
|           Likes|0                |
|          isLike|true             |
|          Things|[34, 35, 37]     |
|          UserID|25               |


## Создать вещь авторизированного пользователя
### POST /collage/

Пример запроса: http://localhost:8000/collage/

Body:

|         key    | data            |  info        |
| -------------  | -------------   |--------------|
|           Photo|....             | |
|           Style|bla              | |
|       Dresscode|bla              | |
|          Season|bla              | |
|          Things|[34, 37]         | Массив id одежд которые входят в коллаж (Строка вида JSON.array)|

Пример ответа:

|         key    | data            |
| -------------  | -------------   |
|       isCreated|true             |


## Удалить коллаж авторизированного пользователя
### DELETE /collage/:id

где :id - это id коллажа

Пример запроса: http://localhost:8000/collage/27

Пример ответа:

|         key    | data            |
| -------------  | -------------   |
|       isDeleted|true             |

## Получить коллажи
### GET /collage/all/:category

Если :category указана фильтрация будет происходить по ней, иначе по style, season, dresscode

#### URI параметры:

limit - количество вещей надо прислать(default = 10)<br>
offset - количество вещей которое надо пропустить(default = 0)<br>
style - стиль вещей которые надо прислать(default = "")<br>
season - сезон вещей которые надо прислать(default = "")<br>
dresscode - дресс код вещей которые надо прислать(default = "")<br>

sort - Параметр по которому надо отсортировать вещи(в обратном порядке)<br> 
sort = ""||Likes||Style||Dresscode||Season||CreationDate  (default = "")<br>

Пример запроса: http://localhost:8000/collage/all/?limit=2&offset=0&sort=Likes

Пример ответа:
|         key    | data            |
| -------------  | -------------   |
|           count|4                |
|            rows|[...]            |

**Где rows - это массив из двух объектов(limit = 2) отсортированных по лайкам вида**
|         key    | data            |
| -------------  | -------------   |
|       idCollage|12               |
|           Style|bla              |
|       Dresscode|bla              |
|          Season|bla              |
|           Photo|....             |
|    CreationDate|2020-11-15T17:24:22.000Z|
|           Likes|24               |
|          isLike|true             |
|          Things|[34, 35, 37]     |
|          UserID|25               |

## Получить лайкнутые коллажи
### GET /like/collage

#### URI параметры:

limit - количество вещей надо прислать(default = 10)<br>
offset - количество вещей которое надо пропустить(default = 0)<br>
style - стиль вещей которые надо прислать(default = "")<br>
season - сезон вещей которые надо прислать(default = "")<br>
dresscode - дресс код вещей которые надо прислать(default = "")<br>

sort - Параметр по которому надо отсортировать вещи(в обратном порядке)<br> 
sort = ""||Likes||Style||Dresscode||Season||CreationDate  (default = "")<br>

Пример запроса: http://localhost:8000/like/collage/?limit=2&offset=0&sort=Likes

Пример ответа:
|         key    | data            |
| -------------  | -------------   |
|           count|4                |
|            rows|[...]            |

**Где rows - это массив из двух объектов(limit = 2) отсортированных по лайкам вида**
|         key    | data            |
| -------------  | -------------   |
|       idCollage|12               |
|           Style|bla              |
|       Dresscode|bla              |
|          Season|bla              |
|           Photo|....             |
|    CreationDate|2020-11-15T17:24:22.000Z|
|           Likes|24               |
|          isLike|true             |
|          Things|[34, 35, 37]     |
|          UserID|25               |


## Лайкнуть коллаж
### POST /like/collage/:id

Где :id - id коллажа который надо лайкнуть

Пример запроса: http://localhost:8000/like/collage/12

Пример хорошего ответа:

|         key    | data            |
| -------------  | -------------   |
|          isLike|true             |

Пример плохого ответа:

|         key    | data            |
| -------------  | -------------   |
|           error|already liked    |

## Удалить лайк с коллажа
### DELETE /like/collage/:id

Где :id - id коллажа с которого надо удалить лайк

Пример запроса: http://localhost:8000/like/collage/12

Пример хорошего ответа:

|         key    | data            |
| -------------  | -------------   |
|    isDeleteLike|true             |

Пример плохого ответа:

|         key    | data            |
| -------------  | -------------   |
|           error|already dont like|


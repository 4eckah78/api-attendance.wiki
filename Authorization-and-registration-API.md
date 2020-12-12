## URI сервера - https://attendance-control-backend.herokuapp.com/

------------------------------

## Запросы

------------------------------


### Вход - /token/login/

method: ```POST```

body: 

| key      | type     |
|----------|----------|
| email | *string* |
| password | *string* |

Возращаемые данные:

| key   | value            |
|-------|------------------|
| user    | {"id": ```int```, "is_superuser":```bool```}          |
| key | *string*         |

---------------------------------

### Регистрация - /registration/

method: ```POST```

body:

| key      | type     |
|----------|----------|
| email | *string* |
| password | *string* |
| first_name | *string* |
| last_name | *string* |
| table_name | *string* |

Возвращаемые данные:

| key   | value            |
|-------|------------------|
| id    | *int*            |
| is_superuser    | *bool*            |
| token | *string*         |

-------------------------------------

### Выход - /token/logout/

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возращаемых данных нет (статус 204 No Content)

---------------------------------
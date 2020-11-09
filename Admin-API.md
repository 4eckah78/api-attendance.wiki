## URI сервера - https://attendance-control-backend.herokuapp.com/

------------------------------

## Запросы

------------------------------

### Получение всех пользователей: /users/all

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемые данные:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| email       | *string*    |
| first_name  | *string*    |
| last_name   | *string*    |
| is_superuser| *bool*      |
| table_name  | *string*    |

----------------------------------------------------------

### PUT GET DELETE одного пользователя: /users/{id}

method: ```GET```, ```PUT```, ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемые данные:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| email       | *string*    |
| first_name  | *string*    |
| last_name   | *string*    |
| is_superuser| *bool*      |
| table_name  | *string*    |

При удалении - статус 204 No Content

----------------------------------------------------------

### Получение всех таблиц: /tables

method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемые данные: [```table_name_1```, ```table_name_2```, ...]

----------------------------------------------------------
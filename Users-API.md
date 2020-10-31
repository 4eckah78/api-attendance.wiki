# URI сервера - https://attendance-control-backend.herokuapp.com/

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

| key         | value                                                     |
|-------------|-----------------------------------------------------------|
| id          | *string*                                                  |
| email        | *string*                                                  |
| first_name| *string*                                                  |
| last_name| *string*                          |
| is_superuser| bool                                                |
| table_name| *string*  |

----------------------------------------------------------

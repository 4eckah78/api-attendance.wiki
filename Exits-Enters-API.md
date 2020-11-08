## URI сервера - https://attendance-control-backend.herokuapp.com/

------------------------------

## Запросы

------------------------------

### Создание входа/выхода: 

/enter

/exit

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| is_gap | *bool*  |
| lateness | *int* |
| gap   | *int*    |
| user | *int*    |

----------------------------------------------------------

### Получение всех уведомлений/уведомления отпуска:

/notification

/notification/{id}


method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемые данные:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| is_gap | *bool*  |
| lateness | *int* |
| gap   | *int*    |
| user | *int*    |


----------------------------------------------------------


### Удаление одного уведомления: /notification

method: ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемых данных нет (статус 204 No content)
----------------------------------------------------------


### Изменение одного уведомления: /notification/{id}

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| is_gap | *bool*  |
| lateness | *int* |
| gap   | *int*    |
| user | *int*    |

----------------------------------------------------------
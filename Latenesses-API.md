## URI сервера - https://attendance-control-backend.herokuapp.com/

------------------------------

## Запросы

------------------------------

### Создание опоздания: /lateness

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body:

| key         | value       |
|-------------|-------------|
| worker | *int*    |

----------------------------------------------------------

### Получение всех опозданий/одного опоздания:

/lateness

/lateness/{id}


method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемые данные:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| time_of_lateness | ```YYYY```-```MM```-```DD```T```HH```:```MM```:```SS```Z   |
| worker | *int*    |


----------------------------------------------------------


### Удаление одного опоздания: /lateness/{id}

method: ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемых данных нет (статус 204 No content)
----------------------------------------------------------


### Изменение одного опоздания: /lateness/{id}

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body:

| key         | value       |
|-------------|-------------|
| worker | *int*    |


----------------------------------------------------------
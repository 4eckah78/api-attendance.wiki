## URI сервера - https://attendance-control-backend.herokuapp.com/

------------------------------

## Запросы

------------------------------

### Создание отпуска: /vacation/

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body:

| key         | value       |
|-------------|-------------|
| start_date  | ```YYYY```-```MM```-```DD```  |
| end_date  | ```YYYY```-```MM```-```DD```     |
| worker   | *int*    |

----------------------------------------------------------

### Получение всех отпусков/одного отпуска:

/worker/{worker_id}/vacations/

/vacation/{id}/


method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемые данные:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| start_date  | ```YYYY```-```MM```-```DD```  |
| end_date  | ```YYYY```-```MM```-```DD```     |
| worker   | *int*    |


----------------------------------------------------------


### Удаление одного отпуска: /vacation/{id}/

method: ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемых данных нет (статус 204 No content)
----------------------------------------------------------


### Изменение одного отпуска: /vacation/{id}/

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body:

| key         | value       |
|-------------|-------------|
| start_date  | ```YYYY```-```MM```-```DD```  |
| end_date  | ```YYYY```-```MM```-```DD```     |
| worker   | *int*    |


----------------------------------------------------------
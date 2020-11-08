## URI сервера - https://attendance-control-backend.herokuapp.com/

------------------------------

## Запросы

------------------------------

### Создание пропуска: /gap

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| date | ```YYYY```-```MM```-```DD```  |
| reason | *int* (```1``` -Выходной, ```2``` - "Больничный, ```3``` - Отпуск, ```4``` - Командировка)|
| document   | *string*    |
| worker | *int*    |

----------------------------------------------------------

### Получение всех отпусков/одного отпуска:

/vacation

/vacation/{id}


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


### Удаление одного отпуска: /vacation

method: ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемых данных нет (статус 204 No content)
----------------------------------------------------------


### Изменение одного отпуска: /vacation/{id}

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| start_date  | ```YYYY```-```MM```-```DD```  |
| end_date  | ```YYYY```-```MM```-```DD```     |
| worker   | *int*    |


----------------------------------------------------------
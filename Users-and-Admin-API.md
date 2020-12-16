## URI сервера - https://attendance-control-backend.herokuapp.com/

------------------------------

## Запросы

------------------------------

### Получение всех пользователей: /users/all/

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
| table_name  | *string*    |

----------------------------------------------------------

### PUT GET DELETE одного пользователя: /users/{id}/?year={year}&month={month}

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
| notifications | [notification1, notification2, ...]    |
| workers | [worker1, worker2, ...]    |


notifcation:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| is_gap | *bool*  |
| lateness | *int* |
| gap   | *int*    |
| user | *int*    |
| worker   | *int*    |
| date | если is_gap=true то *yyyy-mm-dd*, иначе  *yyy-mm-ddThh:mm:ss*|

worker:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| first_name  | *string*    |
| second_name  | *string*    |
| patronymic   | *string*    |
| avatar | *string*      |
| hour_norm  | *int* (```1``` - 36, ```2``` - 40 часов)   |
| vacation_days  | *int*    |
| start_day | *hh:mm* |
| end_day | *hh:mm* |
| vacations | [vacation1, vacation2, ...]    |
| gaps | [gap1, gap2, ...]    |
| latenesses | [lateness1, lateness2, ...]    |
| exits | [exit1, exit2, ...]    |
| enters | [enter1, enter2, ...]    |

vacation:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| start_date  | ```YYYY```-```MM```-```DD```  |
| end_date  | ```YYYY```-```MM```-```DD```     |
| worker   | *int*    |

lateness:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| time_of_lateness | ```YYYY```-```MM```-```DD```T```HH```:```MM```:```SS```Z (например "2020-11-08T23:06:46.920042+03:00")  |
| worker | *int*    |

gap:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| date | ```YYYY```-```MM```-```DD```  |
| reason | *int* (```1``` -Выходной, ```2``` - "Больничный, ```3``` - Отпуск, ```4``` - Командировка)|
| document   | *string*    |
| worker | *int*    |

enter/exit:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| time |  ```YYYY```-```MM```-```DD```T```HH```:```MM```:```SS```Z  |
| worker | *int*   |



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
## URI сервера - https://attendance-control-backend.herokuapp.com/

------------------------------

## Запросы

------------------------------

### Создание работника: /worker

method: ```POST```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body: (аватар и всё что после vacation_days - необязательно вроде)

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| first_name  | *string*    |
| second_name  | *string*    |
| patronymic   | *string*    |
| avatar | *string*      |
| hour_norm  | *int* (```1``` - 36, ```2``` - 40 часов)   |
| vacation_days  | *int*    |
| vacations  | список ```id``` отпусков работника   |
| gaps  | список ```id``` пропусков работника    |
| latenesses |  список ```id``` опозданий работника    |
| exits  |  список ```id``` выходов работника    |
| enters  |  список ```id``` входов работника    |

----------------------------------------------------------

### Получение всех работников/одного работника:

/worker

/worker/{id}


method: ```GET```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемые данные:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| first_name  | *string*    |
| second_name  | *string*    |
| patronymic   | *string*    |
| avatar | *string*      |
| hour_norm  | *int* (```1``` - 36, ```2``` - 40 часов)   |
| vacation_days  | *int*    |
| vacations  | список ```id``` отпусков работника   |
| gaps  | список ```id``` пропусков работника    |
| latenesses |  список ```id``` опозданий работника    |
| exits  |  список ```id``` выходов работника    |
| enters  |  список ```id``` входов работника    |
----------------------------------------------------------


### Удаление одного работника: /worker

method: ```DELETE```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

Возвращаемых данных нет (статус 204 No content)
----------------------------------------------------------


### Изменение одного работника: /worker/{id}

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body:

| key         | value       |
|-------------|-------------|
| id          | *int*       |
| first_name  | *string*    |
| second_name  | *string*    |
| patronymic   | *string*    |
| avatar | *string*      |
| hour_norm  | *int* (```1``` - 36, ```2``` - 40 часов)   |
| vacation_days  | *int*    |
| vacations  | список ```id``` отпусков работника   |
| gaps  | список ```id``` пропусков работника    |
| latenesses |  список ```id``` опозданий работника    |
| exits  |  список ```id``` выходов работника    |
| enters  |  список ```id``` входов работника    |

----------------------------------------------------------
## URI сервера - https://attendance-control-backend.herokuapp.com/

------------------------------

## Запросы

------------------------------

### Послать код на email: send_code/

method: ```POST```

body:

| key         | value       |
|-------------|-------------|
| email | *string*   |

Возвращаемые данные:

{"message" : "email is successfully sent"}, status = 200

----------------------------------------------------------

### Проверить код из email: check_code

method: ```POST```

body:

| key         | value       |
|-------------|-------------|
| code | *string*   |

Возвращаемые данные:

| key         | value       |
|-------------|-------------|
| token | *string*  |
| id | *int*  |

status = 200

----------------------------------------------------------


### Установить новый пароль: reset_password/

method: ```PUT```

headers:

| key           | value              |
|---------------|--------------------|
| Authorization | Token ```token``` |

body:

| key         | value       |
|-------------|-------------|
| password | *string*   |

Возвращаемые данные:

{"message":"password is successfully changed"}, status = 200

----------------------------------------------------------
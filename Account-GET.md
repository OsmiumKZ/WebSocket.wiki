# GET

| Название  | Код |
|---------|-------------|
| [Авторизовать приложение]() | 200 |
| [Получить информацию аккаунта]() | 200 |
| [Получить список преподавателей]() | 200 |

## Авторизовать приложение
### URL
```URL
http://account.osmium.kz/api/auth ?
& login = <String>
& pass = <String>
```

| Аргумент  | Тип | Приоретет | Описание |
|---|---|---|---|
| `login` | String | 1 | null |
| `pass` | String | 1 | null |

### JSON [200]
```JSON
{
  "id":1,
  "name_f":"Иван",
  "name_l":"Иванов",
  "patronymic":"Иванович",
  "phone":"+7052214545",
  "email":"content",
  "room_id":1,
  "group_id":1,
  "type":1,
  "token":"qwertyuioplkjhgfdsazxcvbnmgfdrdsacf"
}
```
| Аргумент  | Тип | Описание |
|---|---|---|
| `id` | Integer | null |
| `name_f` | String | null |
| `name_l` | String | null |
| `patronymic` | String | null |
| `phone` | String | null |
| `email` | String | null |
| `room_id` | Integer | null |
| `group_id` | Integer | null |
| `type` | Integer | null |
| `token` | String | null |

## Получить информацию аккаунта
### URL
```URL
http://account.osmium.kz/api/account/id ?
& id = <Integer>
```

| Аргумент  | Тип | Приоретет | Описание |
|---|---|---|---|
| `id` | Integer | 1 | null |

### JSON [200]
```JSON
[
  {
   "id":1,
   "name_f":"Иван",
   "name_l":"Иванов",
   "patronymic":"Иванович",
   "phone":"+7052214545",
   "email":"content",
   "room_id":1,
   "group_id":1,
   "type":1
  }
]
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `id` | Integer | null |
| `name_f` | String | null |
| `name_l` | String | null |
| `patronymic` | String | null |
| `phone` | String | null |
| `email` | String | null |
| `room_id` | Integer | null |
| `group_id` | Integer | null |
| `type` | Integer | null |

## Получить список преподавателей
### URL
```URL
http://account.osmium.kz/api/teacher/all
```

### JSON [200]
```JSON
[
  {
   "id":1,
   "name_f":"Иван",
   "name_l":"Иванов",
   "patronymic":"Иванович",
   "phone":"+7052214545",
   "email":"content",
   "room_id":1,
   "group_id":1,
   "type":1
  }
]
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `id` | Integer | null |
| `name_f` | String | null |
| `name_l` | String | null |
| `patronymic` | String | null |
| `phone` | String | null |
| `email` | String | null |
| `room_id` | Integer | null |
| `group_id` | Integer | null |
| `type` | Integer | null |
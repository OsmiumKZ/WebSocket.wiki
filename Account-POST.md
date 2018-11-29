# POST

| Название  | Код |
|---------|-------------|
| [Создает аккаунт]() | 201 |

## Создает аккаунт
### URL
```URL
http://account.osmium.kz/api/account ?
& token = <String>
& name_f = <String>
& type = <Integer>
& login = <String>
& pass = <String>
& name_l = <String>
& patronymic = <String>
- & phone = <String>
- & email = <String>
- & group_id = <Integer>
- & room_id = <Integer>
```

| Аргумент  | Тип | Приоретет | Описание |
|---|---|---|---|
| `token` | String | 1 | null |
| `name_f` | String | 1 | null |
| `type` | Integer | 1 | null |
| `login` | String | 1 | null |
| `pass` | String | 1 | null |
| `name_l` | String | 1 | null |
| `patronymic` | String | 1 | null |
| `phone` | String | 3 | null |
| `email` | String | 3 | null |
| `group_id` | Integer | 3 | null |
| `room_id` | Integer | 3 | null |

### JSON [201]
```JSON
{
  "status":"SUCCESS"
}
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `status` | String | null |
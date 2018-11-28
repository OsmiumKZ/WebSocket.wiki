# DELETE

| Название  | Код |
|---------|-------------|
| [Удаление исключающего слова]() | 200 |
| [Удаление символа на латинице]() | 200 |

## Удаление исключающего слова
### URL
```URL
https://translit.osmium.kz/api/word ?
& token <String>
& id    <Integer>
```

| Аргумент  | Тип | Приоретет | Описание |
|---|---|---|---|
| `token` | String | 1 | null |
| `id` | Integer | 1 | null |

### JSON [200]
```JSON
{
  "status":"SUCCESS"
}
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `status` | String | null |

## Удаление символа на латинице
### URL
```URL
https://translit.osmium.kz/api/symbol ?
& token <String>
& id    <Integer>
```

| Аргумент  | Тип | Приоретет | Описание |
|---|---|---|---|
| `token` | String | 1 | null |
| `id` | Integer | 1 | null |

### JSON [200]
```JSON
{
  "status":"SUCCESS"
}
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `status` | String | null |
# PUT

| Название  | Код |
|---------|-------------|
| [Изменение исключающего слова]() | 200 |
| [Изменение символа на латинице]() | 200 |

## Изменение исключающего слова
### URL
```URL
https://translit.osmium.kz/api/word ?
    & token <String>
    & id    <Integer>
[-] & cyrl  <String>
[-] & latn  <String>
```

| Аргумент  | Тип | Приоретет | Описание |
|---|---|---|---|
| `token` | String | 1 | null |
| `id` | Integer | 1 | null |
| `cyrl` | String | 2 | null |
| `latn` | String | 2 | null |

### JSON [200]
```JSON
{
  "status":"SUCCESS"
}
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `status` | String | null |

## Изменение символа на латинице
### URL
```URL
https://translit.osmium.kz/api/symbol ?
    & token <String>
    & id    <Integer>
[-] & cyrl  <String>
[-] & latn  <String>
```

| Аргумент  | Тип | Приоретет | Описание |
|---|---|---|---|
| `token` | String | 1 | null |
| `id` | Integer | 1 | null |
| `cyrl` | String | 2 | null |
| `latn` | String | 2 | null |

### JSON [200]
```JSON
{
  "status":"SUCCESS"
}
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `status` | String | null |
# POST

| Название  | Код |
|---------|-------------|
| [Создание исключающего слова]() | 201 |
| [Создание символа на латинице]() | 201 |

## Создание исключающего слова
### URL
```URL
https://translit.osmium.kz/api/word
& token <String>
& cyrl  <String>
& latn  <String>
```

| Аргумент  | Тип | Приоретет | Описание |
|---|---|---|---|
| `token` | String | 1 | null |
| `cyrl` | String | 1 | null |
| `latn` | String | 1 | null |

### JSON [201]
```JSON
{
  "id":1,
  "cyrl":"содержимое",
  "latn":"content"
}
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `id` | Integer | null |
| `cyrl` | String | null |
| `latn` | String | null |

## Создание символа на латинице
### URL
```URL
https://translit.osmium.kz/api/symbol
& token <String>
& cyrl  <String>
& latn  <String>
```

| Аргумент  | Тип | Приоретет | Описание |
|---|---|---|---|
| `token` | String | 1 | null |
| `cyrl` | String | 1 | null |
| `latn` | String | 1 | null |

### JSON [201]
```JSON
{
  "id":1,
  "cyrl":"қ",
  "latn":"Q"
}
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `id` | Integer | null |
| `cyrl` | String | null |
| `latn` | String | null |
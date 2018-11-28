# GET

| Название  | Код |
|---------|-------------|
| [Транслитерировать казахский текст]() | 200 |
| [Получить слова исключения]() | 200 |
| [Получить символы казахской латиницы]() | 200 |

## Транслитерация казахского текста
### URL
```URL
http://translit.osmium.kz/api/text ?
& text <String>
```

| Аргумент  | Тип | Приоретет | Описание |
|---|---|---|---|
| `text` | String | 1 | null |

### JSON [200]
```JSON
{
  "text":"content"
}
```
| Аргумент  | Тип | Описание |
|---|---|---|
| `text` | String | null |

## Получить слова исключения
### URL
```URL
https://translit.osmium.kz/api/word
```

### JSON [200]
```JSON
[
  {
   "id":1,
   "cyrl":"содержимое",
   "latn":"content"
  }
]
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `id` | Integer | null |
| `cyrl` | String | null |
| `latn` | String | null |

## Получить символы казахской латиницы
### URL
```URL
https://translit.osmium.kz/api/symbol
```

### JSON [200]
```JSON
[
  {
   "id":1,
   "cyrl":"қ",
   "latn":"Q"
  }
]
```

| Аргумент  | Тип | Описание |
|---|---|---|
| `id` | Integer | null |
| `cyrl` | String | null |
| `latn` | String | null |
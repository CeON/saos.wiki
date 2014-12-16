API umożliwia przeglądanie zasobów przechowywanych w systemie saos. Poniżej znajduje się lista dostępnych operacji.

## Punkt wejścia API

 HTTP request	| Opis 
--- | ---
 GET api/	| Wypisuje linki do *serwisu wyszukiwań* oraz *serwisu pobierania danych*

#### Parametry
brak

#### Przykład

##### Zapytanie
`GET http://localhost/api`
##### Odpowiedź
```
{
    "links": [
        {
            "rel": "dump",
            "href": "http://localhost/api/dump",
            "description": "Dump entry point"
        },
        {
            "rel": "search",
            "href": "http://localhost/api/search",
            "description": "Search entry point"
        }
    ]
}
```
 

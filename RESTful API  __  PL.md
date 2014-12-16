API umożliwia przeglądanie zasobów przechowywanych w systemie saos. Poniżej znajduje się lista dostępnych operacji.

------------
## Punkt wejścia API

 HTTP request	| Opis 
--- | ---
 GET api/	| Wypisuje linki do *serwisu wyszukiwań* oraz *serwisu pobierania danych*

### Parametry
brak

### Przykład

#### Zapytanie
`GET http://localhost/api`
#### Odpowiedź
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
 --------------
## Punkt wejścia *serwisu wyszukiwań*

 HTTP request	| Opis 
--- | ---
 GET api/search	| Wypisuje linki do *serwisu wyszukiwań orzeczeń*

### Parametry
brak

### Przykład

#### Zapytanie
`GET http://localhost/api/search`
#### Odpowiedź
```
{
    "links": [
        {
            "rel": "judgments",
            "href": "http://localhost/api/search/judgments",
            "description": "Allows search judgments"
        }
    ]
}
```
------------
## Punkt wejścia *serwisu pobierania danych*


 HTTP request	| Opis 
--- | ---
 GET api/dump	| Wypisuje linki do *serwisu pobierania danych o sądach powszechnych, izbach sądu najwyższego, orzeczeniach*

### Parametry
brak

### Przykład

#### Zapytanie
`GET http://localhost/api/dump`
#### Odpowiedź
```
{
    "links": [
        {
            "rel": "courts",
            "href": "http://localhost/api/dump/courts",
            "description": "Allows dump courts"
        },
        {
            "rel": "judgments",
            "href": "http://localhost/api/dump/judgments",
            "description": "Allows dump judgments"
        },
        {
            "rel": "scChambers",
            "href": "http://localhost/api/dump/scChambers",
            "description": "Allows dump supreme court chambers"
        }
    ]
}
```
------------------------
## Serwis wyszukiwań orzeczeń

 HTTP request	| Opis 
--- | ---
 GET api/search/judgments| Umożliwia wyszukiwanie orzeczeń zgodnie z zadanymi kryteriami

### Parametry
brak

### Przykład

#### Zapytanie
`GET http://localhost/api/search/judgments`
#### Odpowiedź
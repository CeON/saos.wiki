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
Nazwa parametru	| Typ wartości	| Opis
--------------- |--------------- | ------
pageNumber | Nieujemna liczba całkowita | Określa number strony
pageSize | Dodatnia liczba całkowita | Określa ilość elementów na stronie
sortingField | String | Nazwa pola względem którego należy posortować wyniki; dozwolone wartości: "DATABASE_ID", "JUDGMENT_DATE", "CASE_NUMBER", "CC_COURT_TYPE", "CC_COURT_ID", "CC_COURT_CODE", "CC_COURT_NAME", "CC_COURT_DIVISION_ID", "CC_COURT_DIVISION_CODE", "CC_COURT_DIVISION_NAME", "SC_JUDGMENT_FORM", "SC_PERSONNEL_TYPE", "SC_COURT_DIVISION_ID", "SC_COURT_DIVISION_NAME", "SC_COURT_DIVISIONS_CHAMBER_ID", "SC_COURT_DIVISIONS_CHAMBER_NAME"   
sortingDirection | String | Określa kierunek sortowania; dozwolone wartości: "ASC", "DESC"
all | String | Umożliwia wyszukiwania orzeczeń zawierających zadaną frazę
legalBase | String | 
referencedRegulation | String | 
judgeName | String | 
caseNumber | String |
courtType | String | Określa typ orzeczenia; dozwolone wartości: "COMMON", "SUPREME", "ADMINISTRATIVE"
ccCourtType | String | Określa typ sądu powszechnego; dozwolone wartości: "APPEAL", "REGIONAL","DISTRICT"
ccCourtId | Integer |
ccCourtCode | String |
ccCourtName | String |
ccDivisionId | Integer |
ccDivisionCode | String |
ccDivisionName | String |
scPersonnelType | String | Dozwolone wartości: "ONE_PERSON", "THREE_PERSON", "FIVE_PERSON", "SEVEN_PERSON", "ALL_COURT", "ALL_CHAMBER", "JOINED_CHAMBERS"
scChamberId | Integer |
scChamberName | String |
scDivisionId | Integer |
scDivisionName | String |
judgmentTypes | String | Dozwolone wartości: "DECISION", "RESOLUTION", "SENTENCE", "REGULATION","REASONS"
keywords | Array[String] | Lista słów kluczowych
judgmentDateFrom | Data postaci 'yyyy-MM-dd' | Określa datę orzeczenia od której wyświetlać dane 
judgmentDateTo | Data postaci 'yyyy-MM-dd' | Określa datę orzeczenia do której wyświetlać dane


### Przykład

#### Zapytanie
`GET http://localhost/api/search/judgments?pageSize=2&pageNumber=1&sortingField=DATABASE_ID&sortingDirection=ASC`
#### Odpowiedź
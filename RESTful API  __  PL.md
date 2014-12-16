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
pageNumber | Nieujemna liczba całkowita | Określa numer strony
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
```
{
    "links": [
        {
            "rel": "self",
            "href": "http://localhost/api/search/judgments?pageSize=2&pageNumber=1&sortingField=DATABASE_ID&sortingDirection=ASC"
        },
        {
            "rel": "prev",
            "href": "http://localhost/api/search/judgments?pageSize=2&pageNumber=0&sortingField=DATABASE_ID&sortingDirection=ASC"
        },
        {
            "rel": "next",
            "href": "http://localhost/api/search/judgments?pageSize=2&pageNumber=2&sortingField=DATABASE_ID&sortingDirection=ASC"
        }
    ],
    "items": [
        {
            "href": "http://localhost/api/judgments/1",
            "courtCases": [
                {
                    "caseNumber": "00112233"
                }
            ],
            "judgmentType": "SENTENCE",
            "judges": [
                {
                    "name": "Ewa Sniegocka",
                    "function": null,
                    "specialRoles": [
                        "PRESIDING_JUDGE"
                    ]
                },
                {
                    "name": "Irena Piotrowska",
                    "function": null,
                    "specialRoles": []
                },
                {
                    "name": "Ewa Zalewska",
                    "function": null,
                    "specialRoles": []
                }
            ],
            "textContent": "CC some text content",
            "keywords": [
                "konsument",
                "klauzule niedozwolone"
            ],
            "division": {
                "href": "http://localhost/api/divisions/11",
                "id": 1,
                "name": "I Wydzial Cywilny",
                "code": "0000503",
                "court": {
                    "href": "http://localhost/api/courts/1",
                    "id": 1,
                    "code": "15500000",
                    "name": "Sad Rejonowy we Wroclawiu"
                }
            },
            "judgmentDate": "2011-12-14"
        },
        {
            "href": "http://localhost/api/judgments/21",
            "courtCases": [
                {
                    "caseNumber": "00223344"
                }
            ],
            "judgmentType": "REASONS",
            "judges": [
                {
                    "name": "Katarzyna Zima",
                    "function": null,
                    "specialRoles": [
                        "PRESIDING_JUDGE"
                    ]
                },
                {
                    "name": "Urszula Zawadzka",
                    "function": null,
                    "specialRoles": [
                        "REASONS_FOR_JUDGMENT_AUTHOR"
                    ]
                }
            ],
            "textContent": "SC some text content",
            "keywords": [],
            "personnelType": "FIVE_PERSON",
            "division": {
                "href": "http://localhost/api/scDivisions/1",
                "id": 1,
                "name": "Wydzial karny I",
                "chambers": [
                    {
                        "href": "http://localhost/api/scChambers/1",
                        "id": 1,
                        "name": "Izba Cywilna"
                    }
                ]
            },
            "judgmentDate": "2012-11-11"
        }
    ],
    "queryTemplate": {
        "pageNumber": {
            "value": 1,
            "description": "Represents current page number",
            "allowedValues": "Not negative integer"
        },
        "pageSize": {
            "value": 2,
            "description": "Represents maximum number of items on the page",
            "allowedValues": "Any positive integer"
        },
        "sortingField": {
            "value": "DATABASE_ID",
            "description": "Represents the field by which you want to sort a list of items",
            "allowedValues": [
                "DATABASE_ID",
                "JUDGMENT_DATE",
                "CASE_NUMBER",
                "CC_COURT_TYPE",
                "CC_COURT_ID",
                "CC_COURT_CODE",
                "CC_COURT_NAME",
                "CC_COURT_DIVISION_ID",
                "CC_COURT_DIVISION_CODE",
                "CC_COURT_DIVISION_NAME",
                "SC_JUDGMENT_FORM",
                "SC_PERSONNEL_TYPE",
                "SC_COURT_DIVISION_ID",
                "SC_COURT_DIVISION_NAME",
                "SC_COURT_DIVISIONS_CHAMBER_ID",
                "SC_COURT_DIVISIONS_CHAMBER_NAME"
            ]
        },
        "sortingDirection": {
            "value": "ASC",
            "description": "Represents the direction in which to sort a list of items",
            "allowedValues": [
                "ASC",
                "DESC"
            ]
        },
        "all": null,
        "legalBase": null,
        "referencedRegulation": null,
        "judgeName": null,
        "caseNumber": null,
        "courtType": {
            "value": null,
            "description": "Represents judgment's court type",
            "allowedValues": [
                "COMMON",
                "SUPREME",
                "ADMINISTRATIVE"
            ]
        },
        "ccCourtType": {
            "value": null,
            "description": "Represents common court type",
            "allowedValues": [
                "APPEAL",
                "REGIONAL",
                "DISTRICT"
            ]
        },
        "ccCourtId": null,
        "ccCourtCode": null,
        "ccCourtName": null,
        "ccDivisionId": null,
        "ccDivisionCode": null,
        "ccDivisionName": null,
        "scPersonnelType": {
            "value": null,
            "description": "Represents supreme court judgment's personnel type",
            "allowedValues": [
                "ONE_PERSON",
                "THREE_PERSON",
                "FIVE_PERSON",
                "SEVEN_PERSON",
                "ALL_COURT",
                "ALL_CHAMBER",
                "JOINED_CHAMBERS"
            ]
        },
        "scChamberId": null,
        "scChamberName": null,
        "scDivisionId": null,
        "scDivisionName": null,
        "judgmentTypes": {
            "value": [],
            "description": "Represents list of judgments types",
            "allowedValues": [
                "DECISION",
                "RESOLUTION",
                "SENTENCE",
                "REGULATION",
                "REASONS"
            ]
        },
        "keywords": [],
        "judgmentDateFrom": {
            "value": "",
            "description": "Represents the earliest allowed judgment's date on the list of items",
            "allowedValues": "Date in format : 'yyyy-MM-dd'"
        },
        "judgmentDateTo": {
            "value": "",
            "description": "Represents the latest of allowed judgment's date on the list of items",
            "allowedValues": "Date in format : 'yyyy-MM-dd'"
        }
    },
    "info": {
        "totalResults": 234
    }
}
```
-------------------
## Serwis pobierania danych o sądach powszechnych
 HTTP request	| Opis 
--- | ---
 GET api/dump/courts| Umożliwia pobieranie danych o sądach powszechnych

### Parametry
Nazwa parametru	| Typ wartości	| Opis
--------------- |--------------- | ------
pageNumber | Nieujemna liczba całkowita | Określa numer strony
pageSize | Dodatnia liczba całkowita | Określa ilość elementów na stronie

### Przykład

#### Zapytanie
`GET http://localhost/api/dump/courts`
#### Odpowiedź
```
{
    "links": [
        {
            "rel": "self",
            "href": "http://localhost/api/dump/courts?pageSize=20&pageNumber=0"
        },
        {
            "rel": "next",
            "href": "http://localhost/api/dump/courts?pageSize=20&pageNumber=1"
        }
    ],
    "items": [
        {
            "id": 1,
            "name": "Sad Rejonowy we Wroclawiu",
            "type": "REGIONAL",
            "code": "15500000",
            "parentCourt": {
                "id": 2
            },
            "divisions": [
                {
                    "id": 1,
                    "name": "I Wydzial Cywilny",
                    "code": "0000503",
                    "type": "Cywilny"
                },
                {
                    "id": 2,
                    "name": "II Wydzial Karny",
                    "code": "0000604",
                    "type": "Karny"
                }
            ]
        },
        {
            "id": 2,
            "name": "Sad Apelacyjny we Wroclawiu",
            "type": "APPEAL",
            "code": "16660000",
            "parentCourt": null,
            "divisions": []
        },
     
         ...

    ],
    "queryTemplate": {
        "pageSize": {
            "value": 20,
            "description": "Represents maximum number of items on the page",
            "allowedValues": "Any positive integer"
        },
        "pageNumber": {
            "value": 0,
            "description": "Represents current page number",
            "allowedValues": "Not negative integer"
        }
    },
    "info": null
}
```
-----------------------
## Serwis pobierania danych o izbach sądu najwyższego
 HTTP request	| Opis 
--- | ---
 GET api/dump/scChambers| Umożliwia pobieranie danych o izbach sądu najwyższego

### Parametry
Nazwa parametru	| Typ wartości	| Opis
--------------- |--------------- | ------
pageNumber | Nieujemna liczba całkowita | Określa numer strony
pageSize | Dodatnia liczba całkowita | Określa ilość elementów na stronie

### Przykład

#### Zapytanie
`GET http://localhost/api/dump/scChambers`
#### Odpowiedź
```
{
    "links": [
        {
            "rel": "self",
            "href": "http://localhost/api/dump/scChambers?pageSize=20&pageNumber=0"
        },
        {
            "rel": "next",
            "href": "http://localhost/api/dump/scChambers?pageSize=20&pageNumber=1"
        }
    ],
    "items": [
        {
            "id": 1,
            "name": "Izba Cywilna",
            "divisions": [
                {
                    "id": 1,
                    "name": "Wydzial karny I",
                    "fullName": "Wydzial karny I pelna nazwa"
                }
            ]
        },

           ...

    ],
    "queryTemplate": {
        "pageSize": {
            "value": 20,
            "description": "Represents maximum number of items on the page",
            "allowedValues": "Any positive integer"
        },
        "pageNumber": {
            "value": 0,
            "description": "Represents current page number",
            "allowedValues": "Not negative integer"
        }
    },
    "info": null
}
```

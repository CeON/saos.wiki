During the import of judgments from external sources, SAOS tries to correct obvious mistakes. For example if a judge's name is "Sędzia Jan Kowalski" (Sędzia means Judge in polish) then it will be changed to "Jan Kowalski". The correction rules can be modified to some extent without the need of changing the code. 

Any correction made by the import process is saved in the SAOS database so it can be reported or shown to the user.

The tables below list all the corrections that are made to the specific imported data.

Data Source: Common Court

dsdsd|sdsdsds
-----|-------
sdsds|sddsdd


Corrected object | Corrected property | Operation | Notes
-----------------|--------------------|-----------------------------
Judgment         | JUDGMENT_TYPE      | UPDATE    |
Judge            | NAME               | UPDATE    |
Judge            |                    | DELETE    | if a judge's name is empty or has only non-aphabetical characters or is non-unique for the given judgment
 



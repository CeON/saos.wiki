During the import of judgments from external sources, SAOS tries to correct obvious mistakes. For example if a judge's name is "Sędzia Jan Kowalski" (Sędzia means Judge in polish) then it will be changed to "Jan Kowalski". The correction rules can be modified to some extent without the need of changing the code. 

Any correction made by the import process is saved in the SAOS database so it can be reported or shown to the user.

The tables below list all the corrections that are made to the data from specific sources.


***

## All sources

Corrected object | Corrected property | Operation | Notes
-----------------|--------------------|-----------|-----------------
Judge            | NAME               | UPDATE    |
Judge            |                    | DELETE    | <sup>if a judge's name is empty or has only non-aphabetical characters or is non-unique in a judgment</sup>  

  
  

## Specific for Common Court


Corrected object | Corrected property | Operation | Notes
-----------------|--------------------|-----------|-----------------
Judgment         | JUDGMENT_TYPE      | UPDATE    |  
 
  
   

## Specific for Supreme Court

Corrected object | Corrected property | Operation | Notes
-----------------|--------------------|-----------|-----------------
Judgment         | JUDGMENT_TYPE      | UPDATE    |
SupremeCourtChamber| NAME             | UPDATE    |
SupremeCourtJudgmentForm| NAME        | UPDATE    |

 


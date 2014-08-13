## The issue labels have been divided into three domains:

1. Activity
1. Functionality
1. Rejection reason - says that the given task has been rejected and why

## Activity labels
Give information on what type of work will be/ has been involved in completing the given task. The activity label title are prefixed with 'a'. 
* bug - correct the reported bug
* concept - invent a solution of the given problem without actual implementing it
* env - configure and/or prepare application environment (jenkins, deployment scripts etc.)
* explore - find more information on the given technology or solution
* impl - write new code that add or changes some functionality
* question - anwser the asked question
* refactor - change the code but only in respect to its quality, not meaning or functionality

## Functionality labels
Inform which functionality of the application will be/ has been affected by the task. The label titles are prefixed with 'f'.
* core - the basis of the application architecture or code that is commonly used by various parts of the system. For example: spring configuration, persistence layer repository services or some of webapp tags, javascripts.
* gui - parts of the system that are directly related to web user experience and that are not part of greater functionality, e.g. screen showing judgment details (but not search screen which is one of the parts of the search functionality).
* import - the data import functionality
* restful-api - the restful api of the system
* search - the search functionaly based on solr (judgment search, court search etc.)

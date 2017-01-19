```
! [UQuery, ... ]
```
```
UQuery = QueryName [QueryArgs] [ '{' QueryField, ... '}' ]
QueryName = 'DatabaseTable' | 'Function'
QueryArgs = '(' Object ')' 
QueryField = 'identifier' '=' Lvalue
```
Example : 
```
!
    Users({if:["id = 5"]}){ 
        name = 'blixit',
        age = 24
    } 
    #immatriculation value is a random value for this wiki
    Cars({if:["id = 1825 AND immatriculation = 'FR 456 DC E' "]}){ 
        owner = 'Mr Blixit', 
        insurance_paid = true
    } 
```
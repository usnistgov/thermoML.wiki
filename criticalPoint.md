an optional element for [phaseField](phaseField) elements to describing if a the state of a phase field is a critical point.  if so (1), other wise it is assumed to not be a critical point (default 0).  If the state is a critical point, all [phases*](phase*) listed are involved at the critical point.

locations:

*[dataReport](dataReport) / [phaseField](phaseField) /

--------
# Attributes
|field | description|
|:---:|:---:|
|Name | criticalPoint|
|Is Reference | false|
|data type| [xsd:boolean](https://www.w3schools.com/xml/schema_dtypes_misc.asp)
|default|0 |
|Fixed| | 
|MinOccurs| 0|
|MaxOccurs| 1|
|form|qualified|
|nillable|false|
|ID ||
|Component|element|

## example
````   
 <phaseField id="45">
    <label>critical point S+L+G </label>
     <phase ref="12"/>
     <phase ref="14"/>    
     <phase ref="15"/>
     <criticalPoint>1</criticalPoint>
</phaseField>
````
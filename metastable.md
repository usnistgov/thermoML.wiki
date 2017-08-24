an optional element for [phase](phase) elements to describe if a phase is stable (0) or metastable (1).

locations:

*[dataReport](dataReport) / [phase](phase) /

--------
# Attributes
|field | description|
|:---:|:---:|
|Name | metastable|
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
 <phase id="33">
    <label>2AHII</label>
    <type>liquid</type>
    <metastable>1</metastable>
    <bioState>other</bioState>
</phase>
````
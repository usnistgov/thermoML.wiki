an optional element for [phaseField](phaseField) elements to used to describe phase transitions uniquely.  The concept of zero phase fraction applies to identify where boundaries between phases occur.  Below are examples of how some common phase transitions would be defined as zero phase fractions.

![image](/uploads/fffbcc2a14b88afb4cc94c29b804f7a1/image.png)

locations:

*[dataReport](dataReport) / [phaseField](phaseField) /

--------
# Attributes
|field | description|
|:---:|:---:|
|Name | zeroPhaseFraction|
|Is Reference | false|
|data type| [tml:phaseRefType](phase*)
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
    <phaseField id="232"> 
<label>gamma (16) +delta (15) <--> delta   (i.e. 0Gamma (16)) </label>
     <phase ref="16"/> 
     <phase ref="15"/>
     <zeroPhaseFraction ref="16"/>
</phaseField>

````
# phaseField

phaseField is a complex element that is a subelement of [dataReport](dataReport). it consists of many different elements in an attempt to allow for full representation of a collection of known or unknown phase associated with specific points found in a document.  This element was added in an effort to better illustrate phase transformations in complex systems.  Furthermore, it allows for those phases present at a specified [datapoints](point) to be linked to specific [phases](phase).  phaseField **requires** the use of [id-phaseField](id-phaseField) and a [phase*](phase*).

 it identifies information including:

## *single value* [id key](https://www.w3schools.com/xml/el_key.asp) attribute  for a phase field
|[id-phaseField](id-phaseField)|
|:--:|
|which can be linked with other elements in the [dataReport](dataReport)|

## *single value* elements consisting of *open strings* or *integers* associated with phase:

|[[label]]|
:---:|:------:|:----:|:---:|:----:|:--|
an identifier to provide information to the user of the XML file|

## *Single Value* elements with *boolean* values associated with phase:
|[[criticalPoint]]|
:---:|:------:|:----:|:---:|:----:|:--|
|1 to indicate critical point<br> 0 default|


## *Unlimited Value* elements of *key refs* associated with [phase](phase):
|[[phase*]]|[[zeroPhaseFraction]]
|:-------:|:-------:|
a link to 1 or more phases associated with a phase field| a link to identify a phase that is in thermodynamic equilibrium, however it consists of zero phase fraction of that phase, i.e. initiation or conclusion of a phase transition. 

## example

````
 <phaseField id="221"> 
     <label>liquidus (L+D)</label>
     <phase ref="16"/>
     <phase ref="17"/>
     <zeroPhaseFraction ref="16"/>
 </phaseField>
````
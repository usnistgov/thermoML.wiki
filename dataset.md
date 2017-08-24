# dataSet

dataSet is a complex element that is a subelement of [dataReport](dataReport). it consists of many different elements in an attempt to allow for full representation of thermophysical property data information including:

## *single value* [id key](https://www.w3schools.com/xml/el_key.asp) attribute  for dataSet
|[id-dataSet](id-dataSet)|
|:--:|
|which can be linked with other elements in the [dataReport](dataReport)|

## *single value* elements consisting of *open strings* associated with dataSet:

|[[label]]|[[compiler]]|[[contributer]]|
:---:|:------:|:----:|:---:|:----
an identifier to provide information to the user of the XML file| the name of the person who compiled the data contained in the thermoML file | an identifier for a particular project, institution, or general source of the thermoML file.

## *Single Value* elements with *restricted strings* associated with dataSet:

|[[expPurpose]]|
:-------:|:-------:|:-------:
Principal objective of the work<br>Secondary purpose (by-product of other objective)<br>Determined for identification of a synthesized compound<br> | 

## *single value* complex elements associated with dataSet
|[[citation]]|[[system]]|
|:-----:|:-----:|
for linking the citation information to a specific dataset| for linking the final system prior to testing|

## *unlimited value*  complex elements associated with dataSet
|[[referenceDetails]]|[[fixedConditions]]|[[variableConditions]]|[[property]]|[[equation]]|[[point]]
|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
reference information for the dataset|details about fixed conditions (T,P,H,X_i,etc.) and measurement of those conditions. This is where the constant values are stored.|details about variable conditions (T,P,H,X_i,etc.)| where details about properties and property measurement.|for use to describe equations.|where variable values, phase fields, property values, and uncertainties are described.

## *date* type associated with dataSet
|[[date]]|
|:--------:|
date of thermoML file creation| 
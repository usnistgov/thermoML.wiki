# system

system is a complex element that is a subelement of [dataReport](dataReport). It consists of many different elements in an attempt to allow for many experimental metadata usually reported in the experimental section, it identifies information including:

## *single value* [id key](https://www.w3schools.com/xml/el_key.asp)  attribute for system
|[id-system](id-system)|
|:--:|
|which can be linked with other elements in the [dataReport](dataReport)|

## *single value* elements consisting of *open strings* or *integers* associated with phase:

|[[label]]|
:---:|:------:|:----:|:---:|:----:|:--|
an identifier to provide information to the user of the XML file| 

## a **choice** between four different system description elements:

|[[sample]]|[[multiComponent]]|[[processing]]|[[reaction]]|
:---:|:------:|:----:|:---:|:----:|:--|
|physical specimen details and characterization|a method of describing components in a system| any processing done to specimens prior to testing|reaction information (participants, buffers, catalysts)
|[[label]]<br>[[chemical]]<br>[[system]]<br>[[source]]<br>[[reportingStatus]]<br>[[componentCharacterization]]<br>[[materialForm]]|[[label]]<br>[[multiComponentType]]<br>[[compositionBasis]]<br> [[alloyName]]<br>[[component]] |[[label]]<br>[[chemical]]<br>[[system]]<br>[[processingStep]]| [[label]]<br>[[participant]]<br>[[solvent]]<br>[[auxiliarySubstance]]<br>[[electronNumber]]<br>[[reactionFormalism]]<br>[[reactionType]]<br>[[RInchi]]<br>[[reactionSMILES]]<br>[[sybylLineNoation]]

*note the fields in the above choice are complex, to see what each entails select the text above.
# chemical

chemical is a complex element that is a subelement of [dataReport](dataReport). it consists of many different elements in an attempt to allow for full representation of chemical components found in a document, it identifies information.  Furthermore, chemical **requires** the use of a [id-chemical](id-chemical).

## *single value* [id key](https://www.w3schools.com/xml/el_key.asp) attribute  for chemical
|[id-chemical](id-chemical)|
|:--:|
|which can be linked with other elements in the [dataReport](dataReport)|

## *single value* elements consisting of *open strings* or *integers* associated with chemical:

|[[label]]|[[CASName]]|[[IUPACName]]|[[molecularFormula]]|
:---:|:------:|:----:|:---:|:----:|:--|
an identifier to provide information to the user of the XML file| name as given by the chemical abstract service| International Union of Physics and Chemistry Name| the chemical molecular formula|

|[[pubChemID]]|[[standardInChi]]|[[standardInChiKey]]|
:---:|:------:|:----:|:---:|:----:|:--|
 a chemical id as given by [pubChem](https://pubchem.ncbi.nlm.nih.gov/search/)|[Standard INternational CHemical Identifier](http://www.inchi-trust.org/) key assigned by [IUPAC](https://iupac.org/)| hashed standard [INternational CHemical Identifier key](http://www.inchi-trust.org/) assigned by [IUPAC](https://iupac.org/)

## *Single Value* elements with *restricted strings* associated with chemical:

|[[speciationState]]|
:-------:|
|equilibrium<br>single species|

## *Unlimited Value* elements of *free strings* associated with chemical:
|[[commonName]]|[[SMILES]]
|:-------:|:-------:|
common names used for an element| chemicals identified by the Simplified Molecular-Input Line-Entry System


## choice of sub elements of chemical, and below associated with chemical
[[organizationID]]|[[regNum]]|[[ion]]|[[biomaterial]]|[[polymer]]|
:------:|:------:|:------:|:------:|:------:|:------:
details as used by an organization| Registery chemical identifier (Organizational or CASRN-Chemical Abstract Service Registry Number)| details related to a journal| details related to a patent| details related to a report| details related to a thesis
|[[organizationIdentifier]]<br>[[organization]]| [[CASRNum]]<br>[[organizationGivenNumber]]<br>[[organizationName]]| [[charge]]|[[ECNumber]]<br>[[PDBidentifier]]|[[numberAvgMolMass]]<br>[[peakAvgMolMass]]<br>[[viscosityAvgMolMass]]<br>[[massAvgMolMass]]<br>[[zAvgMolMass]]<br>[[molarMassDispersity]]<br>[[degOfPolymerizationDispersity]]|


## example
````
<chemical id="21">
    <commonName>9-Octadecenoic acid, 1-[[[(2-aminoethoxy)hydroxyphosphinyl]oxy]methyl]-1,2-ethanediyl ester, (E,E)-</commonName>
    <molecularFormula>C41H79NO8P</molecularFormula>
 </chemical>
````
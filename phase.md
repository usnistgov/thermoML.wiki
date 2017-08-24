# phase

phase is a complex element that is a subelement of [dataReport](dataReport). it consists of many different elements in an attempt to allow for full representation of a known or unknown phase found in a document, it identifies information.  Phase **requires** the use of the  [type](type) and [id-phase](id-phase).

## *single value* [id key](https://www.w3schools.com/xml/el_key.asp) attribute  for phase
|[id-phase](id-phase)|
|:--:|
|which can be linked with other elements in the [dataReport](dataReport)|

## *single value* elements consisting of *open strings* or *integers* associated with phase:

|[[label]]|[[wycoffSequence]]|
:---:|:------:|:----:|:---:|:----:|:--|
an identifier to provide information to the user of the XML file| description of atom locations in phase| 

## *Single Value* elements with *boolean* values associated with phase:
|[[metastable]]|[[superconductive]]|
:---:|:------:|:----:|:---:|:----:|:--|
|1 to indicate metastable<br> 0 default| 1 to indicate super conductive<br> 0 default for normal phase

## *Single Value* elements with *restricted strings* associated with phase:

|[[type]]|[[crystalLattice]]|[[magneticState]]|[[bioState]]|
:-------:|:-------:|:-------:|:-------:|:-------:|
|crystal<br>gas<br>glass<br>liquid<br>quasicrystal<br>unknown solid<br>unknown/supercritical fluid<br>inert media at 1 atm<br>cholesteric liquid crystal<br>nematic liquid crystal<br>smectic liquid crystal<br>unknown-type liquid crystal<br>gel<br>subgel| cubic<br>tetragonal<br>hexagonal<br>rhombohedral<br>otrhorhombic<br>monoclinic<br>triclinic|non-magnetic<br>paramagnetic<br>ferromagnetic<br>antiferromagnetic<br>complex magnetism| native <br>denatured <br>subgel <br>gel <br> ripple <br> other

these are long lists, to see a list select the text below

|[[SGTEName]]|[[spaceGroup]]|[[spaceGroupNumber]]|[[Strukturbericht]]|[[pearssonSymbol]]|[[prototype]]
:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|


## *Unlimited Value* elements of *free strings* associated with phase:
|[[commonName]]|
|:-------:|:-------:|
common names used for an phase| 


## choice of sub elements of chemical, and below associated with phase:
|[[molecularFormula]]|
|:------:|
|an option to link multiple components of a chemical formula, via linking of [chemical](chemical) components consisting of specified [amount](amounts) for a specific phase. In either a mole fraction, mass fraction.|

## *Single Value* elements of *anyURI* associated with phase:
|[[cifReferenceID]]|
|:-------:|:-------:|
an identifier for specific crystal phases|


## example
````
    <phase id="15">
              <label>gammaFe</label>
              <type>crystal</type> 
              <commonName>gamma_fe</commonName>
    </phase>
````
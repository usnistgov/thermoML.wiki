# dataReport

dataReport is the root element of ThermoML, it is a [complex element](https://www.w3schools.com/xml/schema_complex.asp) consisting of 6 more complex elements and also many *Constraints* which are defined relationships between [key elements](https://www.w3schools.com/xml/el_key.asp) and [keyref elements](https://www.w3schools.com/xml/el_keyref.asp) which specify rules for key id and references throughout the document. keyref elements will be indicated with an *, i.e. for a key ref for  a [phase](phase) will be indicated by [phase*](phase*), this delimits the use of phase as an subelement and later on as the same title of a sub-subelement.

The dataReport does not require the use of [phaseField](phaseField) but does **require** the other 5  subelements in every dataset.


[[citation]] | [[chemical]]  |  [[phase]]
:----:|:----:|:-----: 
where all information about a literature source is stored.|where all information used to identify chemical species is stored.|where all information describing involved phases are stored

[[phaseField]] |[[system]]|[[dataset]]-
:------:|:-----:|:-----:
where multiple phases can be linked, and important phase transition information can be utilized.|where information related to (1) [processing history](processingHistory), (2) [combining of materials](multiComponent), (3) [purity determination](componentCharacterization), (4) [microsctructural features may be described](microstructuralFeatures), and (5) [reaction information](reaction) can be detailed.|where [fixedConditions](fixedConditions), [variableConditions](variableConditions), [referenceConditions](referenceConditions), [property](property) information, and datapoints can be stored, and linked with the other five sub elements through the use of [keyref elements](https://www.w3schools.com/xml/el_keyref.asp)


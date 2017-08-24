# Technical documentation
All elements within the XML document are listed below. They are sorted via branch levels, with [dataReport](dataReport) being the root element. [Citation](citation), [chemical](chemical), [phase](phase), [phasefield](phaseField), [system](system) and [datasets](dataset) are subelements of the data report.  Most of the metadata associated with thermophysical property data can be stored and communicated using the format below.  The image below gives a very brief example of how the metadata stored in a data report is related to a dataset and measurement data.

![dataReport](/uploads/dfd2a95f96981d07cf96d65d865cbd11/dataReport.png)

--- 
# Root element
|[[dataReport]]|
|:--:|

---
## Subelements
| [[citation]] | [[chemical]] | [[phase]] | [[phaseField]] | [[system]] | [[dataset]] |
| :-----------: | :------: | :------------: | :-----------: | :------: | :------------: |

## Sub-sub elements sorted by subelement

| [[citation]] | [[chemical]] | [[phase]] | [[phaseField]] | [[system]] | [[dataset]] |
| :-----------: | :------: | :------------: | :-----------: | :------: | :------------: |
| [[id-citation]] [^1]      | [[id-chemical]] [^1]   | [[id-phase]] [^1]       | [[id-phaseField]] [^1]     | [[id-system]]  [^1] | [[label]]       |
| [[label]]      | [[label]]   | [[label]]        | [[label]]      | [[label]]  | [[ref-citation]] [^2]       |
| [[trcRefID]]   | [[regNum]]   | [[type]]        | [[phase]]       | [[multicomponent]]   | [[ref-system]] [^2]        |
| [[documentType]]      | [[pubChemID]]   | [[name]]        | [[zeroPhaseFraction]]      | [[processing]]  | [[referenceDetails]] [^3]       |
| [[author]]      | [[standardInChi]]   | [[metastable]]        | [[criticalPoint]]      | [[reaction]]  | [[fixedConditions]]       |
| [[keyword]]      | [[standardInChiKey]]   | [[crystalLattice]]        | [[sample]]      |   | [[variableConditions]]       |
| [[yearPublished]]      | [[organizationID]]   | [[spaceGroup]]        |      |   | [[property]]       |
| [[title]]      | [[CASName]]   | [[wyckoffSequence]]        |       |   | [[point]]       |
| [[abstract]]      | [[IUPACName]]   | [[strukturbericht]]        |       |   | [[expPurpose]]       |
| [[language]]      | [[commonName]]   | [[perasonSymbol]]        |       |   | [[compiler]]       |
| [[DOI]]      | [[formulaMolecular]]   | [[prototype]]        |      |   | [[contributer]]       |
| [[URL]]      | [[SMILES]]   | [[magneticState]]        |     |   | [[date]]       |
| [[CASCitation]]      | [[speciationState]]   | [[superconductive]]        |        |    |         |
| [[SourceType]]      | [[ion]] [^3]   | [[stoichiometricCoeff]] [^3]        |        |    |         |
| [[translationOf]]      | [[biomaterial]] [^3]   | [[cifReferenceID]]        |        |    |         |
| [[note]]      | [[+polymer]] [^3]   |          |        |    |         |
|  [[book]] [^3]     |     |          |        |    |         |
| [[journal]] [^3] |     |          |        |    |         |
|  [[conferenceProceed]] [^3]      |     |          |        |    |         |
|  [[patent]] [^3]      |    |          |        |    |         |
|  [[report]]        |    |         |        |    |         |
| [[thesis]][^3]      |     |         |      |    |         |
[^1]: This is an attribute id
[^2]: This field attribute ref
[^3]: This field contains other fields


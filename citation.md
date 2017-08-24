# citation

citation is a complex element that is a subelement of [dataReport](dataReport).   It consists of many different elements in an attempt to allow for full representation of literature identifying information.  Furthermore, it does **require** a [id-citation](id-citation), a [documenType](documentType), and [yearPublished](yearPublished). 



## *single value* [id key](https://www.w3schools.com/xml/el_key.asp) attribute  for citation
|[id-citation](id-citation)|
|:--:|
|which can be linked with other elements in the [dataReport](dataReport)|

## *single value* elements consisting of *open strings* associated with citation:

|[[label]]|[[abstract]]|[[title]]|[[CASCitation]]|[[note]]
:---:|:------:|:----:|:---:|:----
an identifier to provide information to the user of the XML file| where information about the source can be stored, typically provided within the document| the title of the source document described| a specific code as given by the [chemical abstract service](https://www.cas.org/)| noted information provided by others

## *Single Value* elements with *restricted strings* associated with citation:

|[[documentType]]|[[language]]|[[sourceType]]|
:-------:|:-------:|:-------:
book<br>journal<br>report<br>patent<br>thesis<br>conferenceProceedings<br>archivedDocument<br>personalCorrespondence<br>publishedTranslation<br>unspecified| chinese<br>english<br>french<br>german<br>japanese<br>polish<br>russian<br>otherLanguage| original <br>chemicalAbstract<br>other

## *Unlimited Value* elements of *free strings* associated with citation
|[[author]]|[[keyword]]
|:-------:|:-------:|
a list of authors associated with the document| a list of keywords used by the author to describe contents of the document

## *Single Value* elements of *anyURI* associated with citation
|[[DOI]]|[[URL]]
|:-------:|:-------:|
a document object identifier| a url associated with the citation


## *gYear* type associated with citation
|[[yearPublished]]|
|:--------:|
a year associated with publication| 

## *Keyref* to other citation associated with citation
|[[translationOf]]|
|:-------:|
a key ref to another citation to link translated references| 

## choice of sub elements of citation, and below associated with citation
[[book]]|[[conferenceProceed]]|[[journal]]|[[patent]]|[[report]]|[[thesis]]
:------:|:------:|:------:|:------:|:------:|:------:
details related to a book| details related to a conference proceedings| details related to a journal| details related to a patent| details related to a report| details related to a thesis
[[bookTitle]]<br>[[chapter]]<br>[[edition]]<br>[[editor]]<br>[[ISBN]]<br>[[publisher]]<br>[[publisherLocation]]<br>[[volume]]<br>[pages](pages*)| [[conferenceTitle]]<br>[[location]]<br>[[paperIDNum]]<br>[[volume]]<br>[pages](pages*)<br>[[conferenceOrganizer]]<br>[[conferenceStartDate]]<br>[[conferenceEndDate]]<br>[[conferenceStartMonth]]<br>[[conferenceEndMonth]]| [[CODEN]]<br>[[erratumOf]][[IDNum]]<br>[[ISSN]]<br>[[issue]]<br>[[journalName]]<br>[pages](pages*)<br>[[volume]]|[[patentIDNum]]<br>[[patentCountry]]<br>[[patentHolder]]<br>[[patentStartDate]]<br>[[patentEndDate]]|[[IDNum]]<br>[[documentOrigin]]<br>[[pages]]|[[degree]]<br>[[institution]]<br>[[UMIPublicationNumber]]<br>[[location]]


# Use case [examples](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/thermoMLExamples/)
* general purpose [citation](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/citation/) use:
    * all [examples](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/thermoMLExamples/)
* [citation] key-key reference within [dataset](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/dataset/) for another [citation](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/citation/)
    * [this example](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/example1/)
* multiple citations for in the same [dataReport](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/dataReport/)
    * [this example](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/example1/)
* [citation](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/citation/) key-key reference for [translation of](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/translationOf/)
    * [this example](https://gitlab.nist.gov/gitlab/eap/thermoML/wikis/example1/)

## example:

````
    <citation id="50">
        <label>
            example of a citation
        </label>
        <TRCRefID>
            <yearPub>1966</yearPub>
            <author1>Vol</author1>
            <author2>Koh</author2>
            <authorN>0</authorN>
        </TRCRefID>
        <abstract>Die bisher veroffentlichten Daten der Schmelzwarme von Eisen, Kobalt und Nickel unterscheiden sich beachtlich und sind teilweise mit grossen Fehlergrenzen behaftet. Die gleiche Feststellung betrifft auch die Atomwarme im flussigen Zustand der drei Metalle. Eine Neubestimmung dieser Grossen erschien somit wunschenswert. Das von BRAUN und KOHLHAAS 1 entwickelte, unter Schutzgas betriebene, adiabatisch arbeitende Hochtemperaturkalorimeter erlaubt eine kontinuierliche Messung der spezifischen Warme und gleichzeitig eine Ermittlung der Umwandlungswarmen von Metallen im festen Zustand. Dieses Kalorimeter wurde mit einigen Anderungen versehen, die ausfuhrlich bei VOLLMER 2 beschrieben werden und nunmehr auch eine kontinuierliche Messung an flussigen Metallen ermoglichen.</abstract>
        <author>Vollmer, O.</author>
        <author>Kohlhaas, R. </author>
        <author>Barun, M.</author>
        <documentType>journal</documentType>
        <language>German</language>

        <title>Die Schmelzwarme und die Atomwarme im schmelzflussigen Bereich von Eisen, Kobalt und Nickel</title>
        <yearPublished>1966</yearPublished>
        <journal>
            <journalName>Z. Natuforsch.</journalName>
            <pages>181-182</pages>
            <volume>21a</volume>
        </journal>

        <note>this is a trial</note>
    </citation> 
````
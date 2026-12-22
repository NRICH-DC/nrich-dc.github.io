# N-RICH Digitisation Capabilities - Formal Specifications<a id="top"></a>

## Introduction

These specifications are the outcome of the N-RICH Digitisation
Capabilities Pilot and target cultural heritage digitisation resulting in 2D
image artefacts and the associated metadata. Taking inspiration from the IMPULSE
Consortium’s [Deliverable D3.4: Guidelines on simplification of metadata based
on open standards](https://zenodo.org/records/18301994), the objective is to establish
a “minimum viable set” of requirements that cohere existing standards and guidelines 
which should allow the construction of a federated research infrastructure.

### Audience
This document is intended primarily for technical specialists implementing N-RICH compatible infrastructure and tools.

### Terminology

The key words *MUST*, *MUST NOT*, *REQUIRED*, *SHOULD*, *SHOULD NOT*,
*RECOMMENDED*, and *OPTIONAL* in this document are to be interpreted as
described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

For a more discursive expression of the standards, please see the [Plain Language Specifications](NRICH_DCP_SpecEx.md)

### Overview

These recommendations will follow the conceptual workflow used
in the Review of Standards and Guidelines.  This is deliberately not an
expansive specification and the expectation is that this will extend over time
as skills and technology evolve.

- **Selection** is concerned with identifying objects as in-scope (i.e. cultural
heritage), then making a series of evaluation and selection decisions: to
determine whether they are accessioned into a collection, and
subsequently, to determine priority for downstream actions such as conservation
or digitisation. 
- **Metadata** focuses on metadata creation to go alongside the digitised artefact.
This includes descriptive information about the underlying artefect and
technical information but, also links to related objects and rights related
information.
- **Reproduction** is largely a technical activity and thus amenable to setting and
measuring quality standards. This specification focuses on 2D imaging. 
- **Preservation** concerns the long-term availability of the digitised object
(to avoid having to re-digitise). Often file formats suitable for preservation
are not optimal for use by the public or researchers.
- **Access** needs to consider both human and machine consumption which requires both
presentation systems and APIs. However, discovery and reliable referencing is
also requirements.

## Compliance Levels

The specification identifies 3 levels of compliance which map to RFC 2119 terminology as detailed below.

| Level | Requirements |
| ----- | ----- |
| Baseline | The "minumum viable set". Elements identified by key words *MUST, MUST NOT* and *REQUIRED.* |
| Extended  | Baseline elements plus those identified by the key words *SHOULD*, *SHOULD NOT* and *RECOMMENDED.* |
| Aspirational | Extended elements plus those identified by the key word *OPTIONAL.* |

## Selection

### Specification

Transparency around how and why selections decisions have been made is essential
so that the researchers and the public can understand gap between what is
available and what exists (or exist*ed*). This information is made available in
the documents outlined in the table below. 
- When a document exists, it MUST be made available online unless there are legal or ethical concerns that indicate otherwise.
- When published collection or item level documentation exists, it MUST be linked in the *provenance* metadata for the objects to which they apply.
- When CARE (see below) considerations apply, they MUST be covered in an appropriate item or collection level appraisal document.

| Document  | Requirements |
| ----- | ----- |
| Collection/Accession Documentation<br> – why and how collections and/or items are acquired | MUST be published at organisation level<br>SHOULD be published at a collection level<br>OPTIONAL at item level (for special acquisitions) |
| Digitisation Documentation<br> – why material is selected for digitisation and how it is digitised | SHOULD be published at organisation level<br>SHOULD be published at a collection/project level<br>OPTIONAL at item level (for special acquisitions) |
| Appraisal/Evaluation Document<br> - why is an item/collection considered culturally significant, at risk and/or unique | OPTIONAL at a collection level<br>OPTIONAL at item level (for special acquisitions) |

### Guidelines

The [UNESCO Recommendation Concerning the Preservation of, and Access to, Documentary Heritage Incl. Digital Form (2015)](https://unesdoc.unesco.org/ark:/48223/pf0000244675.page=5) goes into considerable detail on good practice for selection processes and the accompanying documentation.

The [CARE Principles](https://www.gida-global.org/careprinciples) outline specific considerations for the treatment of indigenous (and other culturally sensitive) materials.

Data Sheets and Data Envelopes are documentary formats originally aimed at more scientific datasets that are increasingly being applied to cultural data and can be used in this context.
- [Huygens Institute's Data Envelopes](https://www.huygens.knaw.nl/en/projecten/accessing-context/)
- [Data sheets for datasets](https://dl.acm.org/doi/10.1145/3458723)
- [KB Netherlands Datasheets Project](https://zenodo.org/records/8375034)

## Metadata

This section focuses on object metadata that is made available to researchers
and the public through the N-RICH shared infrastructure. Metadata is structured
rather than documentary information, and is thus more amenable to computation
and automation. Cultural heritage materials are enormously diverse so the common attributes
that can be used to construct generic interfaces for services such as discovery
are somewhat limited. This specification is based on [Dublin
Core](https://www.dublincore.org/specifications/) Elements with some additions
from the more specific DC Terms. However, for richer metadata, both the Europeana Data Model and LinkedArt 
are supported. 

Note that some fields specifically refer to attributes of the artefacts being digitised which are inherited by the digital assets, while others are unique to the digital assets. This distinction does not apply to born-digital materials, of course. This specification avoids making a distinction between the actual artefacts and more abstract bibliographic entities such as [Works and Manifestations](https://www.ifla.org/wp-content/uploads/2019/05/assets/cataloguing/frbr/frbr.pdf) which apply to specific types of material. Since the specification provides for linking to native metadata, this information can still be exposed and explored if required.

### Specification

- Organisations will usually keep metadata or documentation in native formats depending on their internal systems or needs. If these records are available online they MUST be linked in the metadata using *related* or *source*
- Standardised formats, controlled vocabularies or authoritative references SHOULD be used in preference to plaintext where this is indicated in parentheses.
- If a [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) entry exists for a person, organisation or place it SHOULD be used in addition to any other authoritative sources. While Wikidata is not the authoritative source for information on these entities itself, it links to multiple such sources and can be a valuable disambiguation tool.
- It can be useful to see how metadata (catalogues) have changed when they are updated. Keeping historical metadata records and making them available online is OPTIONAL.
- Items marked with an asterisk can occur more than once in a metadata record. 

**Metadata about the Physical Artefact**

| **DC**  | **Notes** | 
| :--- | :--- |
| dc:title | MUST be present, plaintext |
| dc:description | MUST be present, plaintext |
| dc:type* | MUST be present, plain text keywords or SHOULD use a controlled vocabulary such as [DCMI Type Vocabulary](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#section-7)) |
| dc:identifier | MUST be present |
| dc:creator* | MUST be present, plaintext names or SHOULD use authority references such as [ISNI](https://isni.org/)/Wikidata |
| dc:contributor* | MUST be present, if required, plaintext names or SHOULD use authority references/Wikidata (as with *creator*) | 
| dcterms:created | MUST be present, SHOULD use ([ISO8601](https://www.iso.org/standard/70908.html) including EDTF) |
| dc:subject* | MUST be present, SHOULD use controlled vocabularies such as ([LCSH](https://www.loc.gov/aba/publications/FreeLCSH/freelcsh.html)) or [Social History and Industrial Classification](https://shcg.org.uk/resource/shic/)| 
| dcterms:spatial | MUST be present for maps and similar materials, SHOULD use ([ISO 6709](https://en.wikipedia.org/wiki/ISO_6709), [ISO 3166](https://www.iso.org/iso-3166-country-codes.html) (country codes), a [GeoNames](https://www.geonames.org/) URL or a Wikidata URL referencing for a geopolitical entity |
| dcterms:temporal | MUST be present for archival records and other materials with a temporal scope, SHOULD use ([ISO8601](https://www.iso.org/standard/70908.html) including EDTF) |
| dc:language* | MUST be present for text-bearing artefacts, SHOULD use [RFC3066](http://www.ietf.org/rfc/rfc3066.txt)/[ISO 639](http://www.oasis-open.org/cover/so639a.html)) identifiers |
| dcterms:provenance* | SHOULD be present, MUST be one or more URL links to selection documentation where it exists at an organisational or item level |

**Metadata about Digital Asset**

| **DC**  | **Notes** |
| :--- | :--- |
| dc:source* | MUST be present, provided a relevant record exists online. MUST be a URL link to the original native metadata record for the digital asset, or, if not available, the physical artefact |
| dcterms:references* | MUST be present, provided the digital asset exists online. SHOULD be a URL referencing a IIIF manifest and, if not, MUST be a URL referencing a ZIP file which contains the images (see the [Access](#access) section for more detail)  |
| dcterms:license* | MUST be present, MUST be compliant with UKRI Research Data Policy. SHOULD be a machine-readable license encoded using [Open Digital Rights Language](https://www.w3.org/TR/odrl-model/)|
| dcterms:rightsHolder | MUST be present, SHOULD use [Research Organisation identifier](https://ror.org/), ISNI etc.| 
| dc:format | MUST be present, provided the digital asset is available online, and SHOULD use ([MIME Type](http://www.iana.org/assignments/media-types/)) |
| dc:identifier* | MUST be present and include at least one persistent identifier |
| dc:publisher | MUST be present, SHOULD use [ROR](https://ror.org/) |
| dcterms:issued | MUST be present, SHOULD use ([ISO8601](https://www.iso.org/standard/70908.html) including EDTF) | 

### Mappings 
This specification allows for the use of the Europeana Data Model and LinkedArt as metadata publishing formats in addition to Dublin Core. These are more expressive models which can permit a more nuanced expression of object metadata (see OPTIONAL Event Metadata below). Whichever standards is chosen, they MUST be serialised as [RDF/XML](https://www.w3.org/TR/rdf-syntax-grammar/) or JSON-LD for harvesting. This section provides field mappings between the respective standards as well as SPECTRUM, and others.

**Spectrum mapping**

| **Metadata type** | **Dublin Core** | **Spectrum mapping** | **Notes** |
| :---: | :---: | :---: | :---: |
| Artefact | [title](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/title/) | [Title](https://collectionstrust.org.uk/resource/title/)<br> If no formal title, then: [Object name](https://collectionstrust.org.uk/resource/object-name/)<br> - [Object name type](https://collectionstrust.org.uk/resource/object-name-type/) | In Spectrum, Object name has a sub field of Object name type which should be used to denote if it is a simple name, specific or taxonomic name. |
| Artefact | [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/elements11/identifier/) | [Object number](https://collectionstrust.org.uk/resource/object-number/) |  |
| Artefact | [description](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/description/) | [Brief description](https://collectionstrust.org.uk/resource/brief-description/) |  |
| Artefact | [type](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/type/) | [Object name](https://collectionstrust.org.uk/resource/object-name/)<br> - [Object name type](https://collectionstrust.org.uk/resource/object-name-type/) = object type | In Spectrum, Object name has a sub field of Object name type which should be used to denote if it is a simple name, specific or taxonomic name. For type, it should say ‘object type’. |
| Artefact | [creator](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/creator/) | [Object production person](https://collectionstrust.org.uk/resource/object-production-person/)<br> [Object production organisation](https://collectionstrust.org.uk/resource/object-production-organisation/)<br> [Object production people](https://collectionstrust.org.uk/resource/object-production-people/) | Spectrum breaks this down into people, organisation and person. There isn’t a generic creator. |
| Artefact | [contributor](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/contributor/) | [Associated person](https://collectionstrust.org.uk/resource/associated-person/)<br> [Associated organisation](https://collectionstrust.org.uk/resource/associated-organisation/)<br> [Associated people](https://collectionstrust.org.uk/resource/associated-people/)<br> - [Association type](https://collectionstrust.org.uk/resource/association-type/) | Spectrum breaks this down into people, organisation and person. There isn’t a generic creator.<br>  Association type is used to define the type of association / contribution. |
| Artefact | [created](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/created/) | [Object production date](https://collectionstrust.org.uk/resource/object-production-date/) |  |
| Artefact | [subject](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/subject/) | [Associated concept](https://collectionstrust.org.uk/resource/associated-concept/) | Spectrum does not have a generic subject or keyword. Associated concept is what Museum Data Service has used to record subjects and keywords in museum metadata. |
| Artefact | [spatial](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/spatial/) | [Associated place](https://collectionstrust.org.uk/resource/associated-place/)<br> - [Association type](https://collectionstrust.org.uk/resource/association-type/) | Association type would be used to define the type of relationship to place. |
| Artefact | [temporal](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/temporal/) | [Associated date](https://collectionstrust.org.uk/resource/associated-date/)<br> - [Association type](https://collectionstrust.org.uk/resource/association-type/) | Association type would be used to define the type of relationship to the date / period. |
| Artefact | [language](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/language/) | [Content - language](https://collectionstrust.org.uk/resource/content-language/) | This is quite specific for printed material, so doesn’t sit very clearly within Spectrum but it can be done via content-language. |
| Artefact | [medium](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/medium/) | [Material](https://collectionstrust.org.uk/resource/material/) |  |
| Artefact | [provenance](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/provenance/) | [Object history note](https://collectionstrust.org.uk/resource/object-history-note/) |  |
| Digital asset | [source](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/source/) |  | There is no direct Spectrum Unit of Information for this. The N-RICH specification requires a URL to the metadata record and that should be recorded here. |
| Digital asset | [references](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/references/) | [Current reproduction location](https://collectionstrust.org.uk/resource/current-reproduction-location/) | Based on this being identified as the property that the IIIF manifest would be shared under. |
| Digital asset | [license](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/license/) | [Rights out type](https://collectionstrust.org.uk/resource/rights-out-type/) |  |
| Digital asset | [rightsHolder](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/rightsHolder/) | [Right holder – Person](https://collectionstrust.org.uk/resource/right-holder/)<br> [Right holder – Organisation](https://collectionstrust.org.uk/resource/right-holder/)<br> [Right holder - People](https://collectionstrust.org.uk/resource/right-holder/) |  |
| Digital asset | [format](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/format/) | [Reproduction format](https://collectionstrust.org.uk/resource/reproduction-format/) |  |
| Digital asset | [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/identifier/) | [Reproduction number](https://collectionstrust.org.uk/resource/reproduction-number/) |  |
| Digital asset | [publisher](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/publisher/) | [Reproduction creator](https://collectionstrust.org.uk/resource/reproduction-creator/) |  |
| Digital asset | [issued](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/issued/) | [Reproduction date](https://collectionstrust.org.uk/resource/reproduction-date/) |  |

**LinkedArt Mapping**

| **Metadata type** | **Dublin Core** | **Linked Art mapping** | **Notes** |
| :---: | :---: | :---: | :---: |
| Artefact | [title](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/title/) | Identified_by<br> - Type: “Name”<br> - Label: | The name or title of the artefact should be recorded under the label property |
| Artefact | [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/elements11/identifier/) | Identified_by<br> - Type: “Identifier”<br> - Label: | The identifier is specified in the label property |
| Artefact | [description](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/description/) | Referred_to_by<br> - Type: “LinguisticObject”<br> - Classified_as<br> - Type: "Description"<br> - Content: | The description is recorded under the content property. |
| Artefact | [type](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/type/) | Classified_as<br> - Type<br> -Type_of_work |  |
| Artefact | [creator](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/creator/) | Produced_by<br> - Type: “Production”<br> - Carried_out_by |  |
| Artefact | [contributor](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/contributor/) | Produced_by<br> - Type:<br> - Carried_out_by | The type specifies the contribution |
| Artefact | [created](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/created/) | Produced_by<br> - Timespan |  |
| Artefact | [subject](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/subject/) | Type: “VisualItem”<br> - About |  |
| Artefact | [spatial](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/spatial/) | Produced_by<br> - Type:<br> - Took_place_at | Type can be used to define to relationship to the spatial |
| Artefact | [temporal](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/temporal/) | Produced_by<br> - Type:<br> - timespan | Type can be used to define to relationship to the temporal |
| Artefact | [language](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/language/) | Type: “LinguisticObject”<br> - Classified_as<br> - Language |  |
| Artefact | [medium](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/medium/) | Made_of<br> - Type: “Material”<br> - Label: | The actual material is recorded in label |
| Artefact | [provenance](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/provenance/) | Type: “Activity”<br> - Type: “Provenance Activity” | LinkedArt has quite a structured approach to provenance, so under the activity type, defined as provenance activity, there are a range of other properties relating to timespan, acquisition, transfer of title, payment etc. |
| Digital asset | [source](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/source/) | Type: “DigitalObject”<br> - Access_point<br> - ID<br> - Type: “Digital object” | ID would be where a URL would be added |
| Digital asset | [references](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/references/) | Subject_of<br> - Type: “LinguisticObject”<br> - Digitally_carried_by<br> - Type: “DigitalObject”<br> - Access_point<br> - ID<br> - Type: “Digital Object” | The ID is where the IIIF manifest would be added |
| Digital asset | [license](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/license/) | Type: “VisualItem”<br> - Referred_to_by<br> - Type: “LinguisticObject”<br> - Classified_as<br> - Label: Copyright/License Statement<br> - Content: | Content would be used to specify the actual licence. |
| Digital asset | [rightsHolder](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/rightsHolder/) | Type: “VisualItem”<br> - Subject_to<br> - Type: “Right”<br> - Classified_as<br> - Label: [insert type of right]<br> - Possessed_by<br> - Label: [insert name of rights holder] | By using type of visual item, we are referring to a right of the visual, rather than the actual object.<br>  The label of classified by specifies the type or right and the possessed by property allows you to give the name of the rights holder. |
| Digital asset | [format](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/format/) | Type: “DigitalObject”<br> - format |  |
| Digital asset | [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/identifier/) | Type: “DigitalObject”<br> - Identified_by<br> - Type: “Identifier”<br> - Content | The identifier will be recorded under content |
| Digital asset | [publisher](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/publisher/) | Type: “DigitalObject”<br> - Created_by<br> - Type:<br> - Carried_out_by | Type could be ‘Creation’ or ‘Published’ with the person or organisation under ‘carried out by’. |
| Digital asset | [issued](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/issued/) | Type: “DigitalObject”<br> - Created_by<br> - Type: “Creation”<br> - Timespan |  |


**Europeana Data Model Mapping**

| **Metadata type** | **Dublin Core** | **European Data Model mapping** | **Notes** |
| :---: | :---: | :---: | :---: |
| Artefact | [title](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/title/) | edm:ProvidedCHO<br> - dc:title |  |
| Artefact | [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/elements11/identifier/) | edm:ProvidedCHO<br> - dc:identifier |  |
| Artefact | [description](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/description/) | edm:ProvidedCHO<br> - dc:description |  |
| Artefact | [type](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/type/) | edm:ProvidedCHO<br> - dc:type |  |
| Artefact | [creator](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/creator/) | edm:ProvidedCHO<br> - dc:creator |  |
| Artefact | [contributor](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/contributor/) | edm:ProvidedCHO<br> - dc:contributor |  |
| Artefact | [created](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/created/) | edm:ProvidedCHO<br> - dc:created |  |
| Artefact | [subject](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/subject/) | edm:ProvidedCHO<br> - dc:subject |  |
| Artefact | [spatial](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/spatial/) | edm:ProvidedCHO<br> - dcterms:spatial |  |
| Artefact | [temporal](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/temporal/) | edm:ProvidedCHO<br> - dcterms:temporal |  |
| Artefact | [language](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/language/) | edm:ProvidedCHO<br> - dc:language |  |
| Artefact | [medium](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/medium/) | edm:ProvidedCHO<br> - dc:format |  |
| Artefact | [provenance](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/provenance/) | edm:ProvidedCHO<br> - dc:provenance |  |
| Digital asset | [source](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/source/) | edm:WebResource<br> - dc:source | A URL |
| Digital asset | [references](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/references/) | edm:WebResource<br> - dcterms:isReferencedBy | Where a IIIF manifest would sit |
| Digital asset | [license](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/license/) | edm:WebResource<br> - edm:rights | The EDM Rights property is different to the dc:rights property below.<br> The edm:rights property requires specific licences to be identified per digital asset / representation. |
| Digital asset | [rightsHolder](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/rightsHolder/) | edm:WebResource<br> - dc:rights | The dc:rights property can be used for more generic rights statements or to identify rights holders. |
| Digital asset | [format](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/format/) | edm:WebResource<br> - dc:format |  |
| Digital asset | [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/identifier/) | edm:WebResource<br> - dc:identifer |  |
| Digital asset | [publisher](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/publisher/) | edm:WebResource<br> - dc:publisher |  |
| Digital asset | [issued](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/issued/) | edm:WebResource<br> - dcterms:issued |  |

Note: for the EDM to connect the artefact and digital asset metadata, an aggregation class is needed with the following set of properties

| **Dublin Core** | **EDM** | **Notes** |
| --- | --- | --- |
| [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/identifier/) | ore:aggregatedCHO | This is the identifier of the artefact |
| [source](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/source/) | edm:isShownBy | This would be the same URL or IIIF manifest represented in either edm:WebResource, dc:source (URL) or edm:WebResource, dcterms:isReferencedBy (specifically for IIIF). |
| [references](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/references/) | edm:hasView | IF there is more than one digital asset, this is used to represent secondary views. |
| [publisher](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/publisher/) | edm:dataProvider | The name of the data provider for the artefact. This doesn’t directly relate to the N-RICH data standard, but would be relevant if using the EDM as there would need to be an organisation ID on Europeana for any organisation using EDM. |
| [publisher](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/publisher/) | edm:provider | If there is a third party, ie the Museum Data Service, then their Europeana organisation ID is noted here. |
| [license](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/license/) | edm:rights |  |


**ISAD(G) & EAD mapping**

It is worth noting that ISAD(G) allows for all of the baseline properties to be addressed, but is often recorded in narrative form, with multiple DC properties being recorded in one or two ISAD(G) fields. 


| **Metadata type** | **Dublin Core** | **ISAD(G) mapping** | **Notes** |
| :---: | :---: | :---: | :---: |
| Artefact | [title](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/title/) | 3.1.2 Title |  |
| Artefact | [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/elements11/identifier/) | 3.1.1. Reference Code(s) |  |
| Artefact | [description](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/description/) | 3.3.1 Scope and content |  |
| Artefact | [type](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/type/) | 3.1.4 Level of description | This doesn’t fit entirely well, but archival descriptions do not provide ‘artefact types’ so, here, we propose the type is the level of description the archival record is referring to (fond, series, file, item) |
| Artefact | [creator](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/creator/) | 3.2.1 Name of creator |  |
| Artefact | [contributor](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/contributor/) | 3.2.1 Name of creator | Name of creator in ISAD(G) allows for multiple types of role in creation.  |
| Artefact | [created](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/created/) | 3.1.3 Dates | Multiple dates are allowed in ISAD(G) and the type of date should be recorded – here it would be ‘created’ |
| Artefact | [subject](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/subject/) | 3.3.1 Scope and content | The subject matter of the archival record being described will usually feature in Scope and Content but as part of a wider narrative. |
| Artefact | [spatial](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/spatial/) | 3.3.1 Scope and content | The spatial / geographical associations of the archival record being described will usually feature in Scope and Content but as part of a wider narrative. |
| Artefact | [temporal](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/temporal/) | 3.1.3 Dates | Multiple dates are allowed in ISAD(G) and the type of date should be recorded |
| Artefact | [language](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/language/) | 3.4.3 Language/scripts of material |  |
| Artefact | [medium](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/medium/) | 3.1.5 Extent and medium | This is a mixture of size and material type but is an appropriate Baseline mapping. |
| Artefact | [provenance](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/provenance/) | 3.2.3 Archival history |  |
| Digital asset | [references](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/references/) | 3.5.2 Existence and location of copies | This is a recorded at the archival record level and points to where the digital assets are |
| Digital asset | [license](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/license/) | 3.4.2 Conditions governing reproduction |  |

EAD is a machine-readable encoding of ISAD(G). Most archival systems can export their ISAD(G) compliant data as EAD.  The EAD format allows for more specific encodings of dates, languages and things like material which would support archival catalogues meeting the Extended data spec level. 


| **Metadata type** | **Dublin Core** | **EAD** **mapping** | **Notes** |
| :---: | :---: | :---: | :---: |
| Artefact | [title](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/title/) | unittitle |  |
| Artefact | [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/elements11/identifier/) | unitid |  |
| Artefact | [description](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/description/) | scopecontent |  |
| Artefact | [type](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/type/) | archdesc level= <br> - c level=  | To draw out the type of archival record being described, EAD uses two forms. If a whole archival hierarchy is being described, it’ll start with archdesc level= [insert the top level of description that is being represented].<br>After that, lower levels of the hierarchy are expressed with c level=  - for example c level=”item” |
| Artefact | [creator](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/creator/) | origination |  |
| Artefact | [contributor](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/contributor/) | origination |  |
| Artefact | [created](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/created/) | unitdate |  |
| Artefact | [subject](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/subject/) | scopecontent |  |
| Artefact | [spatial](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/spatial/) | scopecontent |  |
| Artefact | [temporal](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/temporal/) | unitdate |  |
| Artefact | [language](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/language/) | langmaterial | langmaterial works for Baseline, but for Extended, EAD also enables the use of langcode within langmaterial so the ISO 639-2b language code can be used. |
| Artefact | [medium](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/medium/) | physdesc | physdesc will provide a lot of information in a narrative form, and should provide Baseline level compliance. However, at an Extended level, EAD also allows for physdescstructured which then supports materialtype to be defined specifically. |
| Artefact | [provenance](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/provenance/) | custodhist |  |
| Digital asset | [references](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/references/) | altformavail |  |
| Digital asset | [license](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/license/) | userestrict |  |

**MARC 21**


| **Metadata type** | **Dublin Core** | **MARC** **mapping** | **Notes** |
| :---: | :---: | :---: | :---: |
| Artefact | [title](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/title/) | 130, 245, 246 |  |
| Artefact | [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/elements11/identifier/) | 852 |  |
| Artefact | [description](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/description/) | 520 |  |
| Artefact | [type](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/type/) | Leader06; Leader07; 655 |  |
| Artefact | [creator](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/creator/) | 100; 110; 111; 700; 710; 711 | 100, 110 and 111 refer to the main creator and 700, 710 and 711 allows for additional creators, like co-authors, to be incorporated. |
| Artefact | [contributor](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/contributor/) | 700; 710; 711 | 700; 710 and 711 can be used in creator as secondary named people or organisations as creators but can also be used as general contributors. |
| Artefact | [created](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/created/) | 260; 264; 388 |  |
| Artefact | [subject](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/subject/) | 050; 080; 082; 600; 610; 611; 630; 650; 653 | There are many different type of subject fields across MARC 21. |
| Artefact | [spatial](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/spatial/) | 651; 662; 751; 752 |  |
| Artefact | [temporal](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/temporal/) | 045; 033; 648 |  |
| Artefact | [language](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/language/) | 008/35-37; 041 | 008/35-37 is the main language, whilst 041 refers to additional languages |
| Artefact | [medium](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/medium/) | 340 |  |
| Artefact | [provenance](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/provenance/) | 561; 541 | Ownership history alongside immediate source of acquisition |
| Digital asset | [source](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/source/) | 856 42 $u |  |
| Digital asset | [references](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/references/) | 856 |  |
| Digital asset | [license](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/license/) | 540 $c |  |
| Digital asset | [rightsHolder](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/rightsHolder/) | 540 $d |  |
| Digital asset | [format](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/format/) | 856 41 |  |
| Digital asset | [identifier](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/identifier/) | 856 41 $g; 035 ## $3 $a | 856 41 $g will refer to a formal PID and 035 ## $3 $a refers more to a system ID or file name |
| Digital asset | [publisher](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/publisher/) | 710 $3 $a |   |
| Digital asset | [issued](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/issued/) | 533 |  |


**Other Mappings**

Other useful mappings have already been published elsewhere, although they are much more detailed than required by this specification. 
- Europeana have published a [Mapping from MARC to EDM](https://pro.europeana.eu/files/Europeana_Professional/EuropeanaTech/EuropeanaTech_taskforces/Mapping_Refinement_Extension/Case_studies/Polymath/Mapping%20EDM%20explanations.doc).
- Archives Portal Europe have published a [Mapping from ISAD(G) to EDM](https://www.archivesportaleurope.net/uploads/files/2023_ISAD(G)2EDM.pdf).

### OPTIONAL Additional Event Metadata

The DC-based instantiation of the specification includes provision for a limited amount of basic event information (creation and publication). EDM and LinkedArt both support a richer event based approach to metadata (LinkedArt uses the term "Activity"). Collection holders publishing metadata using these formats can include arbitrary additional event-based metadata. This mechanism allows the expression of complex narratives around digital objects covering history, provenance and cultural impact.   
- Events/activities MUST conform to the same requirements as other metadata:
  - Times/Dates MUST use [ISO8601](https://www.iso.org/standard/70908.html) with EDTF
  - Locations MUST use one of [ISO 6709](https://en.wikipedia.org/wiki/ISO_6709) (geospatial coordinates), [ISO 3166](https://www.iso.org/iso-3166-country-codes.html) (country codes), a [GeoNames](https://www.geonames.org/) URL or a Wikidata URL referencing for a geopolitical entity.
  - Agents MUST reference a recognised identity resource such as a Wikidata URL (as mentioned above) or an [ISNI](https://isni.org/) reference URL.  

### Guidelines

- Some objects might only be described at an aggregate level (e.g. boxes of material). This can be readily accommodated since a record can link to multiple digitised objects (*references*).
- Some objects, might not be able to be made available online for GDPR, CARE sensitivity or other cultural or legal reasons. It is still possible to publish a useful metadata record that records the existence of the object and document how it can be accessed. In this case there will be no *references* in the metadata record. This can also apply to undigitised items.
  - Resources such [Early Modern Letters Online](https://emlo.bodleian.ox.ac.uk/) demonstrate the significant research value of a suitably structured metadata catalogue even in the absence of digitised surrogates.
- Converting from plaintext metadata in the *baseline* to the controlled vocabularies and authorities required by *extended* compliance is a non-trivial task. While improving metadata *at source* is an aspirational goal, there is a need for retrospective conversion. Reconciliation and some AI tools can be used to partially automate such as transition.
- [RightsStatements](https://rightsstatements.org) provides a selection of more cultural heritage licenses that cover cases such as orphaned works or indeterminate copyright status that can be useful where open licensing is not be possible or desirable.
- A selection of common licenses encoded in machine-readable form using ODRL has been produced by the [Ontology Engineering Group at Universidad Politécnica de Madrid](https://rdflicense.linkeddata.es/)

## Reproduction

This section focuses on minimum quality guidelines for 2D imaging materials. While it is possible to go into considerable detail on quality standards, many organisations will lack the technical capacity to conform to, or
verify compliance, with such standards, rendering them moot. The aim is to identify 

### Specification

**Colour**
- Full colour materials MUST be captured in at least 24-bit colour (8-bit per colour, 16 Million colours), and SHOULD use the [Enumerated sRGB](https://webstore.iec.ch/en/publication/6169) colourspace profile 
  - Use of High Dynamic Range (HDR) or high bits-per-colour imaging, and wider GAMUT colour spaces is OPTIONAL, for research purposes hyperspectral imaging provides more accurate true colour information   
- Microfilm and other monochrome materials can OPTIONALLY be captured in 8-bit grayscale using the Enumerated greyscale colourspace profile.
- Full-colour images SHOULD aim for daylight white balance (5000-6000K colour temperature)
- Full-colour image series SHOULD include a colour calibration target such as [IT8](https://www.iso.org/standard/84133.html) or [ColorChecker](https://calibrite.com/) in at least one image
  - An image series it a set of images of an object taken at one time with the same lighting and camera settings 
  - These targets are aimed at print reproduction
- Images SHOULD be created using a lossless file format (see Preservation section below for more details)

**Resolution**
- Images MUST be a minimum of 4.5 megapixels. There is no maximum, although very large images can be composed of smaller images tiled or stitched together
  - Best practice images SHOULD be at least 16 megapixels  
- Material between 25cm and 50cm in the longest dimension in size MUST be captured at a minimum of 300 DPI relative to the original object, giving images between 4.5 and 17.5 megapixels. In document terms this corresponds to A3-A5 paper sizes.  
- Smaller objects MUST be imaged at an appropriately higher resolution to give a similar sized final image size, e.g.:
  - 6x4 inch photographs at a minimum of 600 DPI
  - 35mm transparencies at a minimum 4000 DPI
- For documents or other objects imaged on film, images MUST correspond to resolution equivalent to at least 300 DPI for the original objects (although limitations of the original image capture may mean that the effective resolution is rather lower)
- For larger objects, correspondingly, lower resolution imaging is permissible to capture a whole-object image.
  - Objects with higher levels of detail SHOULD be imaged at a resolution sufficient to capture the detail. The minimum feature size SHOULD correspond two or more pixels in the final image.
  - If fine detail is restricted to parts of an object, imaging the entire object at increased resolution is OPTIONAL 
- Flat objects MUST be in focus across the entire object
-   For 3D objects that cannot be captured entirely in-focus, multiple images SHOULD be captured (see below)   

**Composition**
- All items MUST include at least one full-colour or greyscale image of the complete object to enable visual identification. It MUST have the following characteristics: 
  - The image MUST have a sufficient clear border/margin to demonstrate to users that the entire item has been captured
  - The item MUST occupy at least 90% of the image in at least one direction. This allows for long-thin objects
  - The item MUST be captured against a neutral background that makes the edges of the item easily discernible
  - The image SHOULD have less than 1% distortion from rectilinear. Distortion correction may be used but it MUST NOT drop the image below the resolution standard.  
- The complete object image SHOULD include a ruler or other metric device to give an indication of size
- These composition requirements are relaxed for any additional images of an object 

**Additional Images***
- Items comprising multiple parts (e.g. pages in a book) SHOULD include at least one image of each significant part
  - These images SHOULD conform to the composition requirements for the whole object image    
- Items with fine details of importance SHOULD include close-up images of those details
- Large, detailed objects can require multiple images tiled together to provide an effective reproduction. In this case, there MUST be sufficient overlap between adjacent images (>10%) to allow images to be effectively stitched together programmatically
- For 2D imaging covering 3D objects, sufficient images MUST be captured to convey a reasonable impression of the entire object. Shots from different angles or with differing lighting cannot be easily stitched together and so need not overlap
- Additional images of the object may OPTIONALLY be included where they add useful information, *e.g.* picturing an object its wider context, or hyperspectral or x-ray imaging
  - Such images need not be compliant with the standards set out here   
- When additional forms of reproduction are employed, selection documentation MUST be provided to indicate why and how.    

### Guidelines

These specifications are based on the National Archives’ “[Guidance on techniques for digitising documents and other materials](https://cdn.nationalarchives.gov.uk/documents/information-management/digitisation-at-the-national-archives.pdf)” which provide a good balance of detail vs practicality. The  Guidance document not only defines quality standards but provides useful guidance for a complete digitisation workflow, including handling guidance, metadata, and code recipes to create conformant [JPEG 2000](https://www.iso.org/standard/87632.html) files and validate them.

While designed for archival rather than research purposes, the US [Federal Agencies Digital Guidelines Initiative (FADGI)](https://www.digitizationguidelines.gov/), provides a wide range useful guidelines. However, they can be over-prescriptive and thus need to be approached critically. 

For colour reproduction, [ISO 19264](https://www.iso.org/standard/79172.html) provides a process for analysing imaging systems while the [Metamorfoze](https://www.metamorfoze.nl/english/english) provides a detailed colour workflow for paper-based objects. However, both are based on print reproduction assumptions, and rely on the the analysis of areal colour calibration targets and thus do not address the effects on colour detail introduced into the imaging process by lens aberrations, diffraction and demosaicing algorithms. For precise colour information, hyperspectral imaging is recommended.  

## Preservation

The specification leverages existing digital preservation practice and certification rather than creating additional requirements.

### Specification

- Materials SHOULD be archived in a [CoreTrustSeal](https://www.coretrustseal.org/) certified repository or service.
- Digitised material SHOULD be archived in a format that is suitable for long-term preservation. For 2D imaged materials, lossless formats such as [TIFF](https://www.iso.org/standard/34342.html) or uncompressed JPEG2000 are acceptable.
- Metadata SHOULD be stored alongside image data in the native format used by the originating organisation.
- Archiving an additional version of the metadata formatted for compliance with N-RICH is OPTIONAL.

### Guidelines

The [Digital Preservation Handbook](https://www.dpconline.org/handbook) is a good introduction to digital preservation theory and practice.
File formats 

## Access

### Specification

**Packaging**
- Metadata, images and other digitised formats SHOULD be made available via API as detailed below (OAI-PMH for metadata and IIIF for images, 3D and time-based media)
- If this is not possible, the files must be made available as downloadable packages at a URL that can be accessed by the N-RICH infrastructure. Packages MUST conform to the following requirements:
  - Packages MUST be in ZIP format compliant with [ISO 21320-1:2015](https://www.iso.org/standard/60101.html)
  - Packages MUST contain a text manifest of the contents of the zip file, excluding the manifest itself. The name of the manifest file MUST be *manifest_yyyymmdd.txt* where *yyyymmdd* corresponds to the date of publication of the package.
  - The inventory MUST only contain lines of the following format: *path/filename.ext : description* where:
    - *path* identifies a folder in the package (which may be blank)
    - *filename.ext* identifies a file
    - *description* is a brief, one-line textual description of the file
    - each *path/filename.ext* MUST occur only once in the manifest
    - there MUST be an entry for every file in the package, except the manifest itself
  - Besides the manifest, a metadata package MUST only contain files that conform to the metadata requirements in this specification
  - Besides the manifest, an image package MUST only contain files that conform to the image requirements in this specification

**Documentation**
- N-RICH compliant documentation such as selection policies MUST use one of the following file formats (drawn from the [International Comparison of Recommended File Formats](https://openpreservation.org/resources/member-groups/international-comparison-of-recommended-file-formats/) that analyses file format recommendations for multiple international memory organisations):
  - PDF/A: Specifically, PDF/A-1 ([ISO 19005-1](https://www.iso.org/standard/38920.html)) or PDF/A-2 ([ISO 19005-2](https://www.iso.org/standard/50655.html))
  - EPUB/A [ISO 22424:2026](https://www.iso.org/standard/87780.html) 
  - [UTF-8 plaintext](https://www.w3schools.com/charsets/ref_html_utf8.asp)
  - [Markdown](https://www.markdownguide.org/)
  - [TeX](https://en.wikipedia.org/wiki/TeX)
- Documentation files MUST be made available at a URL that can be referenced in metadata records
 
**Metadata**
- Metadata (whether Dublin Core, EDM or LinkedArt) MUST be published using one of the following Linked-Data file formats:
  - [RDF-XML](https://www.w3.org/TR/rdf12-xml/)
  - [JSON-LD](https://json-ld.org/)
- Metadata SHOULD be available for harvest via [OAI-PMH](https://www.openarchives.org/pmh/)
  - If not, metadata files should be made available as a downloadable ZIP package at an organisational or collection level 
- Collection holders can OPTIONALLY harvest metadata back from the N-RICH Infrastructure via OAI-PMH to take advantage of enrichments made by researchers and other third parties, incorporating the additional information into their collection management or cataloguing systems.

**Images**
- Digitised images SHOULD be made available via an [International Image Interoperability Framework](https://iiif.io) V2.1+ image service at compliance level 1 or greater. IIIF services can operate over both JPEG2000 and TIFF images, so are compatible with preservation recommendations.
  - If the images are available via IIIF, digital assets MUST be described online by a IIIF V2.1+ Presentation API manifest
  - The URL to the IIIF manifest, if it exists, MUST be linked in the *references* element of the object metadata
- If digitised images exist and are not published via IIIF they MUST be made available as downloadable packages as detailed [above](#packaging)
  - Image packages MUST be created at the artefact level (N-RICH can then use the package contexts and text manifest to create a default IIIF delivery of the asset)
  - The URL to the image package, if it exists, MUST be linked in the *references* element of the object metadata   
- If HDR, high colour depth or wide gamut colourspace approaches are employed, 24-bit sRGB versions of the images SHOULD also be made available for easy rendering     

**Persistent Identifiers**    
- Metadata records for artefacts and digital assets, and the digital assets themselves, SHOULD be referenceable and accessible via persistent identifiers.
  - [ARK](https://arks.org/) or [DataCite DOI](https://datacite.org/) SHOULD be used since they have provision for resolver services that can handle movement of objects between providers.



# N-RICH Digitisation Capabilities - Overview<a name="top"></a>

## Objectives

N-RICH aims to create a national research infrastructure bringing together
digital (both digitised and born-digital) cultural heritage materials of all
kinds from a wide variety of collection holders. Some will have the in-house
infrastructure to make their materials available directly while others will
require varying levels of service provision in order to participate
meaningfully. This can be distilled down to several key objectives:

- Digital collections must be machine actionable and compute-ready

- Standards and guidelines must be widely adoptable by the majority of
collection holders

- Recommendations must target both researcher and public access use cases

- Recommendations must align with [UKRI Policy on Research Data](https://www.ukri.org/publications/uk-research-and-innovation-research-data-policy/ukri-research-data-policy/#section-responsibly-managing-and-sharing-data), in particular: 
  - [FAIR principles](https://www.go-fair.org/) require research data to be **Findable, Acessible, Interoperable** and **Reusable**.
  - [CARE Principles](https://www.gida-global.org/careprinciples) for Indigenous (and other culturally sensitive) materials requires consideration of **Collective Benefit, Authority to Control, Responsibility** and **Ethics**
  - A general principle of "as open as possible, and as closed as necessary"

## Scope

Bearing this in mind, it is not feasible for a cost-effective and scalable
infrastructure to meet all possible use cases. Therefore, the aim is to satisfy
the majority of common research and public engagement requirements and to
provide a “deep-dive" mechanism to reach collection specific data for
exceptions.

As a first step, these specifications are aimed primarily at materials that can 
be digitised by 2D scanning or imaging, such as manuscripts, maps, prints, 
drawings etc. Alongside the standards and guidelines themselves, the aim is 
to demonstrate a process which can be used to expand the recommendations to 
a broader range of cultural heritage materials in the longer term.

## Structure

These specifications are provided in three parts:

**Principles** Describes the difference between *standards* and *guidelines* and 
outlines the guiding principles used to design this specification. In particular,
it considers the drivers and disincentives to adoption and how these impact the 
final design.   

**Plain Language Specification** Provides a discursive, verbal description of the 
specification along with details about why certain design decisions were made.

**Formal Specification** A formal version of the specification using language 
compatible with W3C standards. It is aimed at developers implementing the specifications.

The specifications reference many existing standards and guidelines rather than 
defining anything new. They only describe in detail the qualifications that 
are needed by N-RICH.

## Further Development

Resource and time constraints mean that this specification cannot and does not 
cover the rich diversity of cultural heritage materials and metadata, focusing 
as it does on 2D imaging. However, the specifications have been drafted with 
these additional cases in mind and it is hoped that they will prove to be 
sufficiently flexible and extensible to accommodate them.

The [IIIF Presentation API V4.0](https://iiif.io/api/presentation/4.0/) adds 
support for a variety of 3D and time-based media (video and audio) formats so
the specification can support additional forms of digitisation. However, generally applicable 
standards and guidelines for digitising physical materials into these newer formats 
have not yet been established. There is scope to establish best practice leveraging 
work done at an organisational or collection level by N-RICH partners. 

[The Europeana Data Model (EDM)](https://europeana.atlassian.net/wiki/spaces/EF/pages/4128407553/Index+of+EDM+documentation) 
and [LinkedArt](https://linked.art/) have good support for event-based metadata that can be used to support 
performance-based and other intangible cultural heritage.

In the longer term, [the Coalition for Content Provenance and Authenticity](https://c2pa.org/) are developing standards that, if widely adopted, could largely automate the recording of media-based workflows and enable end-to-end provenance for some classes of digital materials.

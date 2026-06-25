# Ronja Extended Concept Mapping Notes

This second-pass draft uses a class-first strategy. The goal is not to force every YAML input into a data property, but to expose as many reusable concepts as possible for mapping and review.

## Modeling Strategy

- Domain concepts are modeled as classes: `Dataset`, `MRIData`, `HumanParticipant`, `PhantomSpecimen`, `ProcessingWorkflow`, `SoftwareTool`, `FrozenDataset`, `AccessCondition`, `ConsentStatus`, `CreativeCommonsLicense`, and so on.
- Relationships are modeled as object properties: `hasIdentifier`, `hasSubject`, `usesSoftwareTool`, `derivedFrom`, `hasAccessCondition`, `referencesDataset`.
- Literal values are kept to a small set of datatype properties: title, description, identifier value, date-time value, email address, version value.
- Original YAML fields are represented as `MetadataFieldConcept` subclasses. Each field concept keeps its `ronja:sourceYamlPath` and, where useful, a `ronja:semanticProperty` pointing to candidate external RDF properties.

This avoids the main problem in the first draft: treating field names such as `storage_and_archive`, `metadata_of_dokument`, or `consents` directly as data/object properties before the domain concepts were clear.

## New Concepts Added From Ronja / Enrico's Answer

| Theme | Added local classes | Main mapping targets |
|---|---|---|
| Subject/specimen scope | `Subject`, `Specimen`, `LivingSpecimen`, `HumanParticipant`, `HominidSpecimen`, `BrainSpecimen`, `PostMortemSpecimen`, `PhantomSpecimen`, `GelPhantom`, `PlasticSpherePhantom`, `TissueSample` | OBI, UBERON, NCBITaxon, Schema.org, DPV |
| Dataset discovery | `ResearchData`, `PrimaryData`, `RawData`, `MRIData`, `ImagingData`, `PsychologicalQuestionnaireData`, `SearchEngineIndexableRecord`, `ResearchDataDiscoveryInterface` | DCAT, Schema.org, PROV-O, IAO |
| NOMAD and storage | `NOMADPlatform`, `NOMADEntry`, `OASISInternalArea`, `OpenlyAccessibleArea`, `StorageSystem`, `OnlineStorage`, `OfflineArchive`, `DatabaseSystem`, `DataLink`, `DataDownload` | DCAT, Schema.org, PREMIS, PROV-O |
| Identifiers | `ProjectIdentifier`, `NOMADIdentifier`, `DOIIdentifier`, `ORCIDIdentifier`, `RORIdentifier`, `PubMedIdentifier`, `PuReIdentifier`, `InternalDatabaseIdentifier` | ADMS, DataCite, Dublin Core, Schema.org, BIBO |
| Processing workflows | `ProcessingWorkflow`, `ProcessingStep`, `DataTransformation`, `SoftwareTool`, `CustomSoftware`, `Script`, `CommandLineInput`, `OperatingSystem`, `SoftwareVersion`, `ProvenanceRecord` | PROV-O, Schema.org, CodeMeta |
| Publication workflows | `Publication`, `Paper`, `JournalArticle`, `Poster`, `Presentation`, `Report`, `PublicationMetadata`, `Citation`, `FrozenDataset`, `PublishedDataset`, `PublicationExport`, `FundingInformation`, `Grant` | Schema.org, FaBiO, CiTO, DataCite |
| Consent/access/license | `Consent`, `ConsentStatus`, `ConsentRecord`, `DataUsePermission`, `AccessCondition`, `InstituteOnlyAccess`, `WhitelistOnlyAccess`, `DoctorsOnlyAccess`, `EmbargoPeriod`, `CreativeCommonsLicense`, `CitationObligation` | DPV, DUO, ODRL, DCTERMS, Creative Commons, SPDX, OWL-Time |
| MRI/BIDS | `MRIScanner`, `AcquisitionMetadata`, `AcquisitionParameter`, `BIDSMetadata`, `DICOMMetadata`, `DefaultPreview`, `VolumePreview` | OBI, PROV-O, Schema.org, BIDS/DICOM as implementation profiles |

## Important Review Points

1. `Project.poject_proposal` and `publication.metadata_of_dokument` still preserve the original YAML typo in `ronja:sourceYamlPath`, while the ontology class names use corrected English.
2. `subject` is now intentionally broad. The useful subclasses are the domain answer's categories: living specimen, post mortem specimen, and phantom.
3. Consent and open access license are separated. Participant consent controls permitted use of participant data; Creative Commons/open access licenses control published outputs.
4. BIDS is modeled as a metadata/profile concept rather than as the only canonical model, because Enrico described it as heavily used but moving.
5. Institute-only access may be redundant if OASIS already separates internal and open areas, but it is retained as a candidate access condition for now.
6. `DoctorsOnlyAccess` and whitelist access should be reviewed with the institute data protection contact before being treated as controlled terms.

## Next Good Step

Have Ronja and Enrico annotate the local classes in `ronja.ontology.ttl` as one of:

- keep as class
- merge with another class
- make a controlled vocabulary value
- make an object property
- make a datatype property
- remove from scope

That should give us a cleaner third ontology draft without losing the domain vocabulary discovered from the YAML and the follow-up answer.

## External Vocabularies Referenced

- W3C PROV-O: https://www.w3.org/TR/prov-o/
- W3C DCAT 3: https://www.w3.org/TR/vocab-dcat-3/
- Dublin Core Terms: https://www.dublincore.org/specifications/dublin-core/dcmi-terms/
- Schema.org: https://schema.org/
- W3C Organization Ontology: https://www.w3.org/TR/vocab-org/
- W3C vCard RDF: https://www.w3.org/TR/vcard-rdf/
- OWL-Time: https://www.w3.org/TR/owl-time/
- W3C ODRL: https://www.w3.org/TR/odrl-model/
- W3C Data Privacy Vocabulary: https://w3c.github.io/dpv/
- GA4GH Data Use Ontology: https://www.ga4gh.org/product/data-use-ontology-duo/
- OBO Foundry ontologies including OBI, UBERON, NCBITaxon, and IAO: https://obofoundry.org/
- DataCite Metadata Schema: https://schema.datacite.org/
- SPAR ontologies including FaBiO and CiTO: https://www.sparontologies.net/
- Creative Commons Rights Expression Language: https://creativecommons.org/ns
- SPDX license vocabulary: https://spdx.org/rdf/terms/
- PREMIS ontology: https://id.loc.gov/ontologies/premis.html
- CodeMeta: https://codemeta.github.io/
- BIDS specification: https://bids-specification.readthedocs.io/

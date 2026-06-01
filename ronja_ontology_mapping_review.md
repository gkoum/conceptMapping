# Ronja Schema Ontology Mapping Draft

This is a first-pass review of `ronja.schema.archive.yaml` for turning the NOMAD schema into a small application ontology/profile and mapping its concepts to established vocabularies.

## Recommended Direction

Treat the Ronja schema as a local application ontology that reuses existing ontologies wherever possible. The local ontology should preserve Ronja-specific fields and documentation, while external mappings provide interoperability.

Use three mapping strengths:

- `owl:equivalentClass` / `owl:equivalentProperty`: only where the meaning is effectively identical.
- `rdfs:subClassOf` / `rdfs:subPropertyOf`: where Ronja specializes a broader external concept.
- `skos:closeMatch` / `skos:broadMatch`: where the field is related but not semantically identical.

## Core Ontology Shape

| Ronja section | Proposed class | Main external alignment | Notes |
|---|---|---|---|
| `Project` | `ronja:Project` | `schema:ResearchProject`, `prov:Plan` | Represents the scientific project context, not only administrative metadata. |
| `researcher` | `ronja:ResearcherRole` or `ronja:ProjectParticipation` | `prov:Agent`, `schema:Person`, `org:Membership` | The current field mixes person identity, contact, and role/responsibility. |
| `subject` | `ronja:Subject` | `prov:Agent` or domain-specific human participant/specimen class | Needs clarification: human participant, biological specimen, or both? |
| `data` | `ronja:Dataset` | `dcat:Dataset`, `schema:Dataset`, `prov:Entity` | Best alignment target for data discovery and FAIR metadata. |
| `data_lifecycle` | `ronja:DataLifecycleRecord` / `ronja:ProcessingActivity` | `prov:Activity`, `prov:Entity` | Processing workflows, scripts, source data, derived data, archival state. |
| `publication` | `ronja:Publication` | `schema:CreativeWork`, `schema:ScholarlyArticle`, `fabio:Expression` | Should support papers, posters, reports, presentations, and DOI metadata. |

## Candidate External Vocabularies

| Vocabulary | Best use in Ronja schema |
|---|---|
| Dublin Core Terms (`dcterms`) | Generic metadata: title, description, identifier, type, created date, references, access rights, bibliographic citation. |
| DCAT | Dataset-level metadata, dataset relationships, distributions, access services, catalog/discovery use. |
| PROV-O | Data lifecycle/provenance: activities, generated datasets, source datasets, software/scripts as entities or agents. |
| DataCite Metadata Schema | DOI-oriented dataset/publication metadata: creators, identifiers, related identifiers, funding references, resource type. |
| Schema.org | Broad web/interoperability classes: `ResearchProject`, `Dataset`, `Person`, `CreativeWork`, `ScholarlyArticle`, `Grant`. |
| W3C ORG | Researcher/project roles, organizational memberships, responsibilities. |
| W3C vCard | Contact details for researchers or responsible contacts. |
| OWL-Time | Acquisition timestamp, contract end date, embargo periods, archival intervals. |
| DPV / DUO | Consent, access limitations, personal/sensitive data use restrictions. DUO is stronger for biomedical data-use permissions; DPV is stronger for privacy/legal processing context. |
| BIDS / DICOM / NIDM | MRI/neuroimaging-specific acquisition metadata and processing provenance. BIDS is likely most practical if MRI data are in scope. |
| FaBiO / CiTO / SPAR | Bibliographic/publication modeling and typed citation/reference relationships. |

## Field-Level Mapping Candidates

| YAML path | Candidate mapping | Mapping strength | Comment |
|---|---|---|---|
| `Project.title` | `dcterms:title`, `schema:name` | close/exact | Straightforward project title. |
| `Project.description` | `dcterms:description`, `schema:description` | exact | General project description. |
| `Project.project_ID` | `dcterms:identifier`, `schema:identifier` | exact | Internal institutional project identifier. |
| `Project.poject_proposal` | `prov:Plan`, `schema:CreativeWork`, `dcterms:hasPart` | broad | Typo in field name should be corrected to `project_proposal`. Better modeled as a linked document. |
| `Project.consents` | `dpv:Consent`, `dpv:ConsentRecord`, `duo:DataUsePermission` | close | Avoid storing signed forms; store status, scope, and reference/contact. |
| `Project.ethics_approval` | `schema:Review`, `dpv:CertificationSeal` or local `ronja:EthicsApproval` | broad | No single universal fit; likely needs a local class with committee, approval id, date, scope. |
| `Project.required_attributes` | `dcterms:requires`, `schema:variableMeasured` | close | The content is really a list of required participant/specimen variables. |
| `Project.notes_wikipages` | `schema:CreativeWork`, `dcterms:relation`, `prov:hadPrimarySource` | close | Wiki pages are related documentation entities. |
| `researcher.researcher` | `schema:Person`, `prov:Agent`, `dcterms:contributor`, `schema:contributor` | close | Split into person identity and role/responsibility if possible. |
| `researcher.contact` | `vcard:hasEmail`, `schema:email`, `schema:contactPoint` | close | Prefer structured contact point over free text. |
| `researcher.time_until_leaving` | `time:Interval`, `time:hasEnd`, `schema:endDate` | close | Contract duration/end date should be date/interval typed. |
| `subject.subject` | `schema:Person`, `prov:Agent`, `obo:OBI_0000097` participant | tentative | Needs clarification; description is currently `???`. |
| `subject.consent_status` | `dpv:ConsentStatus`, `duo:DataUseModifier`, `duo:DataUsePermission` | close | Good candidate for controlled vocabulary. |
| `data.time_stamp` | `dcterms:created`, `prov:generatedAtTime`, `schema:dateCreated` | exact/close | Use dateTime rather than string. |
| `data.other_keys` | `dcterms:identifier`, `schema:identifier`, `adms:Identifier` | close | Could become repeatable identifier objects. |
| `data.automatically_generated_metadata` | `dcterms:conformsTo`, `prov:wasGeneratedBy`, BIDS/DICOM metadata | close | For MRI, align to BIDS/DICOM acquisition metadata instead of one text blob. |
| `data.attributes_of_specimen` | `schema:variableMeasured`, OBI/NCIT/BIDS participant variables | close | Split into structured attributes where possible. |
| `data.referencing_the_project` | `dcterms:isPartOf`, `schema:isPartOf`, `prov:wasAttributedTo` | close | Better as an object property from dataset to project. |
| `data_lifecycle.processing_information` | `prov:Activity`, `prov:used`, `prov:generated`, `schema:softwareRequirements` | close | Central candidate for PROV-O modeling. |
| `data_lifecycle.processing_on_wikipage` | `prov:wasInformedBy`, `dcterms:relation`, `schema:subjectOf` | close | Documentation about processing activity. |
| `data_lifecycle.processing_datasets` | `prov:used`, `prov:wasDerivedFrom`, `dcterms:source` | exact/close | Source, intermediate, and derived datasets should be typed relationships. |
| `data_lifecycle.storage_and_archive` | `dcterms:accessRights`, `dcterms:provenance`, `premis:Storage`, `schema:archivedAt` | broad | Archival policy and access mechanism may need a local class. |
| `data_lifecycle.default_preview` | `schema:thumbnail`, `schema:image`, `foaf:depiction` | close | Model preview as image/media resource or URL. |
| `publication.document` | `schema:CreativeWork`, `schema:ScholarlyArticle`, `fabio:Expression` | close | Document reference should be an object link where possible. |
| `publication.document_type` | `dcterms:type`, `schema:genre`, `fabio:*` publication subclasses | close | Use controlled values: article, poster, presentation, report. |
| `publication.metadata_of_dokument` | DataCite metadata, `dcterms:bibliographicCitation`, `schema:citation` | close | Typo should be corrected to `metadata_of_document`. |
| `publication.references_to_data` | `dcterms:references`, `schema:citation`, DataCite relatedIdentifier | exact/close | Publication to dataset relationship. |
| `publication.frozen_published_dataset` | DataCite DOI, `prov:Entity`, `dcterms:identifier`, `schema:version` | close | Represents immutable DOI-bearing publication dataset. |
| `publication.methods_applied` | `prov:wasGeneratedBy`, `prov:used`, `schema:softwareRequirements`, `schema:softwareVersion` | close | Should be derived from processing provenance. |
| `publication.access_limitations` | `dcterms:accessRights`, `schema:conditionsOfAccess`, DPV/DUO | close | Candidate for controlled terms plus free-text note. |
| `publication.funding` | `schema:funding`, `schema:funder`, DataCite FundingReference | close | Should support funder ID, award number, award title, award URI. |

## Structural Changes Worth Discussing

1. Convert many `str` fields into typed or repeatable structured entries.
2. Replace free-text links with object references where NOMAD supports them.
3. Separate identities from roles: researcher person, contact point, project role, responsibility, contract interval.
4. Separate consent record metadata from actual signed consent documents.
5. Make processing provenance explicit: source dataset -> processing activity -> derived dataset.
6. Decide whether MRI/neuroimaging support is core. If yes, align acquisition metadata with BIDS/DICOM/NIDM rather than inventing generic fields.

## Minimal First Ontology

The first implementation can stay small:

- Define Ronja classes for the six sections.
- Preserve every YAML field as a Ronja property with `rdfs:comment`.
- Add external mappings as annotations, not hard equivalences, until Ronja and Enrico validate meanings.
- Add object properties for the main lifecycle graph:
  - project has participant/researcher role
  - project has dataset
  - dataset was generated by processing/acquisition activity
  - processing activity used source dataset/software/script
  - publication references dataset
  - frozen dataset is version/derivation of processed dataset

## Review Questions for Ronja / Enrico

1. Is `subject` always a human participant, or can it also be a biological specimen/sample?
2. Should the project proposal be stored as text, a document link, or a controlled project-plan entity?
3. Which identifiers are expected: internal project ID, NOMAD entry ID, DOI, ORCID, ROR, PubMed ID, PuRe ID?
4. Is the goal data discovery, compliance/auditability, provenance reconstruction, publication metadata export, or all of these?
5. For MRI metadata, is BIDS already used or planned?
6. What access/consent categories are actually needed: internal, institute-only, MPS-wide, public, embargoed, no reuse, disease-specific use, non-commercial use, etc.?

## Suggested Meeting Agenda

1. Walk through the six lifecycle entities and agree on what each section represents.
2. Mark each field as identity, description, relationship, provenance, access/consent, or publication metadata.
3. Choose the baseline vocabulary set: likely Dublin Core + DCAT + PROV-O + Schema.org + DataCite, then DPV/DUO and BIDS if needed.
4. Decide which fields should remain free text and which should become controlled/structured.
5. Produce a small Turtle/OWL ontology plus a mapping table for validation.

## Sources Checked

- W3C PROV-O: https://www.w3.org/TR/prov-o/
- W3C DCAT v3: https://www.w3.org/TR/vocab-dcat-3/
- DCMI Metadata Terms: https://www.dublincore.org/specifications/dublin-core/dcmi-terms/
- DataCite Metadata Schema: https://schema.datacite.org/
- Schema.org ResearchProject/Dataset: https://schema.org/ResearchProject and https://schema.org/Dataset
- W3C Organization Ontology: https://www.w3.org/TR/vocab-org/
- W3C vCard Ontology: https://www.w3.org/TR/vcard-rdf/
- W3C OWL-Time: https://www.w3.org/TR/owl-time/
- GA4GH Data Use Ontology: https://www.ga4gh.org/product/data-use-ontology-duo/
- W3C Data Privacy Vocabulary: https://w3c.github.io/dpv/
- BIDS schema: https://bids-specification.readthedocs.io/en/stable/schema/
- SPAR/FaBiO/CiTO: https://www.sparontologies.net/ontologies

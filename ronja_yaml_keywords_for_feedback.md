# Ronja YAML Keyword Inventory For Feedback

This file lists the keywords from `ronja.schema.archive.yaml` without deciding whether they should become classes, object properties, data properties, controlled vocabularies, or annotations.

Use the `Feedback / intended modeling` line to note how each concept should be handled in the next ontology iteration.

## Top-Level

### `definitions`

Current role in YAML: top-level schema container.

Feedback / intended modeling:

### `name`

Current value: `RonjaTest`

Feedback / intended modeling:

### `sections`

Current role in YAML: container for schema sections.

Feedback / intended modeling:

### `base_sections`

Current value in all sections: `nomad.datamodel.data.EntryData`

Feedback / intended modeling:

### `quantities`

Current role in YAML: container for fields inside each section.

Feedback / intended modeling:

### `type`

Current value in all quantities: `str`

Feedback / intended modeling:

### `description`

Current role in YAML: human-readable explanation of a field.

Feedback / intended modeling:

### `m_annotations`

Current role in YAML: NOMAD annotation metadata.

Feedback / intended modeling:

### `eln`

Current role in YAML: ELN-specific annotation container.

Feedback / intended modeling:

### `component`

Current value in all quantities: `StringEditQuantity`

Feedback / intended modeling:

## Section Keywords

### `Project`

Description inferred from fields: project-level information, including title, description, internal ID, proposal, consent, ethics approval, required attributes, and wiki notes.

Feedback / intended modeling:

### `researcher`

Description inferred from fields: researchers involved in the project, contact information, and contract/end-date information.

Feedback / intended modeling:

### `subject`

Description inferred from fields: subject and consent status. The field description for `subject.subject` is currently `???`.

Feedback / intended modeling:

### `data`

Description inferred from fields: dataset timestamp, identifiers, automatically generated metadata, specimen/subject attributes, and project references.

Feedback / intended modeling:

### `data_lifecycle`

Description inferred from fields: processing workflow, processing documentation, processing datasets, storage/archive, and default preview.

Feedback / intended modeling:

### `publication`

Description inferred from fields: publication/document metadata, data references, frozen published dataset, methods, access limitations, and funding.

Feedback / intended modeling:

## `Project` Quantity Keywords

### `Project.title`

YAML type: `str`

Description: Records the title of the project. This title does not necessarily correspond to the title of an associated publication.

Feedback / intended modeling:

### `Project.description`

YAML type: `str`

Description: Provides an overview of the project's scientific background, objectives, and scope.

Feedback / intended modeling:

### `Project.project_ID`

YAML type: `str`

Description: Contains the unique project identifier assigned internally by the institute during project registration.

Feedback / intended modeling:

### `Project.poject_proposal`

YAML type: `str`

Description: Contains the original project proposal outlining the research objectives, hypotheses, and planned methodology.

Note: The YAML key appears to contain a typo: `poject_proposal`.

Feedback / intended modeling:

### `Project.consents`

YAML type: `str`

Description: Describes the participant consent related to the collection, processing, and storage of personal and sensitive data for scientific purposes. Signed consent forms are stored separately and are not accessible through the system due to data protection regulations. For further information or access requests, please contact [contact information / email].?

Feedback / intended modeling:

### `Project.ethics_approval`

YAML type: `str`

Description: Documents information on the ethics approval for the study, including the acceptance or approval issued by the responsible ethics committee.

Feedback / intended modeling:

### `Project.required_attributes`

YAML type: `str`

Description: Lists the participant characteristics considered relevant for study interpretation and analysis and therefore recorded during data acquisition, for example age, sex/gender, and handedness.

Feedback / intended modeling:

### `Project.notes_wikipages`

YAML type: `str`

Description: References wiki pages associated with the project, including informal notes, ideas, and ongoing documentation created throughout the project lifecycle. Pages may predate the formal project registration and are linked through the project ID. All pages are timestamped. Some pages may not be accessible due to internal access restrictions.

Feedback / intended modeling:

## `researcher` Quantity Keywords

### `researcher.researcher`

YAML type: `str`

Description: Contains information about researchers involved in the project, such as names and associated roles or responsibilities.

Feedback / intended modeling:

### `researcher.contact`

YAML type: `str`

Description: Contains contact information for the responsible researchers associated with the project. Institutional MPG email addresses may remain active for up to three months after the end of a researchers contract. Whenever possible, long-term contact information or forwarding addresses are provided to support future communication.

Feedback / intended modeling:

### `researcher.time_until_leaving`

YAML type: `str`

Description: Records the duration and end date of the researchers contract associated with the project.

Feedback / intended modeling:

## `subject` Quantity Keywords

### `subject.subject`

YAML type: `str`

Description: ???

Feedback / intended modeling:

### `subject.consent_status`

YAML type: `str`

Description: Documents the general consent framework for the use of participant data, for example internal research, publication, or future studies. Individual signed consent records are stored separately due to data protection regulations and are not accessible through the system. Any data reuse must be verified against the original participant consents by the responsible institute. For further information or reuse requests, please contact [contact information / email].

Feedback / intended modeling:

## `data` Quantity Keywords

### `data.time_stamp`

YAML type: `str`

Description: Records the date and time associated with the creation or acquisition of the dataset. In the case of MRI data, this information is generated automatically during data acquisition, whereas for other experiments it may be entered manually. The timestamp is commonly used to uniquely identify projects or datasets.

Feedback / intended modeling:

### `data.other_keys`

YAML type: `str`

Description: Lists additional identifiers associated with the dataset or project beyond the primary key. As identifier schemes may differ substantially across projects and experimental workflows, this field supports flexible usage.

Feedback / intended modeling:

### `data.automatically_generated_metadata`

YAML type: `str`

Description: Documents metadata automatically recorded by the MRI scanner during data acquisition, including acquisition parameters and system configuration. Automated recording minimizes errors introduced through manual documentation and thereby supports consistency, reliability, and traceability.

Feedback / intended modeling:

### `data.attributes_of_specimen`

YAML type: `str`

Description: Documents the specific characteristics and recorded attribute values of the individual subject or specimen as collected during the study. Depending on the study design, this may include demographic information, physiological characteristics, clinical observations, behavioral measures, or other experimental variables relevant for data interpretation, analysis, and reproducibility.

Feedback / intended modeling:

### `data.referencing_the_project`

YAML type: `str`

Description: Documents links between this dataset and associated project entries, typically through project identifiers or other unique keys. Within NOMAD, these identifiers may be automatically interpreted to generate cross-references between related records. This referencing system supports consistency, traceability, navigation between related datasets and project records, and the creation of interconnected metadata structures.

Feedback / intended modeling:

## `data_lifecycle` Quantity Keywords

### `data_lifecycle.processing_information`

YAML type: `str`

Description: Documents the data generation and processing workflow, including scripts, software, command-line inputs, and source data where available. While automated provenance tracking is supported whenever possible, research workflows may involve custom-developed tools and experimental analysis procedures requiring flexible or manual documentation approaches.

Feedback / intended modeling:

### `data_lifecycle.processing_on_wikipage`

YAML type: `str`

Description: References wiki pages containing additional information on data generation and processing workflows. These pages may include informal notes, experimental processing details, or evolving analysis documentation created during the course of the project. To enable automatic assignment within NOMAD, wiki entries must contain the associated project identifier and be tagged accordingly, for example data processing or information processing. Some pages may be subject to access restrictions if stored within personal user spaces, although broad accessibility is encouraged to support long-term reuse and scientific traceability. For restricted or inaccessible wiki entries, further information or access requests should be directed to the responsible researchers associated with the project.

Feedback / intended modeling:

### `data_lifecycle.processing_datasets`

YAML type: `str`

Description: Documents datasets associated with the described processing and generation workflows, including source data, intermediate processing outputs, and derived datasets.

Feedback / intended modeling:

### `data_lifecycle.storage_and_archive`

YAML type: `str`

Description: Provides information on storage systems, archival procedures, and long-term preservation of the dataset. MRI data are typically retained in online storage for four years and subsequently transferred to a secure offline archive environment. Since archived data are not directly accessible online, retrieval requests must be coordinated through the responsible institute personnel. Identifying information such as associated researchers and acquisition dates supports efficient archive retrieval. For further information or archive access requests, please contact [contact information / email].

Feedback / intended modeling:

### `data_lifecycle.default_preview`

YAML type: `str`

Description: Defines the default visual representation of the dataset, such as thumbnails, figures, charts, images, or 3D volume previews. MRI-related previews are typically rendered as performance-optimized thumbnails and retrieved through external MRI database links.

Feedback / intended modeling:

## `publication` Quantity Keywords

### `publication.document`

YAML type: `str`

Description: Provides references to publications related to the project or dataset, including scientific background, analysis context, and citation information. References may include links to external publisher resources, institutional repositories such as PuRe, or related records within NOMAD.

Feedback / intended modeling:

### `publication.document_type`

YAML type: `str`

Description: Classifies the referenced document according to its publication or dissemination format, such as paper, poster, presentation, report, or other scientific communication type.

Feedback / intended modeling:

### `publication.metadata_of_dokument`

YAML type: `str`

Description: Provides standard bibliographic metadata for the referenced document, including author(s), publication year, journal or publication venue, publisher, DOI, and other relevant details, enabling proper citation and persistent identification.

Note: The YAML key appears to contain a typo: `metadata_of_dokument`.

Feedback / intended modeling:

### `publication.references_to_data`

YAML type: `str`

Description: Documents the datasets that directly contributed to the results presented in the publication. This may include cleaned or processed datasets, curated subsets, or supplementary materials prepared for publication.

Feedback / intended modeling:

### `publication.frozen_published_dataset`

YAML type: `str`

Description: Provides the final, frozen, read-only version of the dataset used for publication and assigns a DOI for persistent identification, enabling permanent referencing and long-term accessibility.

Feedback / intended modeling:

### `publication.methods_applied`

YAML type: `str`

Description: Provides details on the methods used, including software, programs, protocols, operating systems, and version information. The content of this field is automatically generated from the processing information entry, if available.

Feedback / intended modeling:

### `publication.access_limitations`

YAML type: `str`

Description: Contains information on access conditions and limitations for the publication, the dataset, and associated supplementary material, including the permitted scope of access, for example institute-only, MPS-wide, or public, ethical or legal constraints, embargo periods, and the procedures or contacts required to request access.

Feedback / intended modeling:

### `publication.funding`

YAML type: `str`

Description: Provides information on financial support underlying the project and its publication outputs. This may include project funding sources, grants, funding agencies, grant numbers, and other financial acknowledgements that provide context for the research.

Feedback / intended modeling:

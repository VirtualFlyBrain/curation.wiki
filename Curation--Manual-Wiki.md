# VFB curation manual wiki 

- a home for VFB curation guidelines and SOPs.

## Repository Overview:

```
/records
   relations_spec.yaml  # Specification of relations that are legal to use in curation
   new_datasets/
      ds_spec.yaml
      working/    # Records here are checked for syntax only
      to_submit/  # Records here run through the full set of checks, 
                    including loading into test DB. A Jenkins job is used 
                    to load passing records from here into the KB.
   new_images/
      common_fields_spec.yaml # Specification of fields that may be used in all new_image curation
      anat_spec.yaml # Specification of fields for new anatomy image curation
      split_spec.yaml # Specification of fields for new split image curation
      ep_spec.yaml # Specification of fields for new expression pattern image curation
      working/ 
      to_submit/ 
   new_metadata/
      common_fields_spec.yaml
      newmeta_spec.yaml
      working/
      to_submit/
   archive/    # Archive submitted records here

```

## Pipeline tracking and reporting:

We run a number of pipelines from external datasources.  We track progress of curation through these pipelines via reports generated nightly on [VFB_reporting_results](https://github.com/VirtualFlyBrain/VFB_reporting_results).  See accompanying README.md for details of file contents.

## Release cycle:

Curation and images are staged for public release on our staging servers, following *ad hoc*^ runs of the VFB pipeline.  Following pipeline runs, new content should be searchable, queryable and browsable on v2a.virtualflybrain.org.

^ This may move to a regular cycle in the near future.

## Curation file and ticket/card naming convention

Curation progress is tracked via the [DataSet staging board](https://github.com/orgs/VirtualFlyBrain/projects/6).

**Curation files are named:** {Type}_{DataSetName}_YYMMDD e.g. Anat_Berck2016_191015. 
 - The type prefix is needed as this is used by the parser to determine how to process.  
 - DataSetName is required in order to attach curation to the correct dataset.  There must be a matching YAML file with general specification for images in the dataset.  
 - YYMMDD is needed as there may be > 1 curation record per dataset.

**Types:**
  * Expression pattern (ep): Used to load new (single driver) expression pattern images.
  * Split (split): Used to load new split expression pattern images.;
  * Anatomy (anat): Used to load new anatomical images (e.g. a neuron o  
  * New Metadata (nm):  Used to extend annotation on existing images.

Curation cards/tickets on the board follow a similar naming convention:

| Card/ticket Name | Example | Description | Project board SOP |
| --- | --- | --- | --- |
| DS: {Source} {DataSetName} | DS: L1EM Berck2016|  DataSet Epic | In DataSets column until subtasks complete |
| Images: {Source} {DataSetName} | Images: L1EM Berck2016  | Image loading task for DataSet | Move through sprint columns |
| Curation: {Source} {curation filename} | Curation: L1EM Berck2016_191015 | Curation task for DataSet. | Move through sprint columns |
| Anatomy: {Source} {DataSetName}  | Anatomy: L1EM Berck2016 |  Ontology task for DataSet | Card with link to FBbt ticket. Move through sprint columns |
| Features: {Source} {DataSetName}  | Features: FlyLight Ito2015 |  Feature curation task for DataSet | Move through sprint columns |

Sources here are large-scale projects/data providers: FlyLight; FlyCircuit; L1EM; FAFB; FlyEM...

## DataSet naming convention:

* short_form = surname of first author + year e.g. Berck2016.  Where  this  would => multiple datasets with the same name, extend with a single lower-case letter a, b, c etc as need.
* DataSet label = a longer name that is descriptive of DataSet contents.  Guidelines and examples

## Curation record overview:

Warning - this is an overview and may be out of date.  For the latest spec please see YAML spec files (linked below).

Curation files are plain TSV or YAML files.  Ontology terms and FlyBase features are all specified by name.  Where fields take multiple entries, these are separated by a '|'.  VFB individuals (the structures depicted in images) are specified by internal VFB ID or external DB ID. DataSets are referred by their short_form (e.g. Berck2016)

Some fields may optionally be specified in a YAML (.yaml) file. These are then applied to all rows in TSV (.tsv) file with the same name (ignoring extensions).

### DataSet curation

[YAML spec](https://github.com/VirtualFlyBrain/curation/blob/master/records/new_datasets/ds_spec.yaml); [Example - tba]())

### Image curation

#### Curation files for common fields

Some fields are common to all images in a dataset, so specifying them individually for all rows in a data file would be inefficient.  We specify these in simple YAML files.

e.g.

```yaml
dataset: Berck2016
template: L1EM
imaging_type: TEM
curators: [CP, DOS, RC]  # Need convention for this - all are converted to orcids in DB
```

#### Curation record types for adding new images:

 ([common_fields.yaml](https://github.com/VirtualFlyBrain/curation/blob/master/records/new_images/common_fields_spec.yaml)):


- Expression pattern ([YAML spec](https://github.com/VirtualFlyBrain/curation/blob/master/records/new_images/ep_spec.yaml); [Example - TBA]()): Specify a driver using a FlyBase feature name. Submission of this curation record will create the expression pattern node if it does not already exist.
- Split ([YAML spec](https://github.com/VirtualFlyBrain/curation/blob/master/records/new_images/split_spec.yaml); [Example - TBA]()): Specify AD and DBD using FlyBase feature names.  Submission of this curation record will create the appropriate split expression pattern node if it does not already exist.
- Anatomy ([YAML spec](https://github.com/VirtualFlyBrain/curation/blob/master/records/new_images/anat_spec.yaml); [Example](https://github.com/VirtualFlyBrain/curation/blob/master/src/vfb/curation/test/resources/records/new_images/working/anat_Shih2015_191010.tsv)): Specify Classification (IS_A) and reasons for classification; Optionally specify a driver.

### Curation record types for extending annotation on existing images:

NewMetadata ([YAML spec](https://github.com/VirtualFlyBrain/curation/blob/master/records/new_metadata/newmeta_spec.yaml); [Example](https://github.com/VirtualFlyBrain/curation/blob/master/src/vfb/curation/test/resources/records/new_metadata/to_submit/newmeta_Jovanovic2016_191106.tsv)): 

Add new metadata by specifying relationships:  subject, object, relation & optional comment/pub with evidence for relationship.  subject may be referred to by VFB id, or using some external ID.  Relation and object are referred to by name.  Relation must be one specified in [relations_spec.yaml](https://github.com/VirtualFlyBrain/curation/blob/master/records/relations_spec.yaml).

- subject_external_db: VFB DataBase ID for external DB
- subject_external_id: External ID for subject in database referred to 
- subject_id: VFB ID of subject
- subject_name: Optionally provide subject name for cross-check
- The relation must be one of a standard set agreed for curation.  See [Relations-guide](https://github.com/VirtualFlyBrain/curation/wiki/Relations-guide)
- The Object must be the name of an ontology term (typically FBbt - see [relation documentation]((https://github.com/VirtualFlyBrain/curation/wiki/Relations-guide))) or a FlyBase feature.

### Image (depicted entity) naming convention

TBA.  

Some notes: 
 - Preserving original names of entities is essential.
 - Sometimes there are no clear original names at the individual level - only for classes.  In these cases we need to make the names unique, consistent and informative.  The simplest way to do this is to name for type + dataset + some number if needed for uniqueness. 






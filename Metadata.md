## Introduction to Metadata

Drupal fields support authoring of any descriptive metadata required for objects and collections and the integration of controlled vocabularies via Drupal’s native taxonomy system. Like the rest of the Islandora community, we will focus on representing MODS in the system. However, it is worth noting that metadata export into .csv is supported via Drupal views. This means that all descriptive metadata from the system can be manipulated into custom export formats into any metadata schema. 

https://www.drupal.org/project/linked_data_field 

## Batch Ingest and Update - Islandora Workbench & Drupal VBO

The Islandora Workbench module provides a method for batch ingesting, and batch updating, of metadata and Islandora data. 

https://github.com/Natkeeran/islandora_workbench/tree/islandora_lite

Batch Ingest and Update - Drupal Views Bulk Operations
Assess what Views Bulk Operations will do

## Linked Data

Drupal support entity relationships, and Islandora utilizes these relationships to empower users to link content together and define relationships. Controlled Access Terms - use of external authorities linked to local authorities. Each Controlled Access Term has a URI that can be fielded and matched to external authority URIs, and additional fields can be authored to enrich the local content around authorities. This data can then be indexed as linked data into a Blazegraph triplestore and be made available for querying and other functions.

Ontologies for fields are configured using YAML files 

## Multilingual Metadata

## Metadata Export

https://www.drupal.org/project/xmlfeedviews 


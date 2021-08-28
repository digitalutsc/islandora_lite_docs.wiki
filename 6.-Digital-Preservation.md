## About Identifiers in Islandora Lite

In addition to NIDs (Node IDs) and Taxonomy Term IDs, each entity in Drupal has a UUID that is assigned by the system. We are adopting the principle of preferring the UUID for basic system functions and things like serialization of content. We believe that this UUID can then be used to map other IDs of importance to us, such as ARK. We are also looking at the pre-existing Drupal modules that allow for aliasing node paths using system assigned UUID, as well as complimentary metadata we map to the UUID, such as ARK. Modules/features we feel might be of use include:

https://www.drupal.org/project/uuid_extra 
https://www.drupal.org/project/find_uuid  

## Technical Metadata - FITS

Any media entity in Drupal nodes can have multiple files. For any file in a Drupal media entity, we can present FITS-derived technical information in JSON format. 
On each file entity there is one JSON field, and default text fields extracted from the JSON using Jmespath. A site administrator can define new fields for extraction/indexing from the source JSON field, using Jmespath. This will be described in the help text.

We currently assume that users have JSON content, created using the built-in PHP function for XML to JSON, and that JSON will be imported using Workbench. The migration case is our priority.

Still to determine: We need to make sure we are generating checksums before ingest, and then check checksums after they are ingested (checksum checker or ingest workflow).

## Checksum Checking

RipRap using Drupal fields, generating exportable report for items that pass and fail and comparing against the imported checksum (in FITS)

## Auditing Object History

Drupal's versioning system in views

## OCFL Export

[OCF specification](https://ocfl.io/0.9/spec/)

### Plugins for Baggit

AddMediaJson_IslandoraLite - gets the json representation of each media related to the node
AddMediaJsonLD_IslandoraLite - gets the jsonld representation of each media related to the node
AddFile_IslandoraLite - gets the actual file
AddFileJson_IslandoraLite - gets the json representation of each file associated with media
AddFileJsonLD_IslandoraLite - gets the jsonld representation of each file associated with media

Bags are named using a combination of a user-defined namespace (usually corresponding to the site from which the bag was derived) the UUID for the node, and the Node ID. This pattern of readable_systemID_UUID is used as the convention for naming throughout the directories of the bag. 

OCFL objects are validated using the python validator https://github.com/zimeon/ocfl-py and then stored in a user-defined location that includes a copy of the OCFL specification. Thus, exported bags contain all the data and metadata from Islandora_Lite and supports the rebuilding of the repository from the data represented in the directory. 

## Restoring/Roundtripping OCFL objects in Drupal

Currently: Break apart and reingest using Islandora workbench

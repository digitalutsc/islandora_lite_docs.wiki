[Notes on Installation](https://docs.google.com/document/d/1pD-FL8ifQWAdhXVtGeAXn4sMNMWPOf9OnV9UX7ws0KQ/edit)

## How to Install

1. Vagrant up the playbook
https://github.com/digitalutsc/islandora-playbook/tree/islandora_lite

2. Add required mime types and extensions

3. Add the following mime types to Document file types

`text/csv`
`text/vtt`

4. Add the following mime types to Image file types

`image/tiff`
`image/tif`
`image/jp2`

5. Add the csv and vtt file extensions to Document field
6. Add the tif, tiff, and jp2 file extensions to Image field 
7. Import taxonomy values
8. Import resource types, and islandora models by going to here: http://localhost:8000/admin/config/development/csv-importer
9. Adjust the width of the openseadragon viewer
(/var/www/html/drupal/web/modules/contrib/openseadragon/css/openseadragon.css)

`.field--name-field-media-image {`
`border: 1px solid green;`
`width: 100%;`
`}`

10. Install FFmpeg and configure media-thumbnails-video-settings

`sudo apt-get install ffmpeg`

http://localhost:8000/admin/config/media/media-thumbnails-video-settings

11. Enable Pdf for Imagemagick

`sudo apt-get install ghostscript`
`sudo pico /etc/ImageMagick-6/policy.xml`

12. Uncomment

`<policy domain="module" rights="read | write" pattern="{PS,PDF,XPS}" />`
`Comment`
`<!-- <policy domain="coder" rights="none" pattern="PDF" /> -->`

`sudo systemctl restart php7.4-fpm.service`

13. Advanced queue Runner: There is an additional step required to setup the advance queue runner:

`sudo nano /var/www/html/drupal/vendor/drush/drush/drush.php`

Comment out 

`$environment = new Environment(Path::getHomeDirectory(), $cwd, $autoloadFile);`

Replace with 

`$environment = new Environment("/var/www/html/drupal", $cwd, $autoloadFile); `

14. Advanced Queue: http://localhost:8000/admin/structure/views/view/advancedqueue_jobs/edit/page_1

Select Advanced queue: Message (Message) > Rewrite Results> Select Override the output of this field with custom text and Paste : <pre>{{ message }}</pre>

15. Configure FITS: Add a Fits queue - http://localhost:8000/admin/config/system/queues 

http://localhost:8000/admin/config/system/fits 

http://localhost:8080/fits/examine 

16. Configure Triplestore: Add a Triplestore queue - http://localhost:8000/admin/config/system/queues 

http://localhost:8000/admin/config/triplestore_indexer/configuration 

17. RipRap

https://github.com/digitalutsc/islandora_riprap/blob/IslandoraRiprapFiles/docs/dsu_islandora_riprap.md

18. Bagger

https://github.com/digitalutsc/islandora_bagger/tree/IslandoraLiteBagger

19. Configure Advance Queue Runner

http://localhost:8000/admin/config/advancedqueue/runner
/var/www/html/drupal/vendor/drush/drush/drush

20. View Mode display: Move the view mode selection field to systems tab:

http://localhost:8000/admin/structure/types/manage/islandora_object/form-display

21. Install Islandora Workbench Integration module

Remove islandora dependency and install islandora workbench integration

/var/www/html/drupal/web/modules/contrib/islandora_workbench_integration/islandora_workbench_integration.info.yml

22. Enable REST permissions (json and josnld)

Content
File
File Upload
Field
Taxonomy term
Taxonomy vocabulary
Media
File upload

## Installing Sample objects

1. Get Islandora Workbench (islandora_lite branch) 
https://github.com/Natkeeran/islandora_workbench/tree/islandora_lite

`sudo python3 setup.py install`

2. Clone https://github.com/digitalutsc/repo_sample_objects into input_dir.

3. Create two Collection objects, and change the node ids to the demo collection spreadsheet’s field_member_of column.

4. Check
./workbench --config create_islandora_object.yml --check

5. Run
./workbench --config create_islandora_object.yml 
./workbench_islandora_lite --config create_islandora_media.yml


## Issues
* Jp2 issue


## Multisite Questions

* Where do local taxonomies live?
* In each separate site?
* Single site ? https://www.drupal.org/project/entity_share 

## Generating Derivitives

Islandora Lite makes available a configurable option to allow for alternative derivative creation and data extraction in Islandora core. 

Islandora Lite uses Drupal's Advanced Queue (third party module) and Advanced Queue Runner  to manage the creation of derivatives and general data extraction. In this, it provides an alternative to Apache Camel, Alpaca, and Karaf in the larger stack.
A Drupal action is triggered, which is queued in Advanced Queue, and processed using the Advanced Queue runner. This empowers Islandora users to take advantage of the scalability of running a queue system (including making microservices and job scheduling available to the system), while also getting status/error reporting in the Drupal UI and keeping the system in PhP. 

## File Storage

Support what is supported by Drupal (we think - still need to test some more)


Private files download permissions is used to manage the file-level permissions https://www.drupal.org/project/private_files_download_permission

## Dependencies

* Drupal 9 installation
* [View Mode Switch](https://www.drupal.org/project/view_mode_switch)
* [Ark Minting and Binding Service](https://github.com/digitalutsc/arks-service/blob/master/README.md)
* [Triple-store Indexer](https://github.com/digitalutsc/triplestore_indexer/blob/main/README.md)
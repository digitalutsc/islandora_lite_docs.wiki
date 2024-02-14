Islandora Lite uses Ableplayer to provide accessible video/audio viewers, and to handle close caption and transcription.  It stores the webvtt file via a custom media called Able Player Caption.  To index the vtt files, we are using the [file_extractor](https://www.drupal.org/project/file_extractor) module.  The module is configured to use the Search API Solr Extractor. It will add a computed field called "File extractor: extracted file". Navigate to that field in the search api field configurations, and add that to the index.  




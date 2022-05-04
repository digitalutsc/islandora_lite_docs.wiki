

# Configure solr core to index fields as case insensitive fields

**Note: For this be effective on search, field need to be set to `String` instead of `Fulltext`**

* Define the following field type in `schema_extra_types.xml`.  
   * In ISLE-DC, it's located at `/opt/solr/server/solr/ISLANDORA/conf`
   * In Islandora Playbook, it's located at `/var/solr/data/ISLANDORA/conf`

```
<fieldType name="string_case_insensitive" class="solr.TextField" positionIncrementGap="100">
  <analyzer type="index">
    <tokenizer class="solr.StandardTokenizerFactory"/>
    <filter class="solr.LowerCaseFilterFactory"/>
  </analyzer>
  <analyzer type="query">
    <tokenizer class="solr.StandardTokenizerFactory"/>
    <filter class="solr.LowerCaseFilterFactory"/>
  </analyzer>
</fieldType>

```

* Add the following copy fields `schema_extra_fields.xml`
```
<dynamicField name="tm_lowercase_*" type="string_case_insensitive" indexed="true" stored="true" multiValued="true"/>                                           
<copyField source="ss_*" dest="tm_lowercase_*" maxChars="30000" />                                                                                             
<copyField source="sm_*" dest="tm_lowercase_*" maxChars="30000" />     
```

* Restart the Solr server
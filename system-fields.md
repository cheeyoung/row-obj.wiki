|<b>System Field Name</b>|<b>System Column Name</b>||<b>Field</b>|<b>Field Type</b>|<b>Description</b>|
|-|-|-|-|-|-|
|Id|ROW_ID||Id|||
|Created By|CREATED_BY||CreatedById|||
|Created|CREATED||CreatedDate|||
|Updated By|LAST_UPD_BY||LastModifiedById|||
|Updated|LAST_UPD||LastModifiedDate|||
||||IsDeleted||indicates whether the record has been moved to the Recycle Bin (true) or not (false). Because this field does not appear in all objects, it is listed in the field table for each object.|
  
### Reference
[System Fields of a Business Component](https://docs.oracle.com/cd/F26413_34/books/ConfigApps/c-System-Fields-of-a-Business-Component-ap1078761.html#ap1078761)  
[Relationship Between a System Field and a System Column](https://docs.oracle.com/cd/F26413_34/books/ConfigApps/c-Relationship-Between-a-System-Field-and-a-System-Column-ap1083942.html#ap1083942)
  
[System Fields](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/system_fields.htm)
> ... are read-only ... are automatically updated during API operations. For example, the ID field is automatically generated during a create operation and the LastModifiedDate is automatically updated when a user modifies a record.
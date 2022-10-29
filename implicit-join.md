```
FROM S_CONTACT_X x
WHERE x.CONFLICT_ID <> '0'
```
```
FROM S_CONTACT b, S_CONTACT_X x
WHERE x.par_row_id = b.row_id
```
### 
[How a One-To-One Extension Table Extends Data Storage for a Single Business Component](https://docs.oracle.com/cd/F26413_34/books/ConfigApps/c-How-a-OneToOne-Extension-Table-Extends-Data-Storagefor-a-Single-Business-Component-as1046555.html#u30234679)
  
[How an Implicit Join Creates a Relationship Between a Base Table and a Business Component](https://docs.oracle.com/cd/F26413_34/books/ConfigApps/c-How-an-Implicit-Join-Creates-a-Relationship-Between-a-Base-Table-and-a-Business-Component-as1099501.html#u30234680)
> An implicit join is a relationship that creates a one-to-one relationship between the extension table, the base table, and the business component. It does the following:  
> ...  
> * is part of the Siebel object architecture. You do not use Siebel Tools to explicitly create an implicit join.  
> ...  
>  
> Unlike an explicit join, Siebel CRM can update the columns of an implicit join.
>  
> if you create an extension table, then Siebel Tools creates an implicit join. For more information, see [How an Extension Table Stores Custom Data](https://docs.oracle.com/cd/F26413_34/books/ConfigApps/c-How-an-Extension-Table-Stores-Custom-Data-as1042602.html#as1042602).
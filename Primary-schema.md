## Primary table
The core table of Norgberg stores all the files in all the workspaces as relative file path primary keys. File paths are stored relative to the workspace folder name, in the form `workspace/path/to/file.norg`. There must be collision-free. A further column stores just the file name `file.norg`. This may not be collision-free, in which case you have do defer to resolving using the file path. The basic table also stores timestamps about the time when the file was first ingested and when it was last ingested. This is information used to help run the updating logic. 

Any further information is stored in other tables that reference the primary key of the table. 

The primary table is not generally accessible for insert or update queries to protect the core integrity of the database. Updates to the table are rendered through the population system, which receives updates about the creation, movement, and deletion of files. You can implement your own population methods, in which case you can call these methods too. 

Note that Norgberg _will_ cascade primary keys on updates and deletes. Moving or re-naming files should thus be done only if it has actually occured on the file system. 

## Virtual File table
The virtual file table is a table that stores the primary keys of files whose existence is implied by the existence of file links without a valid file link resolution. 

## Cookie tables
The cookie system maintains its own tables. Modules have their name as their primary key - to help in collision avoidance, this can be the repository name in front of the module name as well, i.e `SevorisDoe-Norgberg`. The other information stored is the semantic version number. A second table stores for each plugin's primary key the names of the tables the plugin has created in a 1-to-n relationship. 

### Table names for plugins 
Table names for modules follow the convention of `moduleName_tablename` to insure identification. 

# Cached information
A selection of core tables are maintained automatically, caching information about  


- more drafting to come - 
 
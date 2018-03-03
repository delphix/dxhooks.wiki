# Synopsis
> dxh_dbclone.sh -s <source dbname> -t <target dbname> [-f true|false(default) ]

# Arguments
* **-s** Source DBNAME (e.g. DBTEMPLATE)
* **-t** Target DBNAME
* **-f** force copy (default is false)

# Description
Script to clone DBTEMPLATE or VDB directory.

**Example**
> dx_dbclone.sh -s DBTEMPLATE -t DEVDB

**Output**
```
INFO: cloning directory DBTEMPLATE to DEVDB
```


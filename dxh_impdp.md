# Synopsis
dxh_impdp.sh -o \<hook_operation\> -d \<dump directory\>  -p \<parfile\>

# Arguments
* **-o** hook operation type (config-clone|pre-refresh|post-refresh|pre-snapshot|post-snapshot|pre-rewind|post-rewind|pre-start|post-stop)
* **-d** Dump directory
* **-p** expdp parameter file. 
         Parameter file should be in dxhooks/<DBNAME>/<hook-operation>/parfile directory

# Description
Wrapper script to call Oracle impdp utility tool.

**Example**
> ./dxh_impdp.sh -o post-refresh -d /softwares/scripts/dxhooks/dumpdir -p DEVDB.expdp.delphix.par

**Parfile example - DEVDB.impdp.delphix.par**
```
schemas=DELPHIX
dumpfile=DEVDB.DELPHIX.dmp
logfile=DEVDB.DELPHIX.log
content=ALL
table_exists_action=REPLACE
```

**Output**
```
2018-03-02 23:57:03 [INFO]  dxh_impdp.sh execution started
2018-03-02 23:57:03 [DEBUG] entering :::check_dir_exists():::
2018-03-02 23:57:03 [DEBUG] entering :::check_dir_exists():::
2018-03-02 23:57:03 [DEBUG] entering :::check_dir_exists():::
2018-03-02 23:57:03 [DEBUG] entering :::check_file_exists():::
2018-03-02 23:57:03 [DEBUG] create or replace directory dxh_datapump_dir_25359 as '/softwares/scripts/dxhooks/dumpdir';
2018-03-02 23:57:03 [DEBUG] entering :::exec_sqlplus_sql:::
2018-03-02 23:57:03 [DEBUG] create or replace directory dxh_datapump_dir_25359 as '/softwares/scripts/dxhooks/dumpdir';
2018-03-02 23:57:03 [INFO]  executing /u01/app/oracle/product/11.2.0.4/dbhome_1/bin/impdp "'/ as sysdba'" parfile="./DEVDB/post-refresh/parfile/DEVDB.impdp.delphix.par" directory="dxh_datapump_dir_25359"

Import: Release 11.2.0.4.0 - Production on Fri Mar 2 23:57:03 2018

Copyright (c) 1982, 2011, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 11g Enterprise Edition Release 11.2.0.4.0 - 64bit Production
With the Partitioning, OLAP, Data Mining and Real Application Testing options
Master table "SYS"."SYS_IMPORT_SCHEMA_01" successfully loaded/unloaded
Starting "SYS"."SYS_IMPORT_SCHEMA_01":  "/******** AS SYSDBA" parfile=./DEVDB/post-refresh/parfile/DEVDB.impdp.delphix.par directory=dxh_datapump_dir_25359 
Processing object type SCHEMA_EXPORT/USER
ORA-31684: Object type USER:"DELPHIX" already exists
Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/ROLE_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/SYNONYM/SYNONYM
ORA-31684: Object type SYNONYM:"DELPHIX"."X$KCCFE" already exists
Job "SYS"."SYS_IMPORT_SCHEMA_01" completed with 2 error(s) at Fri Mar 2 23:57:05 2018 elapsed 0 00:00:02
2018-03-02 23:57:06 [DEBUG] entering :::exec_sqlplus_sql:::
2018-03-02 23:57:06 [DEBUG] drop directory dxh_datapump_dir_25359;
2018-03-02 23:57:06 [INFO]  dxh_impdp.sh execution completed
```

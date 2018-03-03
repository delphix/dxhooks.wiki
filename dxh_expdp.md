# Synopsis
Usage: ./dxh_expdp.sh -o <hook_operation> -d <dump directory>  -p <parfile>
Where: 
  -o config-clone|pre-refresh|post-refresh|pre-snapshot|post-snapshot|pre-rewind|post-rewind|pre-start|post-stop
  -d Dump directory
  -p expdp parameter file. 
     Parameter file should be in dxhooks/<DBNAME>/<hook-operation>/parfile directory

# Arguments
* **-o** config-clone|pre-refresh|post-refresh|pre-snapshot|post-snapshot|pre-rewind|post-rewind|pre-start|post-stop
* **-d** Dump directory
* **-p** expdp parameter file. 
         Parameter file should be in dxhooks/<DBNAME>/<hook-operation>/parfile directory

# Description
Wrapper script to call Oracle expdp utility tool.

**Example**
> ./dxh_expdp.sh -o pre-refresh -d /softwares/scripts/dxhooks/dumpdir -p DEVDB.expdp.delphix.par

**Parfile example - DEVDB.expdp.delphix.par**
```
schemas=DELPHIX
dumpfile=DEVDB.DELPHIX.dmp
logfile=DEVDB.DELPHIX.log
reuse_dumpfiles=Y
```

**Output**
```
2018-03-02 23:47:11 [INFO]  dxh_expdp.sh execution started
2018-03-02 23:47:11 [DEBUG] entering :::check_dir_exists():::
2018-03-02 23:47:11 [DEBUG] entering :::check_dir_exists():::
2018-03-02 23:47:11 [DEBUG] entering :::check_dir_exists():::
2018-03-02 23:47:11 [DEBUG] entering :::check_file_exists():::
2018-03-02 23:47:11 [DEBUG] create or replace directory dxh_datapump_dir_24806 as '/softwares/scripts/dxhooks/dumpdir';
2018-03-02 23:47:11 [DEBUG] entering :::exec_sqlplus_sql:::
2018-03-02 23:47:11 [DEBUG] create or replace directory dxh_datapump_dir_24806 as '/softwares/scripts/dxhooks/dumpdir';
2018-03-02 23:47:11 [INFO]  executing /u01/app/oracle/product/11.2.0.4/dbhome_1/bin/expdp "'/ as sysdba'" parfile="./DEVDB/pre-refresh/parfile/DEVDB.expdp.delphix.par" directory="dxh_datapump_dir_24806"

Export: Release 11.2.0.4.0 - Production on Fri Mar 2 23:47:11 2018

Copyright (c) 1982, 2011, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 11g Enterprise Edition Release 11.2.0.4.0 - 64bit Production
With the Partitioning, OLAP, Data Mining and Real Application Testing options
Starting "SYS"."SYS_EXPORT_SCHEMA_01":  "/******** AS SYSDBA" parfile=./DEVDB/pre-refresh/parfile/DEVDB.expdp.delphix.par directory=dxh_datapump_dir_24806 
Estimate in progress using BLOCKS method...
Total estimation using BLOCKS method: 0 KB
Processing object type SCHEMA_EXPORT/USER
Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/ROLE_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/SYNONYM/SYNONYM
Master table "SYS"."SYS_EXPORT_SCHEMA_01" successfully loaded/unloaded
```

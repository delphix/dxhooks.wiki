# Synopsis
> dxh_oracle_hook.sh -o config-clone|pre-refresh|post-refresh|pre-snapshot|post-snapshot|pre-rewind|post-rewind|pre-start|post-stop 

# Description
Main wrapper script called in the hook operation

**Example**
> dx_oracle_hook.sh -o post-refresh

**Sample Output**
```
2018-03-03 00:43:20 [INFO]  dxh_oracle_hook.sh execution started
2018-03-03 00:43:20 [DEBUG] entering :::check_dir_exists():::
2018-03-03 00:43:20 [INFO]  executing pre-refresh dxh_wrapper_script.sql
2018-03-03 00:43:20 [DEBUG] entering :::exec_sqlplus_script:::
2018-03-03 00:43:20 [DEBUG] executing ./DEVDB/pre-refresh/sql/dxh_wrapper_script.sql
2018-03-03 00:43:20 [DEBUG] *** executing dxh_extract_user.sql ***
alter user "DELPHIX" identified by values '5341A8CA7F896AC4';
alter user "HR" identified by values '4C6D73C3E8B0F0DA';
2018-03-03 00:43:20 [INFO]  executing pre-refresh dxh_wrapper_script.sh
./dxh_oracle_hook.sh: line 113: [: =: unary operator expected
2018-03-03 00:43:29 [INFO]  dxh_oracle_hook.sh execution completed.
```

# Arguments
* **-o** Specify the hook operation type 

|Hook Operation Type|Hook           |
|-------------------|---------------|
|config-clone       |Configure Clone|
|pre-refresh        |Pre-Refresh    |
|post-refresh       |Post-Refresh   |
|pre-rewind         |Pre-Rewind     |
|post-rewind        |Post-Rewind    |
|pre-snapshot       |Pre-Snapshot   |
|post-snapshot      |Post-Snapshot  |
|pre-start          |Pre-Start      |
|post-start         |Post-Start     |
|pre-stop           |Pre-Stop       |
|post-stop          |Post-Stop      |

Additional information can be found in [Customizing Oracle Management with Hook Operations]( https://docs.delphix.com/docs/delphix-administration/oracle-environments-and-data-sources/customizing-oracle-management-with-hook-operations) link.
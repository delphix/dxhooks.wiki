# Synopsis
> dxh_oracle_hook.sh -o config-clone|pre-refresh|post-refresh|pre-snapshot|post-snapshot|pre-rewind|post-rewind|pre-start|post-stop 

# Description
Main wrapper script called in the hook operation

**Example:**
> dx_oracle_hook.sh -o post-refresh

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
## Overview

dxhooks is a set of scripts, which are delivered by Delphix professional services team. The script is written as a framework to extend VDBs through hooks.

It is written in shell and easily adaptable by DBAs. 

## Installing dxhooks 

The dxhooks scripts are provided as a tar file and can be decompressed using tar command. The script provides a template in setting setting up a pre and post script implementation for VDB operations. It can be run on Unix and Linux platform.

### Procedure
1. Download the dxhooks-\<version\>.tar from Github
2. Copy the dxhooks-<version>.tar to target host
3. Extract the dxhooks-<version>.tar file 

   [[images/tar_directory.png]]

### dxhooks Directory Tree

The dxhooks directory contains the shell scripts for the framework and DBTEMPLATE directory is the foundation for cloning VDB templates.

The DBTEMPLATE defines directory structure of the hook operations which is further subdivided into 3 directories: scripts, parfile, and sql.  

The dxh_oracle_hook.sh is the main wrapper script that is called in the VDB hooks. Please refer to syntax below:
`Usage: ./dxh_oracle_hook.sh -o config-clone|pre-refresh|post-refresh|pre-snapshot|post-snapshot|pre-rewind|post-rewind|pre-start|post-stop`


 sql directory, the **dxh_wrapper_script.sql** sql script is executed in dxh_oracle_hook.sh script. 




|**Directory**      | **Description**        |
|-------------------|:--------------------------|
| dxhooks           |base directory             | 
| DBTEMPLATE        |VDB template directory     |
| _operation_type_  |hook operation type directory|
| _operation_type_  |hook operation type directory|



[[images/dxhooks_dirtree.png]]


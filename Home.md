## Overview

dxhooks is a set of scripts, which are delivered by Delphix professional services team. The script is written as a framework to extend VDBs through hooks.

It is written in shell and easily adaptable by DBAs. 

## Why the need for dxhooks?
* Frequent requests of hook scripts
* Speed up the VDB deliverables to end-users
* No more multiple versions of hook scripts
* No Global Repo in MC for Multi-Engine Deployments
* With Operation Templates, if you have to make a change you can't easily push it out to all the VDBs currently using that hook...takes many clicks.
* Automation--no current way to pull from an Operation Template without using the GUI.
* We can "ship" hooks for typical requests:  expdb/impdb, /etc/hosts, listeners, password
* Plumbing:  Logs/Debugging, how to run SQL
* Large organization already used to managing their scripts on the OS, they don't want to hit a GUI.  Many already have a single admin server with NFS mounts to all the DB servers

## Installing dxhooks 

The dxhooks scripts are provided as a tar file and can be decompressed using tar command. The script provides a template in setting setting up a pre and post script implementation for VDB operations. It can be run on Unix and Linux platform.

The current release only support Oracle. The future version will extend support to SAP ASE, MS SQL Server, and vFiles. More to come...

### Procedure
1. Download the dxhooks-\<version\>.tar from Github [releases page](https://github.com/delphix/dxhooks/releases).
2. Copy the dxhooks-\<version\>.tar to target host
3. Extract the dxhooks-\<version\>.tar file 

```
[delphix@vlab02 x]$ tar xvf dxhooks-1.1.0.tar 
dxhooks/
dxhooks/x.sh
dxhooks/dxh_dbclone.sh
dxhooks/dxh_oracle_hook.sh
dxhooks/dxh_impdp.sh
dxhooks/dxh_hook_profile.sh
dxhooks/DBTEMPLATE/
dxhooks/DBTEMPLATE/post-start/
dxhooks/DBTEMPLATE/post-start/scripts/
dxhooks/DBTEMPLATE/post-start/scripts/dxh_wrapper_script.sh
dxhooks/DBTEMPLATE/post-start/sql/
dxhooks/DBTEMPLATE/post-start/sql/dxh_reset_user_password.sql
dxhooks/DBTEMPLATE/post-start/sql/dxh_custom_create_user.sql
dxhooks/DBTEMPLATE/post-start/sql/dxh_wrapper_script.sql
dxhooks/DBTEMPLATE/post-start/parfile/
dxhooks/DBTEMPLATE/post-start/parfile/DBTEMPLATE.expdp.delphix.par
dxhooks/DBTEMPLATE/post-start/parfile/DBTEMPLATE.impdp.delphix.par
......
......
dxhooks/DBTEMPLATE/post-stop/parfile/DBTEMPLATE.expdp.delphix.par
dxhooks/DBTEMPLATE/post-stop/parfile/DBTEMPLATE.impdp.delphix.par
dxhooks/dxh_hook_functions.sh
dxhooks/dxh_expdp.sh
dxhooks/dxh_runsql.sh
```

### dxhooks Directory Tree

The dxhooks directory contains the shell scripts for the framework and DBTEMPLATE directory is the foundation for cloning VDB templates.

The DBTEMPLATE defines directory structure of the hook operations. Under hook operations directory, it contains 3 sub-directories: scripts, parfile, and sql. 

The [dxh_oracle_hook.sh](https://github.com/delphix/dxhooks/wiki/dxh_oracle_hook) is the main wrapper script that is called in the VDB hooks. 

The script is executed when it is configured in the hooks based on the hook operation type. It will first execute the **dxh_wrapper_script.sql** under sql directory then calls the **dxh_wrapper_script.sh** under scripts directory. 

Additional information on VDB hook operations can be found in this link [Customizing Oracle Management with Hook Operations](https://docs.delphix.com/docs/delphix-administration/oracle-environments-and-data-sources/customizing-oracle-management-with-hook-operations) 

Below are the brief decription of the directories

|**Directory**          | **Description**         |
|-----------------------|:--------------------------- |
| dxhooks               |Base directory              | 
| DBTEMPLATE            |VDB template directory      |
| hook operations       |Hook operations directory (e.g. config-clone,pre-refresh...) |
| sql                   |Contains the sql script for each hook operation type. dxh_wrapper_script.sql is called on dxh_oracle_hook.sh      |
| scripts               |Contains the shell scripts for each hook operation type. dxh_wrapper_script.sh is called on dxh_oracle_hook.sh      |
| parfile               |Contains the expdp/impdp parameter file|
| logs                  |Contains the scripts log|

[[images/dxhooks_dirtree.png]]

# dxhooks utilities
List of dxhooks utilities can be found [here](https://github.com/delphix/dxhooks/wiki/dxhooks_utilities)

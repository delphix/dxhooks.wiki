## Overview

dxhooks is a set of scripts, which are delivered by Delphix professional services team. The script is written as a framework to extend VDBs through hooks.

It is written in shell and easily adaptable by DBAs. 

## Installing dxhooks 

The dxhooks scripts are provided as a tar file and can be decompressed using tar command. The script provides a template in setting setting up a pre and post script implementation for VDB operations. It can be run on Unix and Linux platform.

### Procedure
1. Download the dxhooks-<version>.tar.gz from Github
2. Copy the dxhooks-<version>.tar.gz to target host
3. Extract the tar file 
----
   $ tar xvf dxhooks-1.1.0.tar 

----
----
   dxhooks/

----
----
   dxhooks/dxh_dbclone.sh

----
----
   dxhooks/dxh_oracle_hook.sh

----
----
   dxhooks/dxh_impdp.sh

----
----
   dxhooks/dxh_hook_profile.sh

----
----
   dxhooks/DBTEMPLATE/

----
----
   dxhooks/DBTEMPLATE/post-start/

----
----
   dxhooks/DBTEMPLATE/post-start/scripts/

----
----
   ...

----
----
   ...

----
----
   dxhooks/dxh_hook_functions.sh

----
----
   dxhooks/dxh_expdp.sh

----
----
   dxhooks/dxh_runsql.sh
----


## Overview

This section entails:

1. Using [`gds-sync-download`](#gds-sync-download)
   * For syncing a gds folder with a local path
2. Using [`gds-sync-upload`](#gds-sync-upload)
   * For syncing a local path with a gds folder
 
### `gds-sync-download`
> auto-completion: :white_check_mark:

Sync a gds folder with a local directory using the temporary aws creds
in a given gds folder.  This function requires admin privileges in the source project.  

**Options:**  
  * --gds-path:  Path to the gds folder
  * --download-path:  Path to your local directory
  * --write-script-path: Path to output file containing a bash script to run the command

**Requirements:**
  * curl
  * jq
  * python3  
  * aws

**Environment vars:**
  * ICA_BASE_URL
  * ICA_ACCESS_TOKEN  
    * *You will need to first run `ica-context-switcher` to get this variable into your environment*
    
**Extra info:**

*  You can also use any of the aws s3 sync parameters to add to the command list, for example:
   ```
   gds-sync-download --gds-path gds://volume-name/path-to-folder/ --exclude='*' --include='*.fastq.gz'
   ```
   will download only fastq files from that folder.
           
   * If you are unsure on what files will be downloaded, use the `--dryrun` parameter. This will inform you of which
     files will be downloaded to your local file system.
   
   * Unlike rsync, trailing slashes on the `--gds-path` and `--download-path` do not matter. One can assume that
     a trailing slash exists on both parameters. This means that the contents inside the `--gds-path` parameter are
     downloaded to the contents inside `--download-path`
 
   * Despite this command being a 'download' command, you will need an 'admin' token for this command.  
      * aws s3 sync requires the PutObject policy on the s3 side, regardless of the direction of the sync.

* Use `--write-script-path` if the `gds-sync-download` installation is not in the same terminal as the command you wish to execute from.  
  * A usecase may be as follows:
      * `gds-sync-download` is installed on your local computer but the location you wish to run the command is on an ec2 instance.  
      * You may run `gds-sync-download` with the `--write-script-path` set to `run-download.sh`.  
      * You may then upload the `run-download.sh` script to the ec2 instance and launch the script from there.
    
![command-gif](gifs/gds-sync-download.gif)

## `gds-sync-upload`
> auto-completion: :white_check_mark:

Sync a local directory with a gds folder using the temporary aws creds in a given gds folder.  
This function requires admin privileges in the destination project.  

**Options:**  
  * --src-path:  Path to your local directory
  * --gds-path:  Path to the gds folder
  * --write-script-path: Path to output file containing a bash script to run the command


**Requirements:**
  * curl
  * jq
  * python3  
  * aws

**Environment vars:**
  * ICA_BASE_URL
  * ICA_ACCESS_TOKEN  
    * *You will need to first run `ica-context-switcher` to get this variable into your environment*
    
**Extras:**
> See extras in `gds-sync-download`


### Next Steps

Head to the [Workflow Handling][workflow_handling] page for some lazy scripts on handling workflows with ica.  

[workflow_handling]: Workflow_Handling.md
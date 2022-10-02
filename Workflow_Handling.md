## Overview

This section entails:

1. Using [`ica-check-cwl-inputs`](#ica-check-cwl-inputs)
   * For checking an input json before launching a workflow version run on ICA
2. Using [`gds-blame`](#gds-blame)
   * For linking a gds directory to an ica workflow run ID.
 
### `ica-check-cwl-inputs`
> auto-completion: :white_check_mark:

Validates your input json and makes sure all inputs of type File and Directory are readable on GDS.

Given the --ica-workflow-id and --ica-workflow-version-name, one can also make sure that the input key names
  match the ids of the ICA definition AND make sure all of the required inputs are present in the input json.

**Options:**  
  * --input-json: The input json file you wish to analyse
  * --ica-workflow-id: The ICA workflow ID you would like to check against
  * --ica-workflow-version-name: The ICA workflow version name you would like to check against.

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

* This script does NOT compare the object types between the inputs on ICA and those in the input json.  

![command-gif](gifs/ica-check-cwl-inputs.gif)

### `gds-blame`
> auto-completion: :white_check_mark:

Determines which workflow run ids were responsible for the creation of a directory.  
Will also present workflow run ids that have created subdirectories of the input parameter.  


**Options:**
    -g / --gds-path:  Required - Path to gds directory

**Requirements:**
  * jq     (v1.5+)
  * python3 (v3.4+)
  * curl

**Environment:**
  * ICA_BASE_URL
  * ICA_ACCESS_TOKEN
  
![command-gif](gifs/gds_blame.gif)

### `ica-get-tasks-from-workflow-history`
> auto-completion: :white_check_mark:

Collect the list of task run ids from a workflow run

```bash
$ ica-get-tasks-from-workflow-history --ica-workflow-run-id "wfr.484559e0c6354063910321830951293f"
```

**Options:**
  -w / --ica-workflow-run-id: The ICA workflow run ID you would like to find all the tasks from

**Requirements:**
  * curl
  * jq

**Enrionment variables:**
  * ICA_BASE_URL
  * ICA_ACCESS_TOKEN

![command-gif]() :construction:

### Next Steps

Head to the [Extras][extras] page for some more goodies! 

[extras]: Extras 
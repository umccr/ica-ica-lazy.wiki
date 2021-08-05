## Overview

This section entails

1. Illumination:
   * For running the illumination docker image locally
2. Work In Progress
    
### `ica-illumination`
> auto-completion: :white_check_mark:

Launch [illumination][illumination] in a given project context.  
This will require you to have added the 'read-only' token to a given project with `ica-add-access-token`.  

**Options:**
  * --project-name
  * --port

**Requirements:**
  * docker
  * jq

### Work In Progress
  * Workflow-only scope :construction:
    * Scope with no data-access, tokens can only read/write workflows and workflow versions
  * Token expiry warning :construction:
    * Throws warning when user switches to a token nearing expiry and option to update


[illumination]: https://github.com/umccr/illumination

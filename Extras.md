## Overview <!-- omit in toc -->

This section entails

- [`ica-illumination`](#ica-illumination)
- [`ica-make-md5sum`](#ica-make-md5sum)
- [Work In Progress](#work-in-progress)
    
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

**Environment Variables:**
  * BROWSER

### `ica-make-md5sum`
> auto-completion: :white_check_mark:

Generates a md5sum with `.md5sum` prefix adjacent to a GDS file

**Options:**
  * --gds-path
  * --log-path

**Requirements:**
  * curl
  * jq

**Environment Variables:**
  * ICA_ACCESS_TOKEN

GIF :construction:

### Work In Progress
  * ica-show-directory-as-diskmap
  * ica-describe-workflow-task-runs
  * Workflow-only scope :construction:
    * Scope with no data-access, tokens can only read/write workflows and workflow versions



[illumination]: https://github.com/umccr/illumination

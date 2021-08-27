## Overview <!-- omit in toc -->

This section entails

- [`ica-illumination`](#ica-illumination)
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

![command-gif](gifs/ica-illumination.gif)


### Work In Progress
  * Workflow-only scope :construction:
    * Scope with no data-access, tokens can only read/write workflows and workflow versions
  * Token expiry warning :construction:
    * Throws warning when user switches to a token nearing expiry and option to update


[illumination]: https://github.com/umccr/illumination

## Overview <!-- omit in toc -->

This section entails:

1. [`ica-add-access-token`](#ica-add-access-token)
   * Retrieves api-key from pass db
   * Requires project name and scope as input
   * Writes the access token to `~/.ica-ica-lazy/tokens/tokens.json`  

2. [`ica-show-tokens`](#ica-show-tokens)
   * Provide a summary of the tokens (and when they're due to expire) in `$HOME/.ica-ica-lazy/tokens/tokens.json` 

3. [`ica-context-switcher`](#ica-context-switcher)
   * Change contexts by updating the `ICA_ACCESS_TOKEN` env var to that of your project
   * Prerequisite to all of the `gds-*` commands in [Data Traversal][data_traversal]
   * Prerequisite to all of the `gds-*` commands in [Downloading and Uploading directories][syncing_directories]
   * Does NOT require login

### ica-add-access-token
> Autocompletion: :white_check_mark:

This command will update your token for a given project under `~/.ica-ica-lazy/tokens/tokens.json`.  
Pleas make sure you've read the [Saving your api key][saving_your_api_key] section before trying.

*To verify, you've successfully completed said section, please run `pass /ica/api-keys/default-api-key`.  One would expect this to return your personal api key.*

**Options:**
  * --project-name: The name of your project
  * --scope: Do you want to enter this context with 'admin' or 'read-only' privileges

**Requirements:**
  * curl
  * jq
  * pass

**Environment vars:**
  * ICA_BASE_URL

![command-gif](gifs/ica-add-access-token.gif)

### ica-show-tokens
> Autocompletion: N/A

Show existing tokens in `tokens.json` with scopes and expiry

**Options:**
 * --help: Show help page

![command-gif](gifs/ica-show-tokens.gif)

### ica-context-switcher
> Autocompletion: :white_check_mark:

Update the `ICA_ACCESS_TOKEN` env var in your current terminal with that of a stored token under
`~/.ica-ica-lazy/tokens/tokens.json`. 

You **MUST** have first added the token to the secret file with `ica-add-access-token` script.  

**Options:**
  * --project-name: The name of your project
  * --scope: Do you want to enter this context with 'admin' or 'read-only' privileges

**Requirements**
  * curl
  * jq

![command-gif](gifs/ica-context-switcher.gif)

**Extra Info**

#### Using `ica-context-switcher` in a script:

`ica-context-switcher` is a function, NOT a script. That's how it's able to update your environment variable.  
Whilst we can export a function in bash, there is no such concept for ZSH. This has some repercussions.  

### Next steps

Head to the [Data Traversal][data_traversal] page to start navigating the gds file system with `gds-ls`, `gds-find` 
and `gds-view`

[data_traversal]: Data_Traversal
[saving_your_api_key]: Getting_Started#saving-your-api-key
[syncing_directories]: Syncing_Directories
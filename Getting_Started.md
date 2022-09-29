## Overview <!-- omit in toc -->

In this tutorial you will:
* [Install the `ica` binary](#getting-started-with-ica)
* [Install GPG and pass](#getting-started-with-gpg-and-pass)
* [Save your api key securely with 'pass'](#getting-started-with-ica-api-keys)
* [Install the ica-ica-lazy software](#installing-the-ica-ica-lazy-software)

## TOC  <!-- omit in toc -->

- [Prerequisites](#prerequisites)
- [Getting started with ICA](#getting-started-with-ica)
  - [Downloading the ica binary](#downloading-the-ica-binary)
  - [Configuring ica](#configuring-ica)
  - [Logging in to ica](#logging-in-to-ica)
  - [Navigating the cli](#navigating-the-cli)
- [Getting started with ica api keys](#getting-started-with-ica-api-keys)
  - [Creating an api-key](#creating-an-api-key)
  - [Saving your api-key](#saving-your-api-key)
    - [Getting started with GPG and Pass](#getting-started-with-gpg-and-pass)
      - [Creating a gpg key](#creating-a-gpg-key)
      - [Installing and initialising pass](#installing-and-initialising-pass)
- [Installing the ica-ica-lazy software](#installing-the-ica-ica-lazy-software)
- [Next steps](#next-steps)
  
## Prerequisites

This software expects that you're running on linux / WSL2 or MacOS 

The following software to be installed:

* aws
* curl
* docker
* jq
* pass
* python3
* rsync
* bash v(4+)

*MacOS users may be asked to update their auto-completion through brew*

You can run the following command to confirm all of the prequisites are installed

```shell
type \
  aws \
  curl \
  docker \
  jq \
  pass \
  python3 \
  rsync

# Check bash version is greater than 4  
 if [[ "$(basename $SHELL)" == "bash" ]]; then 
   # For bash users
   echo "bash version is $BASH_VERSION" 
 else
   # For zsh users
   bash -c "echo bash version is \${BASH_VERSION}"
fi
```

## Getting started with ICA
> You may skip this step if you have the ica binary installed and configured

### Downloading the ica binary

You will need an illumina account in order to download the binary.  
If you do not have an account with Illumina you can create one [here][illumina_account_creation].

> Please make sure you're logged in with your Illumina account (see top right hand corner).
> This account is separate to your GSuite account

You may download the ica binary from [here][ica_binary_download].   

If you can copy the presigned url to the binary then the following code chunk may assist you 

```shell
ica_binary_presigned_url="<enter_presigned_url_here>"
(
  cd $(mktemp -d)
  echo "Changed to tmp dir $PWD" 1>&2
  # Use wget to download the url
  echo "Downloading the ica zip file" 1>&2
  wget --output-document ica.zip "${ica_binary_presigned_url}"
  # Unzip the download
  echo "Unzipping" 1>&2
  unzip ica.zip
  # Add binary to common bin path
  echo "Moving ica to /usr/local/bin" 1>&2
  sudo mv "ica" "/usr/local/bin/"
)
```

### Configuring ica

UMCCR links to ICA via sso (through our GSuite accounts).  

Run the configuration subcommand and respond to the prompts:

* `server-url` should be set to `aps2.platform.illumina.com`
* `domain` should be set to `umccr`
* `output-format` either 'table' or 'json'

```shell
ica config set  # Then respond to prompts above
```

This will create a file at `${HOME}/.ica/config.yaml`

Since we run ica through our gsuite account we will need to also add `sso: true` to our config file.  
The script below may help you

```shell
echo "sso: true" >> "${HOME}/.ica/config.yaml"
```

### Logging in to ica
> you should hopefully never have to do this again  

It's now time to log in to the cli with the following command:

```shell
ica login 
```

This will open up a firefox browser. Enter your UMCCR GSuite credentials.  


### Navigating the cli

You will now be able to ping the ICA api through the ica binary. Yay!  

Try out the following commands. 

```shell
ica projects list
ica workgroups list
```

Workgroups are a collection of users while projects contain all of your workflows and data.

A project can be configured to allow users of a given workgroup to have 'read-only', 'contributor' or 'admin' access.

A user's privilege in a given project context will be the union of their workgroups privileges for that project.

## Getting started with ica api keys

### Creating an api-key
> You may use an existing api-key and skip this step if said api-key was created AFTER Jan 2021

An api-key is very handy for service users or those of us that do not want to have to log in every day.  
Currently, we can create 'long-lasting' (three month) tokens by providing an api-key.  

Head over to our [landing page][ica_landing_page].   
In the top right corner click on your name/ID and select 'Manage API Keys' from your menu.

Deselect all boxes and create your api key (a global api key).  
Do NOT close the browser until reading the next section

### Saving your api-key

> Ideally one would create one api-key per workgroup, unfortunately scopes of api-keys aren't 
> respected by the token creation and are as stated above, will be a union of all of a user's workgroups 
> privileges for a given project. We are hoping this changes in a future release but for simplicity will just use one
> api-key for all projects for now

When generating a token for a project context, ica-ica-lazy will need to retrieve your API key.

The recommended option is to use [pass][password_store] with the tutorial below

However, this is no longer necessary. When you install ica-ica-lazy for the first time, it will create a file under
`$HOME/.ica-ica-lazy/get_api_key.sh`. This script, when executed, must print the api-key to stdout. 
By default, the contents of this script are:
```shell
#!/usr/bin/env bash
pass "/ica/api-keys/default-api-key"
```

But you could also just have

```shell
#!/usr/bin/env bash
echo 'insert-api-key-here'
```

OR something like

```shell
#!/usr/bin/env bash
cat "$HOME/.secret-ica-api-key-location.txt"
```

But I would recommend pass for security reasons. See tutorial below.

#### Getting started with GPG and Pass
> You may skip this step if you have installed gpg and pass

##### Creating a gpg key
In order to safely store an API-key, we will need to create a gpg key so we can create a pass database.

Please see [this link][gpg_key_tutorial] for a guide to creating a gpg key

Please run the code below to confirm your gpg key has been created correctly. 
```bash
gpg --list-secret-keys
```

Note the following output:
* Your GPG ID (the long hexadecimal string)
* The word 'ultimate' preceding your name and email address:
  * If you do NOT see the word ultimate, you will need to update the 'trust' level of your gpg key.  

##### Installing and initialising pass
Now you have a trusted gpg key, you can create a password database through [pass][password_store].  
Install pass with either `brew` MacOS users, or `apt` linux / wsl users.  

Run `pass init <your GPG ID>`

Congrats! You've set up your password database!!

Use [pass][password_store] to store your api-keys under the following hierarchy -> this needs to be done in order to 
use the [context handling][context_handling] chapter - which is necessary before all other chapters.  

```shell
pass add "/ica/api-keys/default-api-key"
```

Then paste in the api-key token as the password.  

To test your pass db works run:  

```shell
pass "/ica/api-keys/default-api-key"
```

You may be prompted to enter your gpg password.  

To test your token creation ability, we will try the following code (you will need to be logged in to ica for this test):

```shell
# Collect the entire token as a variable
ica_access_token="$(ica tokens create --project-name "development" --api-key "$(pass "/ica/api-keys/default-api-key")")"
# Decode the header through base64 binary
echo "$(echo ${ica_access_token} | cut -f1 -d'.')K" | base64 -d | jq
```

If a dictionary comes up on your screen that looks like the following, congrats!

```shell
{
  "kid": "XXXXXXXXXXXXXXXXXXXXXXX",
  "typ": "JWT",
  "alg": "RS256"
}
```

## Installing the ica-ica-lazy software

Now it's time to set you up with this repo.  

Download the zip file from the [releases page][releases_page]
Unzip the file and run:
```bash
cd "release-<version>"
bash install.sh
```

This will prompt you to add a few lines to your `~/.zlogin` (MacOS users) or `~/.bash_profile` (Linux or WSL users).  If you are running MacOS,  
you may be prompted to update your existing shell or auto-completion.

## Next steps

Head to the [Context Handling][context_handling] page to start storing tokens for each of your projects on ICA.


[ica_binary_download]: https://sapac.support.illumina.com/downloads/illumina-connected-analytics-cli-v1-0.html
[illumina_account_creation]: https://login.illumina.com/platform-services-manager/#/
[releases_page]: https://github.com/umccr/ica-ica-lazy/releases
[ica_landing_page]: https://umccr.login.illumina.com/#/home
[password_store]: https://www.passwordstore.org/
[illumination]: https://github.com/umccr/illumination
[gpg_key_tutorial]: https://docs.github.com/en/github/authenticating-to-github/managing-commit-signature-verification/generating-a-new-gpg-key
[context_handling]: Context_Handling
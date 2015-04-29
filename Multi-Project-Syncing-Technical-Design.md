# Multi-Project Syncing 

## Goal

The end goal of this feature request for Sicksync is to be able to sync multiple different projects to multiple destination locations. Users will be able to have a per-project `.sicksync-config.json` which dictates the config settings for that project. Sicksync will also support a global `.sicksync-config.json` that exists in the user's home directory which contains the master list of all sicksync projects for that user. `sicksync --all` or `sicksync -a` will kick off multiple sicksync processes, one for each active project. 

## Projects

 
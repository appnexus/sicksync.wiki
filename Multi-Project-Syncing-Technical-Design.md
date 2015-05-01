# Sicksync 2.0
# Multi-Project Syncing 

## Goal

The end goal of this feature request for Sicksync is to be able to sync multiple different projects to multiple destination locations. Users will be able to have a per-project `.sicksync-config.json` which dictates the config settings for that project. Sicksync will also support a global `.sicksync-config.json` that exists in the user's home directory which contains the master list of all sicksync projects for that user. `sicksync --all` or `sicksync -a` will kick off multiple sicksync processes, one for each active project. Sicksync will also support aliases for projects. Running just `sicksync` will look for a `.sicksync-config.json` in the current directory, and move up the directory structure until it finds one. Alternatively, you can use an alias to run a specific project. The mapping of alias to project location will be maintained in the global config. 

## Projects

Each individual sicksync process corresponds to one project on the user's client machine. Each process will watch for changes in one directory subtree. On detecting a change, sicksync will sync that file to each of the destination locations for that project. Projects will support a one-to-many mapping from the client machine to any number of remote machines. 

## Protocol

Previously, all communication was done between one client and one remote sicksync process. This new design will necessitate the sicksync client being able to send data to multiple remote processes. The remote processes will also need to be able to listen for multiple connections from different running sicksync processes. This constitutes a many-to-many network connection. 

 The existing sicksync protocol involves starting the remote sicksync web socket server through an ssh connection. This is accomplished by creating a child process which creates an ssh connection to the remote machine and then starts sicksync-remote. The stdout of this process is then redirected to the stdout of the local sicksync process. This setup inherently enforces a one-to-one relationship of parent to child between the sicksync client and remote. This configuration will not be able to support a many-to-many network model. 
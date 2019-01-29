## Introduction

This page describes how to leverage Synopsys Operator to install Black Duck from the command line.

## Summary

As stated in the Synopsys Operator [[Usage Guide]], the general command to install Synopsys software with Synopsys Operator is:
```
kubectl create -f <config_file_name>
```
Where the config_file_name is the name of a JSON or YML file containing the Black Duck Configuration parameters.

Because the number of configurable parameters is large, a number of example config files are given in the Synopsys Operator installation bundle to simplify the process. See the "Using Example Files" section for details. To further customize a Black Duck installation, see the "Advanced Installation Options" section.

## Using Example Files

In Synopsys Operator's `synopsys-operator-2018.12.0/examples` directory (see the [[Synopsys Operator Installation Guide]] to install Operator if you haven't already), there are three files that can be used to quickly create Black Duck deployments.  These files are especially useful when creating ephemeral installations for demonstrations, evaluations, proof-of-concepts, and testing.

#### hub_no_backup.json

This file creates a Black Duck installation with the following characteristics:
* Black Duck version 2018.11.0
* images pulled from Docker Hub
* small deployment
* no backups configured
* no persistent volume claims, proxies, or certificates
* no pre-populated database
* IPv6 support required

This is the most basic Black Duck deployment. This would be suitable only for a non-production environment. Note that because there are no persistent volumes, the Black Duck database will use "emptyDir" for data storage, which is not guaranteed to persist across node restarts.

#### hub_backup.json

This file creates a Black Duck installation the same as "hub_no_backup.json", except that backups are configured.  This means that every 30 minutes, the Black Duck Postgres database will be backed up to an NFS server. This provides protection against data loss if the Black Duck database container dies. It also makes it easy to clone this data when deploying a new Black Duck instance.

**IMPORTANT NOTE**: Before using this example config file, you must replace "\<\<NFS SERVER\>\>" with the IP address of your NFS server.

#### hub_ipv6_disabled.json

This file creates a Black Duck installation the same as "hub_no_backup.json", except that this Black Duck deployment can operate properly in environments where IPv6 is disabled.

## Advanced Installation Options

See the [[Black Duck Installation Parameters]] page for help specifying values for a custom Black Duck deployment.

Note: Generally, parameter values in the JSON files are case insensitive. For example, in the JSON files, "small", "Small" and "SMALL" are all the same value.
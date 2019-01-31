## Introduction

This page describes how to install a **Black Duck** server instance using **[Synopsys Operator](https://github.com/blackducksoftware/synopsys-operator/wiki)**. These instructions cover Black Duck installations on both Kubernetes and Red Hat OpenShift.

## Prerequisites

#### Synopsys Operator
Black Duck requires a utility called [Synopsys Operator](https://synopsys.atlassian.net/wiki/spaces/BDLM/pages/34373652/Synopsys+Operator) for installation. Synopsys Operator vastly simplifies Black Duck deployments on Kubernetes and OpenShift by eliminating the need to edit error-prone YML files.

If you do not already have Synopsys Operator installed, go to the [Synopsys Operator Installation Guide](https://github.com/blackducksoftware/synopsys-operator/wiki/Synopsys-Operator-Installation-Guide) and follow the instructions to install it, then proceed with the Black Duck installation steps.

#### Cluster Requirements
A Black Duck instance requires the following:

* The ability to provision a Linux cloud or compute infrastructure that runs Docker containers and has at least an allocatable 32GB of memory and 16 cores
* The ability to expose Black Duck services so that they can be reached from outside your cluster
* The ability to connect to the Black Duck KB (Knowledge Base) and registration servers (this may require an external internet proxy for air-gapped data centers)

For a full list of Black Duck requirements (supported cluster types and versions, Docker versions, etc.), see the official Black Duck installation documentation [here](https://github.com/blackducksoftware/hub/tree/master/docs/en_US).

## Before You Begin

Before you start the Black Duck installation, it is recommended you give some thought to the management of Black Duck's database. Check out the [[Database Considerations]] section for guidance.

## Installation Procedure

There are two ways to install Black Duck using Synopsys Operator:
* Using the Synopsys Operator Console UI
* Invoking `kubectl create -f` and passing in a Black Duck installation config file

Using the Console UI is easiest, and is the recommended approach. To learn how to install Black Duck using the Console UI, see [[Installing Black Duck with the Console UI]].

If you'd prefer to create a config file and invoke kubectl/oc from the command line, see [[Installing Black Duck from the Command Line]].

## Post-installation Steps

Once the Black Duck installation process is complete (it may take several minutes), you can then launch the Black Duck Web UI and make other configuration changes as necessary.

#### Viewing the Black Duck Web UI

See the [[Viewing the Black Duck Web UI]] for instructions.

#### Other Configuration Tasks

For guidance on optional configuration tasks after the Black Duck installation is complete, see the topics under "Configuration" in the sidebar on the right. Pay special attention to the [[Exposing Black Duck Services]] page.

#### Troubleshooting

For guidance on Troubleshooting, see the topics under "Troubleshooting" in the sidebar on the right.

Note: In highly-secured clusters, Synopsys Operator may not be able to initialize in the Black Duck database.  See the [[Deploying Black Duck in Secured Clusters]] page for a solution.

## Deleting and Upgrading Black Duck Servers

#### Deleting a Black Duck Instance

To delete a Black Duck server, you can either simply press the "Delete" button on the Synopsys Operator Console UI , or you can issue a `kubectl delete blackduck <Black Duck instance name>` command from the command line. (See the [Synopsys Operator Usage Guide](https://github.com/blackducksoftware/synopsys-operator/wiki/Usage-Guide) for details.)

#### Upgrading a Black Duck Instance

There are two steps to upgrading an instance of Black Duck:
1. Using the instructions in the "Changing the Black Duck Version" section of the [[Black Duck Installation Parameters]] page, specify the desired new version value of each container in the solution.
1. Restart Black Duck using the commands given in the "General Configuration Procedure" section of the [[Black Duck Installation Parameters]] page.

In other words, first edit the version values by running:
```
kubectl edit blackduck <black duck instance name>
```
Then restart the Black Duck instance using the commands:
```
kubectl patch blackduck <Your BD instance name> --type merge -p '{"spec":{"desiredState":"Stopped"}}'
kubectl patch blackduck <Your BD instance name> --type merge -p '{"spec":{"desiredState":"Running"}}'
```
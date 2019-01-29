## Introduction

When using Synopsys Operator to install a Black Duck instance, there are many parameters that can be provided to customize the installation.

This page lists the parameters by task, and gives instructions for configuring them from the *Console UI* and the *command line*.

The following tasks are covered:
* [Black Duck Namespace](#black-duck-namespace)
* [Black Duck Size](#black-duck-size)
* [Automated Database Backups](#automated-database-backups)
* [Pre-populating a Cloned Database](#pre-populating-a-cloned-database)
* [Persistent Volumes](#persistent-volumes)
* [Certificates](#certificates)
* [Changing Web Server Ports and Hosts](#changing-web-server-ports-and-hosts)
* [Disabling IPv6](#disabling-ipv6)
* [Enabling a Proxy](#enabling-a-proxy)
* [Installing from a Different Registry](#installing-from-a-different-registry)
* [Changing the Black Duck Version](#changing-the-black-duck-version)

Note: There are some Black Duck configurations that can only be made manually (and not with Synopsys Operator). See [Other Black Duck Configuration](#other-black-duck-configuration) for details.

## Black Duck Namespace

You can configure the name of the namespace you want to install Black Duck in. Generally, you want each Black Duck instance to be in its own namespace.

In the Console UI, provide the namespace in the "Namespace" field.

In the sample JSON files, change the "namespace" field.  Note: It is recommended that you change the "name" field (in the metadata) to match the namespace field.

## Black Duck Size

You can specify how many resources in the cluster will be allocated to the Black Duck instance. The option you pick affects:
* Number of CPU cores
* Amount of Memory
* The number of replicas of certain Black Duck containers (JobRunner, Black Duck Scan, etc.)

The table below gives a general idea of how many CPU Cores and how much memory will be needed for a deployment of a given size:

```
|Size    |CPU Cores |Memory |
+--------+----------+-------+
|Small   |8         |32G    |
|Medium  |12        |64G    |
|Large   |14        |144G   |
|X-Large |20        |224G   |
```

In the Console UI, the "Size" field can be set to "Small", "Medium", "Large", and "X-Large". The same values can be set in the sample JSON file in the "size" field. Pick the size that matches your cluster's resources.

## Automated Database Backups

You can configure Black Duck to periodically back up its database. Each new backup overwrites its predecessor.

If you are installing for a demo, proof-of-concept, or other non-production use, it is easiest to disable automated database backups. For production use, it is recommended to enable them.  (Note: Much more information on database configuration can be found on the [[DB Config: Introduction]] page.)

In the Console UI, set the "Backup Support" value to "Yes" or "No". The same values can be set in the sample JSON file in the JSON file in the "backupSupport" field.

If you enable backups, then there are two other fields you must set:

  #### "Backup Interval" / "backupInterval"
  An integer value specifying how often the database is backed up, expressed in the units specified in next field.

  #### "Backup Unit" / "backupUnit"
  The unit of the Backup Interval.

If you select "Yes", then note that you must specify the PVC Storage Class, Scan Type, PVC Claim Size, and NFS Server, described in the [Persistent Volumes](#persistent-volumes) section, below.

## Pre-populating a Cloned Database

If you have pre-existing Black Duck instances that are configured to periodically back up their databases, then you can select the latest DB backup of one of those Black Duck instances to pre-populate the new Black Duck instance you are creating.

In the Console UI, the "Clone DB" drop-down provides a list of Black Duck instances that have periodic backups enabled. Select a Black Duck instance from this list to clone its database backup, or choose "empty" to start with a fresh database.  If using a JSON file from the command line, you must provide the Black Duck name in the "dbPrototype" field (or, specify "empty").

Note: If you choose to clone a DB, then in the "NFS Server" field ("nfsServer" in the JSON) you must specify the IP address of the NFS Server that stores the backup. Cloning is supported from NFS servers only.

## Persistent Volumes

If you enable either DB Backups or DB Cloning, then you will need to provide information about persistent volumes. 
 The following values must be provided:

  #### "PVC Storage Class" / "pvcStorageClass"
  This specifies the PVC storage class for the backup/clone. If you are using the Console UI, this field will be pre-populated with a list of storage classes configured in your cluster, and you can just select it.  If you are editing the JSON file, you will have to find the storage class name with the following command:
   ```
  kubectl get storageclass
  ```
 
  #### "Scan Type" / "scanType"
  This field exists solely to help populate the PVC Claim Size (described below) in the Console UI.  If you are using the Console UI, then:
  * If you are using OpsSight to scan containers, then select "Images".  This will request a large database.
  * If you are scanning source code, then select "Artifacts".  This will request a smaller database.
  * Select "Custom" if you intend to fill out the size manually, below.
  If you are editing the JSON file, you can ignore this field.

  #### "PVC Claim Size" / "pvcClaimSize"
  This field tells the cluster how much storage to request from the underlying persistent storage class. If you are using the Console UI, this field will be auto-populated for you.  If you are editing the JSON file, specify "20Gi" if you are scanning source files, and "1000Gi" if you are using OpsSight to scan images.

  #### "NFS Server" / "nfsServer"
  This is the IP address of the NFS server. Regardless of whether you are using the Console UI or editing the JSON file, you'll have to provide the IP address manually.

## Certificates

Each Black Duck instance responds to HTTPS requests, and therefore, needs a certificate for authentication. You can either have Synopsys Operator create a self-signed certificate for you, or, you can provide a certificate of your own. In either case, the certificate will be made available to the Black Duck server via a Kubernetes secret.

To choose a self-signed cert, choose "default" in the "Certificate Name" field of the Console UI. In the JSON file, set the "certificateName" field to "default".

If you would like to provide your own custom certificate, set the value to "manual" rather than "default".  In this case, you must specify two other field values:

  #### "Certificate" / "certificate"
  In this field, place all the base64-encoded X.509 certificate information for your custom cert.  (Get this from your PEM file. You can include the "----- Begin" and "----- End" comments.)

  #### Certificate Key
  In this field, place all base64-encoded private key of your custom cert.  (Get this from your PEM file. You can include the "----- Begin" and "----- End" comments.) If using the JSON file, you may wish to delete the JSON file after deploying Black Duck to avoid compromising the private key.

## Changing Web Server Ports and Hosts

By default, the Black Duck's web server is publicly available on localhost port 443, and internal communication is through port 8443.  Keeping the defaults is recommended, but they can be changed via Environment Variables.

If using the Console UI, then edit the "PUBLIC_HUB_WEBSERVER_HOST", "PUBLIC_HUB_WEBSERVER_PORT", and "HUB_WEBSERVER_PORT" to the values of your choice.

If editing a JSON file, make sure your "spec" stanza has text of the form:
```
    "environs": [
      "PUBLIC_HUB_WEBSERVER_HOST:localhost",
      "PUBLIC_HUB_WEBSERVER_PORT:443",
      "HUB_WEBSERVER_PORT:8443"
    ],
```

## Disabling IPv6

Black Duck requires IPv6 to be enabled in order to function properly. If you want to install a Black Duck instance in a cluster that has IPv6 disabled, then two Environment Variables must be set.

If using the Console UI, then:
1. Edit "IPV4_ONLY" and set the value to "1".
1. Add a "BLACKDUCK_HUB_SERVER_ADDRESS" variable and set the value to "0.0.0.0".

If editing a JSON file, make sure your "spec" stanza has text of the form:
```
    "environs": [
      "IPV4_ONLY:1",
      "BLACKDUCK_HUB_SERVER_ADDRESS:0.0.0.0"
    ],
```

## Enabling a Proxy

If you need to configure Black Duck to work with external proxies (i.e., you need to access Black Duck's registration or Knowledge Base services on the external Internet), then work with your proxy server administrator to help set the environment variables discussed, below.

If using the Console UI, then add the following three Environment Variables:
* "HUB_PROXY_SCHEME"
* "HUB_PROXY_HOST"
* "HUB_PROXY_PORT"
with the values of your choice.

If editing a JSON file, make sure your "spec" stanza has text of the form:
```
    "environs": [
      "HUB_PROXY_SCHEME:https",
      "HUB_PROXY_HOST:proxy.my.company",
      "HUB_PROXY_PORT:8080"
    ],
```

## Installing from a Different Registry

By default, Synopsys Operator will pull images from Docker Hub.  If you wish to pull images from a secure registry you must first put the Black Duck images in that registry.  For instructions, see [[Pushing Operator Images to a Secure Registry]].

Once the Black Duck images are in the secure registry, you can edit the image  data to point to that registry.  

If using the Console UI, go to the Container Image Tags section, and edit the values, adhering to the following format:
```
<registry>/<project>/<image-name>:<version>
```
For example, you might change:
```
blackducksoftware/blackduck-cfssl:1.0.0
```
to
```
registry.connect.redhat.com/blackducksoftware/blackduck-cfssl:1.0.0
```

## Changing the Black Duck Version

If you wish to change the version of the Black Duck instance you are installing, you must do two things:
1. edit the HUB_VERSION environment variable
2. edit the Image Tags

*Note: It is highly recommend that you avoid changing the Hub Version if at all possible.  If you must install a version of Black Duck different from the default, please contact Black Duck support to get the proper version value for each container.*

#### Changing the HUB_VERSION environment variable

This variable is used by the Black Duck instances to know what version it is and which version of the scan client to use. 

If using the Console UI, then edit the "HUB_VERSION" variable as desired.

If editing a JSON file, make sure your "spec" stanza has text of the form:
```
    "environs": [
      "HUB_VERSION:2018.11.0"
    ],
```

#### Changing the Image Tags

If using the Console UI, modify each Container Image Tag value to match the version you wish to install. If editing a JSON file, edit the values appropriately  in the "imageRegistries" stanza.

## Other Black Duck Configuration

There are some Black Duck configurations that can only be made manually (and not with Synopsys Operator). These configurations include persistent volumes for Postgres, and using an external database. To learn how to install Black Duck without using Operator, see [[Installing Black Duck in Clusters not Running the Operator]].
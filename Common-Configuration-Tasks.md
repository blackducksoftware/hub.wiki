This page describes how to make common configuration changes to a Black Duck deployment on Kubernetes/OpenShift **after** Black Duck is already installed. The instructions below generally relate to configuration changes that can be made via environment variables.

Please note that if you are looking for help with setting certain parameters when installing a fresh instance of Black Duck, please see the [Black Duck Installation Parameters section](https://github.com/blackducksoftware/synopsys-operator/wiki/Black-Duck-Installation-Parameters) of the Synopsys Operator wiki.

## General Configuration Procedure

Much of Black Duck configuration is done through the setting of environment variables, which are stored in CRDs for Black Duck instances deployed with Synopsys Operator. To make a configuration change relating to an environment variable, the procedure generally is as follows:

1. Bring up the Black Duck custom resource for editing with the command `kubectl edit blackduck <blackduck instance name>`
1. Change the value of the appropriate environment variable(s)
1. Save the changes to the custom resource definition (if using the "vi" editor, save with ":wq")
1. To restart the Black Duck instance, enter the following command:
```
kubectl patch blackduck <Your BD instance name> --type merge -p '{"spec":{"desiredState":"Stopped"}}'
kubectl patch blackduck <Your BD instance name> --type merge -p '{"spec":{"desiredState":"Running"}}'
```
Note: For best results, wait a few seconds between running the "Stopped" command and the "Running" command.

## Sample Configuration Tasks

The following use cases are covered:
* [Web Server Hosts and Ports](#web-server-hosts-and-ports)
* [Secrets and Passwords](#secrets-and-passwords)
* [Proxies](#proxies)
* [Authenticated Proxy Passwords](#authenticated-proxy-passwords)
* [LDAP Trust Store Password](#ldap-trust-store-password)

#### Web Server Hosts and Ports

By default, Black Duck's web server (nginx) is publicly available on localhost port 443, and internal communication is through port 8443. When the web server starts up, if it does not have certificates configured it will generate an HTTPS certificate. The webserver hostname will be served as a Subject Alternative Name (SAN) within the default certificate. Although keeping the default ports is recommended, the public hostname value should be changed to match the hostname that users enter in their browser when accessing Black Duck. Otherwise, the certificate will only have the service name to use as the host name, and the browser may be unwilling to complete the TLS connection to the Black Duck Web Server.

The environment variables to change are:
* PUBLIC_HUB_WEBSERVER_HOST=LOCALHOST
* PUBLIC_HUB_WEBSERVER_PORT=443
* HUB_WEBSERVER_PORT=8443

Note: If the container port is modified, any health check URL references should also be modified using the updated container port value.

#### Secrets and Passwords

## Managing Secrets and Passwords on Kubernetes and OpenShift

If you installed Black Duck in Kubernetes/OpenShift using [Synopsys Operator](https://synopsys.atlassian.net/wiki/spaces/BDLM/pages/34373652/Synopsys+Operator) (this is the recommended installation mechanism), then all secrets (and passwords) were created for you automatically. 

Note: Passwords are stored as secrets.

To update a password for a Black Duck instance installed using Synopsys Operator, simply follow the instructions above to edit the custom resource definition (`kubectl edit blackduck <blackduck instance name>`) and modify the appropriate password accordingly. You will need to restart the Black Duck instance to have the change take effect.

Note: Once the Black Duck instance is restarted, you can see all the secrets with the following standard Kubernetes command:

`kubectl get secrets -n <black-duck-namespace>`

#### Proxies

If you need to configure Black Duck to work with external proxies (i.e., you need to access Black Duck's registration or Knowledge Base services on the external Internet), then work with your proxy server administrator to help set the following environment variables:
* HUB_PROXY_HOST=
* HUB_PROXY_PORT=
* HUB_PROXY_SCHEME=
* HUB_PROXY_USER=

These variables are essential for data centers that are air-gapped or otherwise do not have direct connectivity to the external Internet.  Note that the following Black Duck services need access to the external Internet:
* authentication
* jobrunner
* registration
* scan
* webapp

#### Authenticated Proxy Passwords

If you use an external proxy (see section above) that requires authentication, you will need to store the proxy password. The ideal way to store the password is to create a Kubernetes secret called HUB_PROXY_PASSWORD. The procedure for this is given in [[Secrets and Passwords]] under "Authenticated Proxy Passwords."

There are two alternative approaches:

1. Specify an environment variable called `HUB_PROXY_PASSWORD` that contains the proxy password.
1. Specify an environment variable called `RUN_SECRETS_DIR` that references a directory (e.g., `/run/secrets`) that contains a file HUB_PROXY_PASSWORD_FILE.  Put the password in that file.

Again, using secrets is the recommended approach.

#### LDAP Trust Store Password

There are two methods for specifying an LDAP trust store password:

1. Specify an environment variable called `LDAP_TRUST_STORE_PASSWORD` that contains the password.
1. Mount a directory that contains a file called 'LDAP_TRUST_STORE_PASSWORD_FILE' to /run/secrets.

This configuration is needed only when adding a custom Black Duck web application trust store.

## Environment Variable Visualization

#### Loadbalancer and Proxy settings

A diagram of a typical set of environment variables that would be exported for containers is shown, below:

```
PUBLIC_HUB_WEBSERVER_HOST=hub.my.company
PUBLIC_HUB_WEBSERVER_PORT=14085
volumeMounts:
- mountPath: /run/secrets
  name: dir-certs
+-----------------------+            
|                       |        
|    nginx (webserver)  |        HUB_PROXY_SCHEME=https           
|                       |        HUB_PROXY_HOST=proxy.my.company  HUB_PROXY_SCHEME=https
+-----------+-----------|        HUB_PROXY_PORT=8080              HUB_PROXY_HOST=proxy.my.company
            |                    +-------------------+            HUB_PROXY_PORT=8080
            |                    |                   |         +--------------+
            +--------------------+                   |         |   jobrunner  |
                                 |    webapp         |         +-+------------+
                                 |                   |              |
 HUB_PROXY_HOST=proxy.my.company +--------------------       +------+
 HUB_PROXY_PORT=8080                  |                      |
      +---------------+               |                      |
      |  registration |               |   +------+           |
      +---------------+               +---+ psql +-----------+
                                          +------+
```

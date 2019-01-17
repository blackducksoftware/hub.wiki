## Managing Secrets and Passwords on Kubernetes and OpenShift

If you installed Black Duck in Kubernetes/OpenShift using [Synopsys Operator](https://synopsys.atlassian.net/wiki/spaces/BDLM/pages/34373652/Synopsys+Operator) (this is the recommended installation mechanism), then all secrets (and passwords) were created for you automatically. 

This page describes how to view and change Black Duck secrets after Black Duck is installed.

Note: Passwords are stored as secrets.

## Managing Secrets

On any Black Duck instance that you have created, you can view secrets by running:

`kubectl get secrets -n <black-duck-namespace>`

You can modify a secret with the command:

`kubectl edit secret <name-of-secret> -n <black-duck-namespace>`

## Common Use Cases

#### Changing default Black Duck passwords after exposing Black Duck UI to external world

After setting up Black Duck, you may wish to expose your Black Duck UI to the external world. If you do this, you should modify the default password for security purposes.

After installing Synopsys Operator, you can modify the default Black Duck and Postgres passwords used for newly created Black Duck instances by editing the `blackduck-secret` secret in the namespace where the Synopsys operator is running. Note that the passwords are encoded in base64 and thus if you change any of the passwords, you must be sure to provide the new passwords in base64 encoding. Newly created Black Duck instances will use these credentials. If you want already-existing Black Duck instances to use your new credentials, you will have to restart the affected Black Duck pods (authentication and/or postgres, depending on which passwords you changed).

#### Web Server Certificate and Key

If you want to use custom certs for accessing Black Duck, then you may need to use the procedure above to modify the webserver certificate and key.

#### Authenticated Proxy Passwords

If you use an external proxy that requires authentication, you can add the proxy password as a secret to the following services:

* authentication
* jobrunner
* registration
* scan
* webapp

In each of these pod specifications, you will need to add the secret injection next to the image that is using them, for example:

```
        image: hub-webapp:4.2.0
        env:
            - name: HUB_PROXY_PASSWORD_FILE
              valueFrom:
              secretKeyRef:
                name: db_user
                key: password

```

This secret references a db_user secret that would be created beforehand, for example:

```
kubectl create secret generic db_user --from-file=./username.txt --from-file=./password.txt
```
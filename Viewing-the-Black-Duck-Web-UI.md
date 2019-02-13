## Introduction

The page describes how to view the Black Duck Web UI in your browser once you have completed the Black Duck installation.

## Finding the URL of the Black Duck Web UI

To launch the Black Duck Web UI, you must point your web browser to the IP address of the Black Duck webserver. The instructions below describe how to find that IP address.

#### On OpenShift

To find the Web UI address, use the following command:
```
oc get routes -n <BLACK DUCK NAMESPACE>
```

The Web UI's address will appear in the returned list in the **HOST/PORT** field.

#### On Kubernetes

If you have a load balancer configured in the cluster, then you can run the following command:
```
kubectl get service webserver-lb -n <BLACK DUCK NAMESPACE>
```
This will give the external IP address of the Black Duck Web Server UI.

If you don't have a load balancer configured in the cluster, then you must expose the Black Duck web service through a Port Forward.  To do this, first, get the webserver's pod name using the following command:
```
kubectl get pods -n <BLACK DUCK NAMESPACE>
```

Once you have the pod name, create the port forward with the following command:
```
kubectl port-forward <WEBSERVER_POD_NAME> 443:8443 -n <BLACK DUCK NAMESPACE>
```
The command above will ensure that traffic sent to port 443 on the local host will be forwarded to port 8443 of the webserver pod.

The Web UI can then be accessed at "http://localhost:443".

## Exposing Services Outside the Cluster

For Kubernetes users, the web UI will be accessible only from within the cluster. To make the UI accessible outside the cluster, you can use a cluster operation like port forwarding or exposing a service. See the [Exposing Black Duck Services](https://github.com/blackducksoftware/hub/wiki/Exposing-Black-Duck-Services) page for more information.  Alternatively, contact your cluster administrator for guidance.
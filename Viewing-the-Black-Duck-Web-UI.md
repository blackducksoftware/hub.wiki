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

By default, Synopsys Operator will create a load balancer that will expose your Black Duck UI outside the cluster. To get the external IP address of the Black Duck web server, run the following command:
```
kubectl get service webserver-lb -n <BLACK DUCK NAMESPACE>
```

## For More Information

For more information about exposing Black Duck services outside the cluster, see the [Exposing Black Duck Services] page.
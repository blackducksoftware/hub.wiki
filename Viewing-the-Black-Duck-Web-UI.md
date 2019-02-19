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

By default, Synopsys Operator will create both a [load balancer](https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/) and a [node port](https://kubernetes.io/docs/concepts/services-networking/service/#nodeport) that can be leveraged to view your Black Duck UI outside the cluster. 

_Load Balancer_

The preferred mechanism is to use the load balancer.  You should be able to use the load-balancer approach if you are deploying in:
* a public cloud
* a private cloud managed with a cloud provider (e.g., OpenStack)

Consult your cluster administrator to determine whether you are able to leverage a load balancer.  (Environments like MiniKube do not support load balancers.)

If you can use a load balancer, you can run the following command to get the external IP address of the Black Duck web server:
```
kubectl get service webserver-lb -n <BLACK DUCK NAMESPACE>
```

Alternatively, if you are using the Synopsys Operator console UI, the URL of the Black Duck webserver will be displayed in the console UI.

_Node Port_

If you cannot use a load balancer, you can leverage the Node Port to view the Black Duck web server outside the cluster.

A Node Port is a port opened on all nodes in your cluster; the node port for the Black Duck web server redirects to the web server all traffic sent to any node at that port.  Because the port is opened on all nodes, the URL for the web server is simply:

```
https://<IP address of any node in your cluster>:<nodeport>
```

If not running minikube/minishift, then to get the external IP address of a node, first run:
```
kubectl get nodes
```

Then, for any of the nodes, run:
```
kubectl describe node <node>
```

This will give the IP address of that node.  To get the node port value, type:
```
kubectl get service webserver-np -n <BLACK DUCK NAMESPACE>
```

The number after the colon is the node port. Combine the IP address and the port to create the URL.

Important note: If you use the node-port approach, you **must** set `PUBLIC_HUB_WEBSERVER_PORT` to the node-port value using the instructions given in the [[Common Configuration Tasks]] page.

## For More Information

For more information about exposing Black Duck services outside the cluster, see the [Exposing Black Duck Services] page.
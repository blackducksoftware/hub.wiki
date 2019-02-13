## Exposing Black Duck Services in Kubernetes and OpenShift

By default, the Black Duck services you install in a Kubernetes or OpenShift cluster will be accessible only from inside the cluster. This page describes how to make Black Duck services available outside your cluster.

Note: Because there are security considerations when exposing services, please consult your cluster administrator before exposing Black Duck services to the outside world.

## Use Cases

Generally, the two services you might want to expose are the webserver (NGINX) and the database (Postgres). Exposing NGINX will allow you to view the Black Duck web UI from outside the cluster, and exposing Postgres would allow for querying the Black Duck database from outside the cluster.

## Mechanisms

There are multiple mechanisms for exposing a service in Kubernetes/OpenShift.  Each is described, below.

#### Cloud Load Balancer

The most common way to expose a Black Duck service is via a cloud load balancer. A load balancer can be created with a command of the form: 

```
kubectl expose --namespace=default deployment webserver --type=LoadBalancer --port=443 --target-port=8443 --name=nginx-gateway
```

The above command will create a Network Load Balancer that provides a single IP address that forward all traffic to the Black Duck service. Load Balancers will work in a large cloud (like GKE) or certain AWS clusters.

#### NodePorts

You can also expose Black Duck services with a NodePort.  NodePorts open up a particular port on all the nodes in your cluster. NodePorts are a reasonable option for small clusters.  If you use this option, make sure to export `HUB_WEBSERVER_HOST` and `HUB_WEBSERVER_PORT` as needed.

```
kubectl expose --namespace=myhub deployment webserver --type=NodePort --port=443 --target-port=8443 --name=nginx-gateway
```

#### Port Forwarding

Given that Synopsys Operator sets up both Load Balancers and Node Ports, you should never need to set up Port Forwarding to access a Black Duck service. That said, there are a few isolated cases where you might want to set up port forwarding - for example, if you either disable your load balancer or suspect that your configured load balancer is not working properly.

In these limited cases, follow these instructions to set up a port forward.  (The example below shows how to expose your Black Duck web service using a port forward.)

First, get the webserver's pod name using the following command:
```
kubectl get pods -n <BLACK DUCK NAMESPACE>
```

Once you have the pod name, create the port forward with the following command:
```
kubectl port-forward <WEBSERVER_POD_NAME> 443:8443 -n <BLACK DUCK NAMESPACE>
```
The command above will ensure that traffic sent to port 443 on the local host will be forwarded to port 8443 of the webserver pod.

The Web UI can then be accessed at "http://localhost:443".

#### OpenShift routers

Your administrator can help you define a route if you're using OpenShift.  Make sure to turn on TLS passthrough if going down this road.  You will then likely access your cluster at an URL that OpenShift defined for you, available in the `Routes` UI of your OpenShift console's webapp.

## Testing an exposed Black Duck installation

To view your Black Duck services, type:

```
kubectl get services -o wide -n blackduck
```

You will see a URL like this:
```
nginx-gateway           10.99.200.3      a0145b939671d...   443:30475/TCP   2h
```

You can curl it with a command like:
```
curl --insecure https://a0145b939671d11e7a6ff12207729cdd-587604034.us-east-1.elb.amazonaws.com:443
```

And you should be able to see a result which includes an HTTP page.
```
 <!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><meta http-equiv="X-UA-Compatible" content="IE=edge"><meta name="viewport" content="width=device-width, initial-scale=1"><link rel="shortcut icon" type="image/ico" href="data:image/x-icon;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAAACXBIWXMAAC4jAAAuIwF4pT92AAA5+mlUWHRYTUw6Y29tLmFkb2JlLnhtcAAAAAAAPD94cGFja2V0IGJlZ2luPSLvu78iIGlkPSJXNU0wTXBDZWhpSHpyZVN6TlRjemtjOWQiPz4KPHg6eG1wbWV0YSB4bWxuczp4PSJhZG9iZTpuczptZXRhLyIgeDp4bXB0az0iQWRvYmUgWE1QIENvcmUgNS42LWMxMzIgNzkuMTU5Mjg0LCAyMDE2LzA0LzE5LTEzOjEzOjQwICAgICAgICAiPgogICA8cmRmOlJERiB4bWxuczpyZGY9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkvMDIvMjItcmRmLXN5bnRheC1ucyMiPgogICAgICA8cmRmOkRlc2NyaXB0aW9uIHJkZjphYm91dD0iIgogICAgICAgICAgICB4bWxuczp4bXA9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC8iCiAgICAgICAgICAgIHhtbG5zOmRjPSJodHRwOi8vcHVybC5vcmcvZGMvZWxlbWVudHMvMS4xLyIKICAgICAgICAgICAgeG1sbnM6cGhvdG9zaG9wPSJodHRwOi8vbnMuYWRvYmUuY29tL3Bob3Rvc2hvcC8xLjAvIgogICAgICAgICAgICB4bWxuczp4bXBNTT0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL21tLyIKICAgICAgICAgICAgeG1sbnM6c3RFdnQ9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZUV2ZW50IyIKICAgICAgICAgICAgeG1sbnM6dGlmZj0iaHR0cDovL25zLmFkb2JlLmNvbS90aWZmLzEuMC8iCiAgICAgICAgICAgIHhtbG5zOmV4aWY9Imh0dHA6Ly9ucy5hZG9iZS5j
```
## Scaling Black Duck in Kubernetes and OpenShift

There are two (and only two) Black Duck services that can be replicated/scaled to improve performance in Kubernetes/OpenShift:
* Job Runner
* Hub Scan

If you install Black Duck using [Synopsys Operator](https://synopsys.atlassian.net/wiki/spaces/BDLM/pages/34373652/Synopsys+Operator) (this is the recommended method), then the maximum number of Job Runners and Hub Scans will be automatically set for you (based on the Black Duck "[size](https://synopsys.atlassian.net/wiki/spaces/BDLM/pages/34242663/Black+Duck+Installation+Parameters)" parameter you specified during the install.

If you'd like to change the maximum number of services *after* you have installed Black Duck, you can either use `kubectl scale` or `kubectl edit`.

To use `kubectl scale`, use a command of the form:

```
kubectl scale --replicas=2 rc/jobrunner
kubectl scale --replicas=2 rc/hub-scan
```

To use `kubectl edit`, use a command of the form:
kubectl edit rc jobrunner
kubectl edit rc hub-scan

The `kubectl edit` commands above will launch an editor (vi by default) to edit the configurations (expressed in YAML by default). In this case, you'll need to edit the "replicas" value and save the configuration.
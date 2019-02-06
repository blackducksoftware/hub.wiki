## Upgrading and Deleting Black Duck Servers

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

#### Deleting a Black Duck Instance

To delete a Black Duck server, you can either simply press the "Delete" button on the Synopsys Operator Console UI , or you can issue a `kubectl delete blackduck <Black Duck instance name>` command from the command line. (See the [Synopsys Operator Usage Guide](https://github.com/blackducksoftware/synopsys-operator/wiki/Usage-Guide) for details.)
This page describes how to grab Black Duck images and push them into a secure registry.

First, clone the synopsys-operator repository:
```
git clone https://github.com/blackducksoftware/synopsys-operator
```

In order to push the Black Duck images to your secure registry, you must run:
```
cd download/blackduck
./blackduck-images.sh --push -r <DOCKER_REGISTRY> -p <DOCKER_PROJECT> -u <DOCKER_USER>
```

The images will now be in this directory:
```
download/blackduck/blackduck-images
```
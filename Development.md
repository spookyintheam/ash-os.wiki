Ash OS uses the standard `arch-install-scripts` for building the ISO. You need to run an Arch Linux based distribution to be able to build this project. 

## Prerequisites

The repository uses some submodules for [lunarvim](https://github.com/lunarvim/lunarvim). To clone this repository, run: 
```
git clone --recurse-submodules https://github.com/ghostx31/ash-os
```

## Building the ISO 
The ISO is built using Docker. The root of the project contains a `Dockerfile`. To build a docker container from this `Dockerfile`, run the following command:
```bash
docker build --rm -t ash-os:latest .
```
Now run the image using the following command to build the ISO:
```bash
docker run -v $(pwd)/out:/build/out --privileged ash-os:latest
```

Alternatively, a Docker image on Docker Hub also exists, which is used for building the ISO from the latest tag. To build using this Docker image, run the command:
```bash
docker run -v $(pwd)/out:/build/out spookyintheam/ash-os:latest
```

To introduce any changes to the existing build, make your changes locally, and then build and run the docker container to produce a fresh ISO. Any changes you make need to be created against the dev branch. 
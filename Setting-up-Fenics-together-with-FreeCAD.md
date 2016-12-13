# Setting up Fenics together with FreeCAD

## Anaconda

...

## Docker Image

### Introduction

Since fenics is shipped in its most recent version through a docker image,
it is useful to know how to setup a docker image which is derived from the
fenics one and which also provides the ability to compile FreeCAD.

The following description is a quick and dirty setup for the mentioned docker image.
If it does not work for you, please let us know.

### Setup a fenics docker image
...
### Writing own docker file
...
### Writing own docker run script 
(maybe this could be achieved by using the `fenicsproject` script)
...
### Setting permissions correctly
...
### Compiling FreeCAD

For compiling FreeCAD on various platforms please read the help
http://www.freecadweb.org/wiki/index.php?title=Online_Help_Toc
in the section "Developing applications for FreeCAD"

### References

* Setting up your own docker image: https://docs.docker.com/engine/tutorials/dockerimages/
* Modify your fenics docker image: http://fenics-containers.readthedocs.io/en/latest/work_flows.html#create-a-custom-image-for-my-project
* Using X11 within a docker image: http://fenics-containers.readthedocs.io/en/latest/work_flows.html#use-graphical-applications-on-linux-hosts
* Setting the right graphics cards permissions: https://forums.freebsd.org/threads/48345/
* Preventing segfault within docker by starting FreeCAD (i.e. let Qt work together with X11 forwarding in docker): http://stackoverflow.com/questions/24095968/docker-for-gui-based-environments#27162721


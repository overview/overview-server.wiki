## Dealing with Docker

Getting changes made to [overview-server](https://github.com/overview/overview-server), onto your newly deployed [overview-local](https://github.com/overview/overview-local) instance, means that you have to; 
1. update overview-server code, 
2. update the Docker images on [Docker Hub](https://hub.docker.com/r/overview), 
3. update your overview-local instance. 

### Updating overview-server
Get new code committed to overview-server, tagged, and rolled into a zip file on AWS using Overview Manage scripts.

### Updating Docker images
Overview-local relies on a number of [docker images](https://github.com/overview/overview-local/blob/master/update), which are updated from overview-local via [overview-docker](https://github.com/overview/overview-docker). 

`./release master` updates (overview-docker](https://github.com/overview/overview-docker) on GitHub, this will automatically trigger a build of [Overview Base on Docker Hub](https://hub.docker.com/r/overview/overview-base/), which should then trigger an update to all of the dependent [docker images](https://github.com/overview/overview-local/blob/master/update) required by overview-local. 

This should just work. If it doesn't, you can create an account on Docker Hub and make sure your [Docker Hub account has full access](https://docs.docker.com/docker-hub/github/) to overview-docker (through the Overview Project), and your Github has project permissions. Rerunning the release with changes should start a build in Docker Hub.  You can also manually start the Docker Hub builds of the required images, start with Overview Base as all the [other images](https://hub.docker.com/r/overview
) should kick off automatically from it.

If you have a never ending cycle of permissions issues (a bit like [this](http://stackoverflow.com/questions/35598365/automated-build-from-github-private-repositority-on-docker-hub-doesnt-work), and it refuses to build at all - I have in the past resorted to killing and recreating the Docker Hub repository. No, I have no idea either.

If you want to develop plugins for overview there is a more [detailed resource](https://github.com/overview/overview-server/wiki/Plugins-on-Docker-Hub)

### Updating overview-local instance 

[Stop, Update and Start](https://github.com/overview/overview-local/blob/master/README.md#upgrading-overview
) your overview-local instance, which should pull any changes to the docker images or the overview-local codebase. 

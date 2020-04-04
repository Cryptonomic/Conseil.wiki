# Publish Conseil to DockerHub

To publish official versions of Conseil you need be a member of the [cryptonomictech](https://hub.docker.com/u/cryptonomictech) organization on DockerHub.

There root directory of the git repo contains a `docker-publish.sh` script which performs all the necessary steps to publish an image. The release tag is generated based on the information in `BuildInfo.scala`. The script can be used also to publish images locally with ./docker-publish.sh local.
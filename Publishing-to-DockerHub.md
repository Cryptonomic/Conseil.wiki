# Publish Conseil to DockerHub

To publish official versions of Conseil you need be a member of the [cryptonomictech](https://hub.docker.com/u/cryptonomictech) organization on DockerHub.

There root directory of the git repo contains a `docker-publish.sh` script which performs all the necessary steps to publish an image with the `latest` tag. The script can be used also to publish images locally with `./docker-publish.sh local`.

Publishing with the custom tag needs to be done manually with the following steps:

1. Make sure you're logged in to DockerHub
```
docker login
```

2. Build docker image with your custom tag
```
docker build -t cryptonomictech/conseil:<CUSTOM_TAG> .
```

3. Publish the image to DockerHub
```
docker push cryptonomictech/conseil:<CUSTOM_TAG>
```
MongoDB can be pulled from [**Docker Hub**][dockerhub weblink]. It is recommended to use following command to pull ***MongoDB*** image from [**Docker Hub**][dockerhub weblink]:

```bash
docker pull mongo@sha256:6743836d42756b2ae50549b2eb4585c688fce81a243cedd152b56266c2fb3d17
```

After downloading ***MongoDB*** image from [**Docker Hub**][dockerhub weblink], ***MongoDB*** can be started using the following command:

```bash
docker run -d -p 27017:27017 --name mongodb mongo@sha256:6743836d42756b2ae50549b2eb4585c688fce81a243cedd152b56266c2fb3d17
```
[dockerhub weblink]: https://hub.docker.com/
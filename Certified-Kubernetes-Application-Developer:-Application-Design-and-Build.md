## Main 3 big tickets

1. Build image from DockerFile
2. Name and Tag images
3. Save image as OCI archives


-- Exam scenario ---
https://github.com/nigelpoulton/ckad

### build image from Dockerfiles
docker image build -t ckad:docker . <-- all files in such directory

- to verify

docker ls

### tag/Dockerfile
cd /app

**podman --help**

podman **image build -t** ckad:pluralsight **-f** /configs/Dockerfile .

- to verify

podman image ls

### image push to repo
podman image ls

podman image **tag** ckad:pluralsight **docker.io/myrepo/ckad:pluralsight**

- to verify

podman image ls


### archiving image to oci-archive
podman save --help

podman **save** **--format** oci-archive -o ckad.tar ckad:pluralsight

- to verify

ls ckad.tar



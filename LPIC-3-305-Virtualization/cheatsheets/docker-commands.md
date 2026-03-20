# Docker Command Reference

## Images

```bash
docker pull nginx:latest
docker images / docker image ls
docker image inspect nginx
docker build -t myapp:1.0 .
docker tag myapp:1.0 myapp:latest
docker push registry.example.com/myapp:1.0
docker rmi myapp:1.0
docker image prune -a          # Remove all unused images
docker save -o myapp.tar myapp:1.0
docker load -i myapp.tar
```

## Containers

```bash
docker run -d --name web nginx
docker run -it ubuntu:22.04 /bin/bash
docker run --rm alpine echo "hello"
docker run -p 8080:80 -d nginx
docker run -v mydata:/app/data -d nginx
docker run --memory 512m --cpus 0.5 nginx

docker ps / docker ps -a
docker start web
docker stop web             # Graceful (SIGTERM)
docker kill web             # Immediate (SIGKILL)
docker restart web
docker rm web               # Must be stopped
docker rm -f web            # Force remove
docker container prune      # Remove all stopped

docker exec -it web bash
docker logs -f web
docker stats web
docker inspect web
docker cp web:/etc/nginx/nginx.conf .
```

## Networking

```bash
docker network ls
docker network create mynet
docker network create --subnet 172.20.0.0/16 mynet
docker network connect mynet mycontainer
docker network inspect bridge
docker network rm mynet
docker network prune
```

## Volumes

```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker volume rm mydata
docker volume prune
```

## Docker Compose

```bash
docker compose up -d
docker compose down
docker compose down -v          # Also remove volumes
docker compose ps
docker compose logs -f
docker compose exec web bash
docker compose build
docker compose pull
docker compose restart web
docker compose scale web=3      # Scale service
```

## Dockerfile Key Instructions

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Base image |
| `RUN` | Execute during build |
| `COPY` | Copy local files |
| `ADD` | Copy + extract tarballs + fetch URLs |
| `ENV` | Set environment variable |
| `ARG` | Build-time variable |
| `WORKDIR` | Set working directory |
| `EXPOSE` | Document port (no actual publishing) |
| `VOLUME` | Declare mount point |
| `USER` | Set runtime user |
| `CMD` | Default command (overridable) |
| `ENTRYPOINT` | Main executable (CMD becomes its args) |
| `HEALTHCHECK` | Container health check command |
| `LABEL` | Metadata key=value |

## Security Flags

```bash
docker run --read-only nginx
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE nginx
docker run --security-opt no-new-privileges nginx
docker run --security-opt apparmor=myprofile nginx
docker run --security-opt seccomp=seccomp.json nginx
docker run --user 1000:1000 nginx
```

## Registry

```bash
docker login registry.example.com
docker logout
docker search nginx
docker pull registry.example.com/myimage:tag
docker push registry.example.com/myimage:tag

# Run local registry
docker run -d -p 5000:5000 --name registry registry:2
docker tag myapp:1.0 localhost:5000/myapp:1.0
docker push localhost:5000/myapp:1.0
```

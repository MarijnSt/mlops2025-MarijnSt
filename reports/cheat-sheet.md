# Cheat sheets and checklists

- Student name: NAME
- GitHub repo: URL

## Basic commands

| Task              | Command           |
| :---------------- | :---------------- |
| Change directory  | `cd DIRECTORY`    |
| List files        | `ls -l`           |
| Create directory  | `mkdir DIRECTORY` |
| Create empty file | `touch FILE`      |
| Copy file         | `cp FILE DEST`    |
| Move file         | `mv FILE DEST`    |

## Docker commands

| Task                              | Command                 |
| :-------------------------------- | :---------------------- |
| List all containers               | `docker ps -a`          |
| List all images                   | `docker images`         |
| Stop a container                  | `docker stop CONTAINER` |
| Remove a container                | `docker rm CONTAINER`   |
| Remove multiple containers                | `docker rm CONTAINER1 CONTAINER2`   |
| Pull an image from docker hub     | `docker pull IMAGE:TAG` |
| Build image from dockerfile       | `docker build -t NAME REL_PATH_TO_DOCKERFILE` |
| Build image from dockerfile with tag       | `docker build -t NAME:TAG REL_PATH_TO_DOCKERFILE` |
| Run image to create container (detached)     | `docker run --name CONTAINER --p HOST_PORT:CONTAINER_PORT -d IMAGE` |
| Run image to create container with tag     | `docker run --name CONTAINER --p HOST_PORT:CONTAINER_PORT -d IMAGE:TAG` |
| Run image to create container and remove container when stopped     | `docker run --name CONTAINER --p HOST_PORT:CONTAINER_PORT --rm IMAGE:TAG` |
| Run image to create container and use volumes     | `docker run --name CONTAINER --p HOST_PORT:CONTAINER_PORT --rm -v ABSOLUTE_PATH_HOST_FOLDER:CONTAINER_FOLDER -v ANON_VOL IMAGE:TAG` |
| Start an existing container     | `docker start CONTAINER` |
| Remove an image     | `docker image rm IMAGE` |
| Force remove an image     | `docker image rm IMAGE -f` |
| Delete all images, containers and volumes     | `docker system prune -a -v` |
| Build images and containers from docker compose     | `docker compose up` |
| Removing container with compose (image and volumes remain)     | `docker compose down` |
| Removing container, image and volumes with compose     | `docker compose down --rmi all -v` |
| Tag an existing image     | `docker tag IMAGE NAMESPACE/REPO:TAG` |

## Git workflow

Simple workflow for a personal project without other contributors:

| Task                                         | Command                   |
| :------------------------------------------- | :------------------------ |
| Current project status                       | `git status`              |
| Select files to be committed                 | `git add FILE...`         |
| Commit changes to local repository           | `git commit -m 'MESSAGE'` |
| Push local changes to remote repository      | `git push`                |
| Pull changes from remote repository to local | `git pull`                |
| Create new branch                            | `git branch NAME`         |
| Merge branch (into active branch)            | `git merge BRANCH`        |

## Checklist network configuration

1. Is the IP address correct? `ip a`
2. Is the router/default gateway correct? `ip r -n`
3. Is a DNS-server available? `cat /etc/resolv.conf`

---
title: 处理容器中的用户
date: 2026-12-17 21:37:32
tags:
  - container
categories:
---

## 在容器中使用特定用户
```bash
docker run --rm -it -u 8000:8000 ubuntu
```
`ubuntu` 默认带 __ubuntu__ 用户（1000:1000）。并没有 8000:8000 的用户（也没有用户名和 __HOME__ ）。

## 在容器中新建用户
```bash
docker run --name foo -it ubuntu
groupadd -g 8000 billd
useradd -m -u 8000 -g 8000 -s /bin/bash -c 'Bill Dong' billd
su - billd

docker exec -it -u billd:billd -w /home/billd foo bash
```

## 在镜像中新建用户
```Dockerfile
FROM ubuntu

ARG UID=8000
ARG GID=8000
ARG UNAME=billd
ARG FULL_NAME="Bill Dong"

RUN \
    groupadd -g ${GID} ${UNAME} && \
    useradd -m -u ${UID} -g ${GID} -s /bin/bash -c "${FULL_NAME}" ${UNAME}
USER ${UID}:${GID}
WORKDIR /home/${UNAME}
```
```bash
docker build -t myubuntu .
docker run --rm -it myubuntu
```

## 在 entrypoint 新建用户 + compose
需要准备 entrypoint.sh ，类似上面新建用户。 compose 时传入用户 id 。

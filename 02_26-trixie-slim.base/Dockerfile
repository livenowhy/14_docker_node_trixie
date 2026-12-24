FROM crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/node:26-trixie-slim
LABEL description="node vue 镜像 基于 node:26-trixie-slim"

RUN /bin/sh -c set -ex; apt-get update; apt-get install -y --no-install-recommends vim git ; rm -rf /var/lib/apt/lists/*


EXPOSE 3000
EXPOSE 4000-4020

RUN mkdir /share
WORKDIR /share

ADD run-server.sh /share/run-server.sh
RUN chmod +x /share/run-server.sh
CMD ["/share/run-server.sh"]

# crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/node:26-trixie-slim.base

# notes: 该镜像是公开镜像-不得存放任何敏感信息

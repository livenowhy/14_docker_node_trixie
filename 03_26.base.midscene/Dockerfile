FROM crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/node.trixie:26.base

RUN npm install -g pnpm@9.3.0 \
    && pnpm config set registry https://registry.npmmirror.com \
    && pnpm config set store-dir /root/.local/share/pnpm/store

WORKDIR /share/midscene

# 只拷清单，命中缓存；需与 pnpm-workspace.yaml 的 apps/*、packages/* 一一对应
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/*/package.json ./apps/
COPY packages/*/package.json ./packages/

# 仅预下载依赖到 pnpm store，跳过 prepare(husky + nx build) 与依赖安装脚本
ENV HUSKY=0
RUN pnpm install --frozen-lockfile --ignore-scripts

# crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/node.trixie:26.base.midscene

# notes: 该镜像是公开镜像-不得存放任何敏感信息

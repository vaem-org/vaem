FROM node:26.14.0-alpine AS build

RUN npm i -g corepack && corepack enable

ENV NUXT_PUBLIC_API_URL='${NUXT_PUBLIC_API_URL}'
ENV NUXT_PUBLIC_EMBED_URL='${NUXT_PUBLIC_EMBED_URL}'
ENV NUXT_PUBLIC_SHOW_DOWNLOADS='${NUXT_PUBLIC_SHOW_DOWNLOADS}'

RUN mkdir -p /build/embed-ui && \
    wget -q -O - 'https://github.com/vaem-org/embed-ui/tarball/3e1a29eb28ad58ded1403179473796a9d2f1edb3' | \
    tar zxv -C /build/embed-ui --strip-components=1

WORKDIR /build/embed-ui

ENV NUXT_APP_BASE_URL=/embed/
RUN pnpm install && pnpm generate

RUN mkdir -p /build/admin-ui && \
    wget -q -O - 'https://github.com/vaem-org/admin-ui/tarball/f2a99df1e5edc6a632f05e87bcbdc12c46177aed' | \
    tar zxv -C /build/admin-ui --strip-components=1

WORKDIR /build/admin-ui

ENV NUXT_APP_BASE_URL=/admin/

RUN pnpm install && pnpm generate
FROM nginx:1.31.9-alpine

ADD ./nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /build/admin-ui/dist /usr/share/nginx/html/admin
COPY --from=build /build/embed-ui/dist /usr/share/nginx/html/embed

ADD ./update-variables.sh /docker-entrypoint.d/update-variables.sh

FROM nginx:1.31.11-alpine@sha256:25a0ee122bb000ec1286aa01f6dd34c8e01fb1a2c730e723398c513093cdc2c8

ARG CACHE_BUST_VERSION=dev

COPY . /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

RUN find /usr/share/nginx/html -maxdepth 1 -type f \( -name 'index.html' -o -name 'service-worker.js' \) -exec   sed -i "s/__CACHE_BUST_VERSION__/${CACHE_BUST_VERSION}/g" {} +

ARG BUILD_FROM=alpine:3.24

# Build stage
FROM ${BUILD_FROM} AS build
WORKDIR /app

RUN apk add --no-cache git nodejs npm

ARG RETHINK_REPO=https://github.com/no5tyle/rethink.git
ARG RETHINK_REF=cf62ab98c68198e16c73a6408d958c5c54f70210

RUN git init . \
    && git remote add origin "${RETHINK_REPO}" \
    && git fetch --depth 1 origin "${RETHINK_REF}" \
    && git checkout FETCH_HEAD \
    && npm ci --ignore-scripts \
    && GIT_REVISION="${RETHINK_REF}" npm run build \
    && npm prune --omit=dev

# Production stage
FROM alpine:3.24 AS runtime
WORKDIR /app

RUN apk upgrade --no-cache \
    && apk add --no-cache nodejs ca-certificates \
    && addgroup -S app \
    && adduser -S -G app app

COPY --from=build /app/package.json /app/package-lock.json ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY --from=build /app/config.jsonc /app/config.json

RUN mkdir -p /app/data

EXPOSE 443 8883 1884 46030 47878 44401
ENTRYPOINT []
CMD ["sh", "-c", "if [ -n \"$RETHINK_HASSIO_OPTIONS\" ]; then exec node dist/rethink-cloud.js; fi; [ -f /app/data/config.json ] || cp /app/config.json /app/data/config.json; exec node dist/rethink-cloud.js /app/data/config.json"]

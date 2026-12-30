# syntax=docker/dockerfile:1.7

# ---- build the static SPA -------------------------------------------------------------
FROM node:24.22.1-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --no-audit --no-fund
COPY . .
# Set to "false" to hide the demo-account shortcuts on the sign-in page.
ARG VITE_DEMO_MODE=true
ENV VITE_DEMO_MODE=${VITE_DEMO_MODE}
RUN npm run build
# Pre-compress text assets once at the highest level, so nginx (gzip_static) never has to.
RUN find dist -type f \( -name '*.js' -o -name '*.css' -o -name '*.svg' -o -name '*.html' \
        -o -name '*.txt' \) -size +1k -exec gzip -9 -k -n {} +

# ---- serve with unprivileged nginx (runs as uid 101, listens on 8080) -----------------
# The official image starts as root: drop its `user` line and keep the pid and temp files
# in /tmp, so it runs as uid 101 on a read-only root file system.
FROM nginx:1.30.9-alpine3.24 AS runtime
RUN apk upgrade --no-cache \
    && sed -i -e '/^user /d' -e 's,^pid .*,pid /tmp/nginx.pid;,' \
        -e 's,^http {,http {\n    client_body_temp_path /tmp/client_temp;\n    proxy_temp_path /tmp/proxy_temp;\n    fastcgi_temp_path /tmp/fastcgi_temp;\n    uwsgi_temp_path /tmp/uwsgi_temp;\n    scgi_temp_path /tmp/scgi_temp;,' \
        /etc/nginx/nginx.conf
USER 101
COPY nginx/default.conf /etc/nginx/conf.d/default.conf
COPY nginx/security-headers.conf /etc/nginx/snippets/security-headers.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
    CMD ["wget", "-q", "-O", "/dev/null", "http://127.0.0.1:8080/healthz"]

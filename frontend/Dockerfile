FROM node:22.24.0-bookworm-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.30.6-alpine

COPY --from=build /app/dist/hts /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

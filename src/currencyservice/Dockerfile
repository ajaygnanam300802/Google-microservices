FROM node:20-alpine AS builder
RUN apk add --update --no-cache python3 make g++
WORKDIR /app
COPY package*.json .
RUN npm install --omit=dev

FROM node:20-alpine AS without-grpc-health-probe-bin
WORKDIR /app
COPY --from=builder /app .
COPY . .
EXPOSE 7000
ENTRYPOINT ["node", "server.js"]

FROM without-grpc-health-probe-bin
ENV GRPC_HEALTH_PROBE_VERSION=v0.4.18
RUN wget -qO/bin/grpc_health_probe https://github.com/grpc-ecosystem/grpc-health-probe/releases/download/${GRPC_HEALTH_PROBE_VERSION}/grpc_health_probe-linux-amd64 && \
    chmod +x /bin/grpc_health_probe

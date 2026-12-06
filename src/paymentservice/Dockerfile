FROM node:20-alpine AS builder
RUN apk add --update --no-cache python3 g++ make
WORKDIR /app
COPY package*.json ./
RUN npm install --only=production

FROM node:20-alpine AS without-grpc-health-probe-bin
COPY --from=builder /app/node_modules ./node_modules
COPY . .
EXPOSE 50051
ENTRYPOINT ["node", "index.js"]

FROM without-grpc-health-probe-bin
ENV GRPC_HEALTH_PROBE_VERSION=v0.4.18
RUN wget -qO/bin/grpc_health_probe https://github.com/grpc-ecosystem/grpc-health-probe/releases/download/${GRPC_HEALTH_PROBE_VERSION}/grpc_health_probe-linux-amd64 && \
    chmod +x /bin/grpc_health_probe

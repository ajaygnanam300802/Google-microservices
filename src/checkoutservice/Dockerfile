FROM golang:1.20.4-alpine AS builder
RUN apk add --no-cache ca-certificates
RUN apk add build-base
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o ./server .

FROM alpine:3.23 AS without-grpc-health-probe-bin
RUN apk add --no-cache ca-certificates
WORKDIR /run
COPY --from=builder /app/server /run/service
EXPOSE 5050
ENTRYPOINT ["/run/service"]

FROM without-grpc-health-probe-bin
ENV GRPC_HEALTH_PROBE_VERSION=v0.4.18
RUN wget -qO/bin/grpc_health_probe https://github.com/grpc-ecosystem/grpc-health-probe/releases/download/${GRPC_HEALTH_PROBE_VERSION}/grpc_health_probe-linux-amd64 && \
    chmod +x /bin/grpc_health_probe
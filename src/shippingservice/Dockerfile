FROM golang:1.20.4-alpine@sha256:ee2f23f1a612da71b8a4cd78fec827f1e67b0a8546a98d257cca441a4ddbebcb AS builder
RUN apk add --no-cache ca-certificates git
RUN apk add build-base
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
ARG SKAFFOLD_GO_GCFLAGS
RUN go build -gcflags="${SKAFFOLD_GO_GCFLAGS}" -o ./server .

FROM alpine:3.21.10 AS without-grpc-health-probe-bin
RUN apk add --no-cache ca-certificates
WORKDIR /app
COPY --from=builder /src/server /app/shippingservice
EXPOSE 50051
ENTRYPOINT ["/app/shippingservice"]

FROM without-grpc-health-probe-bin
RUN GRPC_HEALTH_PROBE_VERSION=v0.3.6 && \
    wget -qO/bin/grpc_health_probe https://github.com/grpc-ecosystem/grpc-health-probe/releases/download/${GRPC_HEALTH_PROBE_VERSION}/grpc_health_probe-linux-amd64 && \
    chmod +x /bin/grpc_health_probe
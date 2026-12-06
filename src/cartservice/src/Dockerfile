FROM mcr.microsoft.com/dotnet/sdk:10.0 AS builder
WORKDIR /app
COPY cartservice.csproj .
RUN dotnet restore cartservice.csproj -r linux-x64
COPY . .
RUN dotnet publish cartservice.csproj -c release -o /app/server --no-restore

FROM mcr.microsoft.com/dotnet/runtime-deps:7.0.4-alpine3.16-amd64 AS without-grpc-health-probe-bin
WORKDIR /app
COPY --from=builder /app/server .
EXPOSE 7070
USER $APP_UID
ENTRYPOINT ["/app/server"]


FROM without-grpc-health-probe-bin
USER root
ENV GRPC_HEALTH_PROBE_VERSION=v0.4.18
RUN wget -qO/bin/grpc_health_probe https://github.com/grpc-ecosystem/grpc-health-probe/releases/download/${GRPC_HEALTH_PROBE_VERSION}/grpc_health_probe-linux-amd64 && \
    chmod +x /bin/grpc_health_probe
USER $APP_UID
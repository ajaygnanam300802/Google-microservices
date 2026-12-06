FROM python:3.12.8-alpine AS builder
WORKDIR /app
RUN apk update && apk add --no-cache wget g++ linux-headers
ENV GRPC_HEALTH_PROBE_VERSION=v0.4.18
RUN wget -qO/bin/grpc_health_probe https://github.com/grpc-ecosystem/grpc-health-probe/releases/download/${GRPC_HEALTH_PROBE_VERSION}/grpc_health_probe-linux-amd64 && \
    chmod +x /bin/grpc_health_probe
COPY requirements.txt .
RUN pip install --prefix="/install" -r requirements.txt

FROM python:3.12.8-alpine AS without-grpc-health-probe-bin
COPY --from=builder /app /usr/local/lib/python3.10/
COPY locustfile.py .
ENTRYPOINT ["python", "locustfile.py"]

FROM without-grpc-health-probe-bin
COPY --from=builder /bin/grpc_health_probe /bin/grpc_health_probe
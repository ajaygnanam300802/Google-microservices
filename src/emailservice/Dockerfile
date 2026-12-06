FROM python:3.10-slim AS builder
RUN apt-get -qq update && apt-get install -y --no-install-recommends  wget g++ && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install -r requirements.txt
ENV GRPC_HEALTH_PROBE_VERSION=v0.4.18
RUN wget -qO/bin/grpc_health_probe https://github.com/grpc-ecosystem/grpc-health-probe/releases/download/${GRPC_HEALTH_PROBE_VERSION}/grpc_health_probe-linux-amd64 && \
    chmod +x /bin/grpc_health_probe


FROM python:3.10-slim AS without-grpc-health-probe-bin
WORKDIR /app
COPY --from=builder /usr/local/lib/python3.10/ /usr/local/lib/python3.10/
COPY . .
EXPOSE 8080
ENTRYPOINT ["python", "email_server.py"]

FROM without-grpc-health-probe-bin
COPY --from=builder /bin/grpc_health_probe /bin/grpc_health_probe
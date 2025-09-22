FROM grafana/loki:latest
COPY loki-config.yml /etc/loki/local-config.yml
ENTRYPOINT ["/usr/bin/loki"]
CMD ["--config.file=/etc/loki/local-config.yml"]
FROM prom/prometheus:latest

# Copy in our scrape config
COPY prometheus.yml /etc/prometheus/prometheus.yml

# Run as root so /prometheus volume is writable
USER root

EXPOSE 9090

ENTRYPOINT ["/bin/prometheus"]
CMD ["--config.file=/etc/prometheus/prometheus.yml", "--storage.tsdb.path=/prometheus", "--storage.tsdb.retention.time=30d", "--web.enable-lifecycle", "--log.level=info"]
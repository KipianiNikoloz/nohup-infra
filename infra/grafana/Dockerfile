FROM grafana/grafana:latest

# Copy custom config
COPY grafana.ini /etc/grafana/grafana.ini

# Copy provisioning files (datasources + dashboards)
COPY provisioning /etc/grafana/provisioning

# Expose default Grafana port
EXPOSE 3000

# Start Grafana
CMD ["/run.sh"]

FROM grafana/grafana:latest

RUN grafana cli plugins install grafana-mqtt-datasource

# Copy provisioning configs
COPY provisioning/datasources /etc/grafana/provisioning/datasources
# COPY provisioning/dashboards /etc/grafana/provisioning/dashboards

# Copy actual dashboard JSONs into the dashboards folder
# COPY dashboards /var/lib/grafana/dashboards

# Optional: custom grafana.ini to set default home dashboard
# COPY grafana.ini /etc/grafana/grafana.ini

# Expose Grafana's default port
EXPOSE 3000

# Run Grafana
CMD ["/run.sh"]

/root/monitoring_server

# SERVER MONITORING
This repository contains configuration files ('.yml') to deploy a lightweight server monitoring infrastructure using Docker.

# Stack Components
PROMETHEUS - Time-series database used to collect and store system metrics.
GRAFANA - Analytics and visualization platform to build interactive dashboard.
NODE EXPORTER - Hardware and OS metrics ecporter for Linux kernels (CPU, RAM, DISK).

#Getting Started
Make sure you have Docker and Docker Compose installer on your host system. To spin up the environment, run:

'''bash docker compose up -d'''

Default Ports & Access
Once the containers are healthy, you can access the web interfaces via your browser:
PROMETHEUS DASHBOARD 'http://<your-server-ip>:9090'
GRAFANA DASHBOARD 'http://<your-server-ip>:3000'

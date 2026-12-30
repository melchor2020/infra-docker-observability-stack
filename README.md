# infra-docker-observability-stack

[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Grafana](https://img.shields.io/badge/Grafana-Observability-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

**EN:** Production-ready observability, reverse proxy, and database stack built with **Docker Compose**, paired with technical papers on High Availability (HA), 45% MTTR reduction, and Linux server hardening.

**ES:** Stack de observabilidad, proxy inverso y base de datos listo para producción con **Docker Compose**, acompañado de *papers* técnicos sobre Alta Disponibilidad (HA), reducción de MTTR en un 45% y hardening de servidores Linux.  

---

## Arquitectura / Architecture

```mermaid
flowchart LR
    U[User / Client] -->|HTTP/HTTPS :80/:443| N[Nginx Reverse Proxy]
    N -->|/grafana/| G[Grafana Dashboards :3000]
    N -->|/prometheus/| P[Prometheus Server :9090]
    P -->|Scrape Metrics| NE[Node Exporter :9100]
    P -->|Scrape Metrics| CA[cAdvisor :8080]
    G -->|Data Source| P
    G -->|Data Source| PG[(PostgreSQL 16)]

```
## Servicios incluidos / Included Services

| Services/Servicio | Internal Port/Puerto Interno | Description/Descripción | File backup/Archivo de respaldo |
| :--- | :--- | :--- | :--- |
| **Nginx** | `80` | Reverse proxy and HTTP entry point/Proxy inverso y punto de entrada HTTP | `nginx/nginx.conf` |
| **Grafana** | `3000` | Display metrics and dashboards/Visualización de métricas y tableros | `docker-compose.yml` |
| **Prometheus** | `9090` | Collect metrics and alert rules/Recolección de métricas y reglas de alerta | `prometheus/prometheus.yml`, `alerts/alert_rules.yml` |
| **Node Exporter** | `9100` | CPU, RAM, disk, and host network metrics/Métricas de CPU, RAM, disco y red del host | `docker-compose.yml` |
| **cAdvisor** | `8080` | Real-time consumption per container/Consumo en tiempo real por contenedor | `docker-compose.yml` |
| **PostgreSQL 16** | `5432` | Persistent relational database/Base de datos relacional persistente | `docker-compose.yml`, `.env.example` |

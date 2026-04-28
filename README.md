# 🚀 Observability Stack with Prometheus, Grafana & Alertmanager

> Production-style observability stack using Prometheus, Grafana, Node Exporter, and Alertmanager & fully containerized with Docker Compose.

---

## 📌 Overview

This project demonstrates how to build a **complete monitoring and alerting pipeline** for system metrics in a cloud native environment.

It includes:

* Metrics collection using Prometheus
* System level monitoring via Node Exporter
* Visualization using Grafana
* Alerting using Alertmanager

---

## 🧠 Architecture

```
Node Exporter → Prometheus → Alertmanager
                      ↓
                   Grafana
```

---

## ⚙️ Tech Stack

* Docker & Docker Compose
* Prometheus
* Grafana
* Node Exporter
* Alertmanager

---

## 🚀 Getting Started

### 1. Clone the repository

```
git clone https://github.com/angelakandie/Prometheus-monitoring-stack-on-docker-compose.git
cd Prometheus-monitoring-stack-on-docker-compose
```

---

### 2. Start the stack

```
docker compose up -d
```

---

### 3. Access services

* Prometheus → http://localhost:9090
* Grafana → http://localhost:3000
* Alertmanager → http://localhost:9093

---

## 📊 Grafana Setup

1. Login:

   * Username: `admin`
   * Password: `admin`
Change your credentials after first log in

2. Add Prometheus data source:

   * URL: `http://prometheus:9090`

3. Import dashboard:

   * Dashboard ID: **1860** (Node Exporter Full)

---

## 🚨 Alerting

Alert rules are defined in:

```
alerts.yml
```

### Implemented Alerts:

* High CPU usage
* Low memory

Alertmanager handles alert routing and state management.

---

## 📸 Live Demo

### 📊 Grafana Dashboard

![Grafana Dashboard](./screenshots/grafana-dashboard.png)

---

### 🚨 Prometheus Alert Firing

![Prometheus Alert](./screenshots/prometheus-alert.png)

---

### 🔔 Alertmanager View

![Alertmanager](./screenshots/alertmanager.png)

---

## 📁 Project Structure

```
.
├── docker-compose.yml
├── prometheus.yml
├── alerts.yml
├── alertmanager.yml
├── screenshots/
└── README.md
```

---

## 🔍 Key Features

* End-to-end observability pipeline
* Real-time metrics collection
* Alerting with Prometheus & Alertmanager
* Grafana dashboard visualization
* Containerized deployment with Docker Compose
* Persistent storage for Grafana

---

## 🧠 Key Learnings

* Designing monitoring pipelines
* Writing Prometheus alerting rules
* Debugging containerized service communication
* Understanding observability vs monitoring

---

## 🏗️ Future Improvements

* Slack/email/webhook alert integration
* Kubernetes deployment
* OpenTelemetry integration for tracing
* Long-term storage using Thanos

---

## 👩🏽‍💻 Author

**Angela Kandie**

*  Service Observability Engineer

🔗 https://linkedin.com/in/angela-kandie

---

## ⭐ Why This Project Matters

This project demonstrates my practical experience in:

* Observability engineering
* Monitoring and alerting systems
* DevOps and SRE practices
* Cloud-native tooling

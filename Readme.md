# Phase V: Advanced Cloud Deployment - Todo AI App

## Overview
Phase V upgrades the Todo AI app into a **cloud-native, event-driven microservices platform** using **Kubernetes, Kafka, and Dapr**.  
Focus: **Advanced features + Infrastructure + Deployment**. No new app code pushed.

---

## Core Features
- Recurring Tasks & Reminders  
- Audit Logs for all operations  
- Real-time multi-client sync  
- Event-driven via Kafka (`task-events`, `reminders`, `task-updates`)  
- Dapr for Pub/Sub, State, Cron, Secrets, Service Invocation  

---

## Deployment

**Local (Minikube + Dapr)**  
```bash
minikube start
dapr init -k
kubectl apply -f dapr-components/
dapr run --app-id backend --app-port 8000 -- uvicorn main:app --reload
Cloud (AKS/GKE/OKE)

Dapr + Kafka (Redpanda or Strimzi)

CI/CD via GitHub Actions

Monitoring & Logging configured

Architecture (Text Diagram)
Frontend Pod + Dapr
Backend Pod + Dapr
Notification Pod + Dapr
Kafka Cluster: task-events, reminders, task-updates
Neon DB
Dapr Components: kafka-pubsub, state.postgresql, dapr-jobs, kubernetes-secrets
Event Flow:
Task → Kafka → Audit / Recurring / Notification → Clients

Spec-Driven Development
Uses AGENTS.md + Spec-KitPlus + Claude Code

Every task validated via spec before implementation

No freestyle coding
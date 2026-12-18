# Hari's Multicuisine Restaurant - Enterprise Microservices & GitOps Platform

Production-grade, resilient, event-driven restaurant management system running on Kubernetes (Minikube). Built with Flask REST APIs, Nginx UI, MySQL StatefulSet persistence, Kafka/Zookeeper event streaming, packaged cleanly with Helm Charts, and automated end-to-end via Argo CD GitOps continuous delivery.

> **Core Architecture & Delivery Stack:**  
> Python Flask (Backend API) • Nginx Alpine (Frontend UI & Static Assets) • MySQL 8.0 (Persistent StatefulSet) • Apache Kafka & Zookeeper (Decoupled Event Backbone) • Python Consumer Worker (Async Ledger Daemon) • Helm v3 (Package Manager) • Argo CD (GitOps Declarative Reconciler).

---

## 1. High-Level System Architecture Overview

Traffic flows from the browser through Nginx NodePort, hits the Flask REST layer, persists to MySQL, produces payment events onto Apache Kafka, and streams real-time updates directly to console logs via an autonomous daemon consumer.

```text
+---------------------------------------------------------------------------------------------------+
|                                  USER BROWSER / CLIENT TERMINAL                                   |
|                          URL: http://127.0.0.1:<NodePort> (e.g. 30080)                            |
+---------------------------------------------------------------------------------------------------+
                                                  |
                                                  v
+---------------------------------------------------------------------------------------------------+
|                                KUBERNETES CLUSTER (MINIKUBE / K8S)                                |
|                                                                                                   |
|  +---------------------------+          +------------------------------------------------------+  |
|  |     FRONTEND SERVICE      |          |                   BACKEND SERVICE                    |  |
|  |     (NodePort 30080)      |          |                   (ClusterIP 5000)                   |  |
|  +---------------------------+          +------------------------------------------------------+  |
|                |                                                   ^                              |
|                v                                                   | Proxy /api requests          |
|  +---------------------------+         Reverse Proxy               |                              |
|  |      FRONTEND PODS        | ------------------------------------+                              |
|  |  (Nginx Alpine Server)    |                                                                    |
|  |  - HTML / JS / CSS Assets |                                                                    |
|  |  - 5% GST Modal UI Logic  |                                                                    |
|  +---------------------------+                                                                    |
|                                                                                                   |
|  +---------------------------------------------------------------------------------------------+  |
|  |                                     BACKEND PODS                                            |  |
|  |                                  (Python Flask API)                                         |  |
|  |  - GET  /api/menu (Category filtering: starters, main_course, snacks, beverages)            |  |
|  |  - GET  /api/analytics/daily-summary (Revenue & Top dish metrics)                           |  |
|  |  - POST /api/orders/pay (5% GST calculation, MySQL write, Kafka Producer)                   |  |
|  +---------------------------------------------------------------------------------------------+  |
|                  |                                                           |                    |
|      Writes Bill |                                            Produces Event |                    |
|      Transaction |                                         to order-payments |                    |
|                  v                                                           v                    |
|  +-------------------------------+                       +-------------------------------------+  |
|  |     MYSQL HEADLESS SERVICE    |                       |            KAFKA SERVICE            |  |
|  |        (ClusterIP None)       |                       |           (ClusterIP 9092)          |  |
|  +-------------------------------+                       +-------------------------------------+  |
|                  |                                                           |                    |
|                  v                                                           v                    |
|  +-------------------------------+                       +-------------------------------------+  |
|  |       MYSQL STATEFULSET       |                       |          KAFKA STATEFULSET          |  |
|  |       (mysql-0, Port 3306)    |                       |         (kafka-0, Port 9092)        |  |
|  |  - menu_items catalog         |                       |   Kafka Broker (Manages Partitions) |  |
|  |  - orders (Status: PAID)      |                       +-------------------------------------+  |
|  |  - payments (5% GST breakdown)|                                           ^                    |
|  |  - PersistentVolumeClaim      |                                           | Manages Metadata   |
|  +-------------------------------+                       +-------------------------------------+  |
|                  ^                                       |            ZOOKEEPER POD            |  |
|                  | Updates DB status                     |       (zookeeper, Port 2181)        |  |
|                  | to PAID after read                    +-------------------------------------+  |
|                  |                                                           |                    |
|                  |                                            Consumes Event |                    |
|                  |                                         from order-payments                    |
|                  |                                                           v                    |
|  +---------------------------------------------------------------------------------------------+  |
|  |                                  PAYMENT CONSUMER POD                                       |  |
|  |                        (Python Daemon Worker - Connection Pool)                             |  |
|  |  - KafkaConsumer ('order-payments' topic)                                                  |  |
|  |  - Commits offsets to Kafka on DB write                                                      |  |
|  |  - Prints real-time formatted receipt to PowerShell console                                 |  |
|  +---------------------------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------------------------------+
                                                  ^
                                                  | Watches Git & Reconciles
                                                  |
+---------------------------------------------------------------------------------------------------+
|                                  ARGO CD GITOPS ENGINE (argocd)                                   |
|   Repo: https://github.com/hari930531/HARI-S-MULTICUISINE-RESTAURANT-PROJECT.git                  |
|   Path: helm/restaurant-chart  | Target: in-cluster default  | Self-Heal: true  | Prune: true      |
+---------------------------------------------------------------------------------------------------+
```

---

## 2. Complete Runbook: Execution from Scratch to GitOps Sync

### Step 1: Start Cluster & Verify Status

```bash
# Start Minikube cluster using Docker driver
minikube start --driver=docker

# Verify node availability
kubectl get nodes
```

### Step 2: Build Images & Load into Minikube

```bash
# Build updated backend, consumer, and frontend v1.1 (with filter coffee fix)
docker build -t restaurant-backend:v1.0 ./backend
docker build -t restaurant-payment-consumer:v1.0 ./consumer
docker build -t restaurant-frontend:v1.1 ./frontend

# Load images directly into Minikube cache
minikube image load restaurant-backend:v1.0
minikube image load restaurant-payment-consumer:v1.0
minikube image load restaurant-frontend:v1.1
```

### Step 3: Deploy Helm Chart

```bash
# Deploy all tiers using single Helm chart command
helm upgrade --install haris-restaurant ./helm/restaurant-chart

# Seed database schema & menu items catalog into MySQL pod
Get-Content database\schema.sql | kubectl exec -i mysql-0 -- mysql -u restaurant_user -pAdmin@123 restaurant_db
```

### Step 4: Launch Web UI & Consumer Real-Time Log Stream

```bash
# Terminal 1: Stream Kafka payment consumer receipts
kubectl logs -f -l app=payment-consumer

# Terminal 2: Expose frontend to web browser
minikube service frontend-service-nodeport
```

### Step 5: Setup Argo CD GitOps Continuous Delivery

```bash
# Apply Argo CD Application custom resource
kubectl apply -f argocd-application.yaml

# Port forward Argo CD dashboard server to localhost:8080
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

---

## 3. Folder-by-Folder Breakdown & Operational Explanations

### Folder 1: `/frontend`

Client Presentation Layer. Handles dish display, region filtering, shopping tray computations, Indian GST split modal, and reverse proxy routing to Flask backend.

```text
+------------------------------------------------------------------------------------------+
|                              FRONTEND OPERATIONAL FLOW                                   |
|                                                                                          |
|   [ assets/images/ ]                                                                     |
|    - filter-coffee.jpg                                                                   |
|    - biryani, dosa...                                                                    |
|           |                                                                              |
|           v                                                                              |
|   [ index.html + style.css ] <----> [ app.js ] <----------------> [ Nginx Web Server ]   |
|   (Catalog UI / Cart Modal)         (Cart Math, 5% GST Calc)      (Serves static files,  |
|                                                                    Proxies /api to Flask)|
+------------------------------------------------------------------------------------------+
```

* `frontend/assets/images/`: Contains all high-res dish photos, including `filter-coffee.jpg` (referenced by database column `image_url`).
* `frontend/index.html`: Semantic layout featuring live header analytics, real-time clock, category filters (Madurai, Kerala, Andhra, North Indian), and invoice modal.
* `frontend/app.js`: Client logic that dynamically parses catalog JSON, computes subtotal and 5% GST (2.5% CGST + 2.5% SGST), and handles API requests.
* `frontend/Dockerfile`: Multi-stage Nginx Alpine container packaging all web assets and reverse proxy routing configurations.

### Folder 2: `/backend`

Core Application Gateway. Exposes secure REST endpoints, validates orders, calculates transactional tax splits, executes database writes, and streams events to Kafka.

```text
+------------------------------------------------------------------------------------------+
|                              BACKEND OPERATIONAL FLOW                                    |
|                                                                                          |
|                                    [ app.py ]                                            |
|                                        |                                                 |
|               +------------------------+------------------------+                        |
|               |                                                 |                        |
|               v                                                 v                        |
|      GET /api/menu                                      POST /api/orders/pay             |
|      (Fetches active catalog                            (1. Calculates 2.5% CGST & SGST  |
|       from MySQL pod)                                    2. Inserts 'PAID' order record  |
|                                                          3. Emits JSON event to Kafka)   |
+------------------------------------------------------------------------------------------+
```

* `backend/app.py`: Flask application initializing CORS, handling MySQL connection pooling via `mysql-headless`, and exposing `/api/menu`, `/api/analytics/daily-summary`, and `/api/orders/pay`.
* `backend/requirements.txt`: Production runtime dependencies (`Flask`, `flask-cors`, `mysql-connector-python`, `kafka-python`).
* `backend/Dockerfile`: Lightweight `python:3.10-slim` container setup exposing port 5000.

### Folder 3: `/database`

Persistent Relational Storage. Maintains inventory catalog, order transactions, and tax breakdown receipts.

```text
+------------------------------------------------------------------------------------------+
|                              DATABASE SCHEMA STRUCTURE                                   |
|                                                                                          |
|                                  [ schema.sql ]                                          |
|                                        |                                                 |
|          +-----------------------------+-----------------------------+                   |
|          |                             |                             |                   |
|          v                             v                             v                   |
|    `menu_items`                     `orders`                      `payments`             |
|   - item_id (PK, e.g. BEV-001)   - id (PK)                     - id (PK)                 |
|   - item_name                    - table_number                - order_id (FK)           |
|   - category, cuisine, price     - status ('PAID', 'PENDING')  - subtotal, cgst, sgst    |
|   - image_url                    - total_amount                - grand_total, method     |
+------------------------------------------------------------------------------------------+
```

* `database/schema.sql`: DDL script creating `restaurant_db` and initializing seed records for all multi-regional items with exact image asset paths.
* **StatefulSet & PVC:** Backed by a PersistentVolumeClaim ensuring database tables remain intact even if the `mysql-0` pod restarts.

### Folder 4: `/consumer`

Decoupled Asynchronous Worker. Listens to Kafka event topics, ensures ledger synchronization, commits topic offsets, and produces real-time CLI receipts.

```text
+------------------------------------------------------------------------------------------+
|                              CONSUMER OPERATIONAL FLOW                                   |
|                                                                                          |
|                                    [ consumer.py ]                                       |
|                                           |                                              |
|                                           v                                              |
|                      1. KafkaConsumer listens to 'order-payments'                        |
|                                           |                                              |
|                                           v                                              |
|                      2. Extracts Order ID, Subtotal, CGST, SGST                          |
|                                           |                                              |
|                      +--------------------+--------------------+                         |
|                      |                                         |                         |
|                      v                                         v                         |
|        3. Writes to MySQL DB                      4. Emits real-time receipt             |
|           (Updates order & payments table)           to stdout / PowerShell console      |
+------------------------------------------------------------------------------------------+
```

* `consumer/consumer.py`: Implements continuous event polling via `KafkaConsumer`, manages database connections using PyMySQL `PooledDB`, and logs formatted bill summaries with flush enabled.
* `consumer/requirements.txt`: Driver packages (`kafka-python`, `pymysql`, `dbutils`).
* `consumer/Dockerfile`: Standalone worker container running continuously in the cluster background.

---

## 4. Deep Dive: What is Kafka & Zookeeper?

In traditional applications, if the backend attempts to call the database, billing service, and notification services synchronously, any downstream slowness causes the entire user interface to freeze. **Apache Kafka** and **Zookeeper** decouple these layers into an asynchronous, high-throughput event streaming pipeline.

### What does Apache Kafka do?

Kafka acts as a **distributed, append-only commit log (message broker)**. When an order is paid, the backend doesn't wait for reports to generate or ledgers to balance; it immediately publishes a small JSON payload to the `order-payments` topic in Kafka and finishes the user's HTTP request instantly.

### What does Zookeeper do?

Zookeeper acts as the **cluster coordinator and brain**. It monitors the health of Kafka brokers, maintains configuration metadata, handles leader election for topic partitions, and alerts Kafka if any node fails.

### Kafka & Zookeeper Operational Architecture Diagram

```text
+-------------------------------------------------------------------------------------------------------------+
|                                    KAFKA & ZOOKEEPER WORKFLOW ARCHITECTURE                                  |
|                                                                                                             |
|               +-----------------------------------------------------------------------------+               |
|               |                           ZOOKEEPER CLUSTER POD                             |               |
|               |  - Heartbeat monitoring                                                     |               |
|               |  - Broker leader election & health state                                    |               |
|               |  - Partition topic metadata registry                                        |               |
|               +-----------------------------------------------------------------------------+               |
|                                                      ^                                                      |
|                                                      | Manages metadata / State sync                        |
|                                                      v                                                      |
|  +--------------------+               +-------------------------------+               +------------------+  |
|  |     PRODUCER       |               |         KAFKA BROKER          |               |     CONSUMER     |  |
|  | (Flask Backend Pod)|               |           (kafka-0)           |               | (Worker Daemon)  |  |
|  |                    |               |                               |               |                  |  |
|  | 1. POST /orders/pay| Produces      | +---------------------------+ | Consumes      | 3. Polls batch,  |  |
|  |    calculates bill | ------------> | | Topic: 'order-payments'   | | ------------> |    updates DB    |  |
|  |    & 5% GST        | JSON Event    | | [Offset 0][Offset 1][... ]| | Event Stream  |    ledger, &     |  |
|  +--------------------+               | +---------------------------+ |               |    prints stdout |  |
|                                       +-------------------------------+               +------------------+  |
|                                                                                                 |           |
|                                                                                                 v           |
|                                                                                       +------------------+  |
|                                                                                       | PowerShell stdout|  |
|                                                                                       | Live Bill Output |  |
|                                                                                       +------------------+  |
+-------------------------------------------------------------------------------------------------------------+
```

### Real-Time Terminal Output Produced by Kafka Pipeline:

```text
================================================================================
 [KAFKA EVENT CONSUMED]: BILL_PAID SUCCESSFUL
================================================================================
 Order Reference  : #4
 Dining Table     : Table 1
 Timestamp        : 2026-11-01 14:05:07
 Dishes Count     : 2 items
--------------------------------------------------------------------------------
 Food Subtotal    : INR 330.00
 CGST (2.5%)      : INR 8.25
 SGST (2.5%)      : INR 8.25
 Total Tax (5%)   : INR 16.50
--------------------------------------------------------------------------------
 Grand Total      : INR 346.50
 Payment Method   : UPI
 Database Status  : ORDERS & PAYMENTS TABLES UPDATED
================================================================================
```
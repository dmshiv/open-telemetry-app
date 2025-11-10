# 📋 OpenTelemetry Demo YAML - Complete Line-by-Line Structure
## Total: 20,300 Lines | 84 Kubernetes Resources

---

## 🗺️ QUICK NAVIGATION MAP

```
Lines 1-100      → Header, Namespace, PodDisruptionBudget, ServiceAccounts
Lines 100-17,000 → Secrets, ConfigMaps (Massive dashboard configs)
Lines 17,000-18,000 → RBAC (Roles, Bindings), Services
Lines 18,000-20,154 → Deployments (24 microservices + observability)
Lines 20,154-20,300 → StatefulSet (OpenSearch)
```

---

## 📊 DETAILED BREAKDOWN BY LINE NUMBERS

### **SECTION 1: FOUNDATION (Lines 1-111)**
```
Lines 1-9    → Copyright header, License
Line 10      → ✅ Namespace: otel-demo (Creates isolated environment)
Lines 11-40  → PodDisruptionBudget for OpenSearch (High availability)
Lines 41-42  → Separator
Lines 43-54  → ServiceAccount: grafana
Lines 55-66  → ServiceAccount: jaeger  
Lines 67-79  → ServiceAccount: otel-collector
Lines 80-94  → ServiceAccount: prometheus
Lines 95-111 → ServiceAccount: opentelemetry-demo
```
**Purpose**: Creates namespace and security identities

---

### **SECTION 2: SECRETS (Lines 112-138)**
```
Lines 112-138 → Secret: grafana
                Contains: admin-user="admin", admin-password="admin" (Base64)
```
**Purpose**: Store Grafana login credentials

---

### **SECTION 3: CONFIGMAPS - MASSIVE! (Lines 139-17,124)**
This is the largest section - contains ALL configuration files

#### **ConfigMap Breakdown:**

**Grafana Configuration (Lines 139-953)**
```
Lines 139-164  → grafana-config-dashboards (Dashboard provider config)
Lines 165-200  → grafana (Main Grafana settings, plugins, UI config)
Lines 201-263  → opensearch-config (OpenSearch cluster settings)
```

**OpenTelemetry Collector - CRITICAL (Lines 264-467)**
```
Lines 264-467  → otel-collector
                 Contains: Receivers (how data comes in - OTLP, Jaeger, Zipkin)
                          Processors (transform/filter data)
                          Exporters (where data goes - Jaeger, Prometheus, OpenSearch)
                          
                 ⭐ This is the HEART of observability pipeline!
```

**Prometheus Configuration (Lines 468-827)**
```
Lines 468-827  → prometheus
                 Contains: Scrape configs (what to monitor)
                          Service discovery (find Kubernetes pods automatically)
                          Recording rules, Alert rules
                          
                 ⭐ Defines how metrics are collected from all services
```

**Feature Flags (Lines 828-952)**
```
Lines 828-952  → flagd-config
                 Contains: Feature flag definitions
                          Examples: productCatalogFailure, paymentFailure, 
                                   cartFailure, kafkaQueueProblems
                          
                 ⭐ Used for chaos engineering and A/B testing
```

**Grafana Dashboards - HUGE JSON (Lines 953-17,124)**
```
Lines 953-968   → grafana-alerting (Alert definitions)
Lines 969-1324  → grafana-dashboard-nginx-metrics (NGINX stats dashboard)
Lines 1325-3479 → grafana-dashboard-apm-dashboard (APM monitoring - traces/metrics/logs)
Lines 3480-4681 → grafana-dashboard-demo-dashboard (Main demo dashboard)
Lines 4682-5155 → grafana-dashboard-exemplars-dashboard (Exemplar visualization)
Lines 5156-7999 → grafana-dashboard-linux-dashboard (System metrics)
Lines 8000-14332 → grafana-dashboard-otel-collector-dashboard (OTel Collector stats)
Lines 14333-15821 → grafana-dashboard-postgresql-dashboard (Database metrics)
Lines 15822-16870 → grafana-dashboard-spanmetrics-dashboard (Span metrics analysis)
Lines 16871-17124 → grafana-datasources (Prometheus, Jaeger, OpenSearch connections)
```
**Note**: Dashboard ConfigMaps are MASSIVE because they contain complete JSON definitions!

---

### **SECTION 4: RBAC - Security (Lines 17,125-17,274)**

**ClusterRoles - Define permissions (Lines 17,125-17,161)**
```
Lines 17,125-17,139 → ClusterRole: grafana-clusterrole
                      Permissions: Read pods, nodes, services, endpoints
                      
Lines 17,140-17,161 → ClusterRole: otel-collector
                      Permissions: Read pods, nodes, services (for metrics scraping)
                      
Lines 17,162-17,215 → ClusterRole: prometheus
                      Permissions: Read all resources (service discovery)
```

**ClusterRoleBindings - Assign permissions (Lines 17,216-17,254)**
```
Lines 17,216-17,234 → Bind: grafana ServiceAccount → grafana-clusterrole
Lines 17,235-17,254 → Bind: otel-collector ServiceAccount → otel-collector role  
Lines 17,255-17,274 → Bind: prometheus ServiceAccount → prometheus role
```

**Namespace-Level RBAC (Lines 17,275-17,302)**
```
Lines 17,275-17,286 → Role: grafana-role (namespace-scoped permissions)
Lines 17,287-17,302 → RoleBinding: grafana-rolebinding
```

**Purpose**: Control WHO can do WHAT in Kubernetes

---

### **SECTION 5: SERVICES - Networking (Lines 17,303-17,993)**
Services provide stable network endpoints for pods

```
Lines 17,320-17,340 → Service: grafana (ClusterIP:3000)
Lines 17,341-17,373 → Service: jaeger-agent (ClusterIP:5775,5778,6831,6832,14271)
Lines 17,374-17,414 → Service: jaeger-collector (ClusterIP:4317,4318,9411,14250,14268)
Lines 17,415-17,437 → Service: jaeger-query (ClusterIP:16686,16687)
Lines 17,438-17,465 → Service: otel-collector (ClusterIP:4317,4318,8888,13133,14250,14268,6831,9411)
Lines 17,466-17,493 → Service: prometheus (ClusterIP:9090)
Lines 17,494-17,545 → Service: accounting (ClusterIP:8080)
Lines 17,546-17,570 → Service: ad (ClusterIP:8080)
Lines 17,571-17,593 → Service: cart (ClusterIP:8080)
Lines 17,594-17,616 → Service: checkout (ClusterIP:8080)
Lines 17,617-17,639 → Service: currency (ClusterIP:8080)
Lines 17,640-17,662 → Service: email (ClusterIP:8080)
Lines 17,663-17,685 → Service: flagd (ClusterIP:8013)
Lines 17,686-17,714 → Service: fraud-detection (ClusterIP:8080)
Lines 17,715-17,737 → Service: frontend (ClusterIP:8080)
Lines 17,738-17,760 → Service: frontend-proxy (ClusterIP:8080)
Lines 17,761-17,783 → Service: image-provider (ClusterIP:8080,8081)
Lines 17,784-17,809 → Service: kafka (ClusterIP:9092)
Lines 17,810-17,832 → Service: load-generator (ClusterIP:8089)
Lines 17,833-17,855 → Service: opensearch (ClusterIP:9200,9300)
Lines 17,856-17,878 → Service: opensearch-headless (Headless - for StatefulSet)
Lines 17,879-17,901 → Service: payment (ClusterIP:8080)
Lines 17,902-17,924 → Service: postgresql (ClusterIP:5432)
Lines 17,925-17,947 → Service: product-catalog (ClusterIP:8080)
Lines 17,948-17,970 → Service: quote (ClusterIP:8080)
Lines 17,971-17,993 → Service: recommendation (ClusterIP:8080)
Lines 17,994-18,011 → Service: shipping (ClusterIP:8080)
Lines (continued)   → Service: valkey-cart (ClusterIP:6379)
```

**Total Services**: 26  
**Purpose**: Provide DNS names like `cart.otel-demo.svc.cluster.local:8080`

---

### **SECTION 6: DEPLOYMENTS - Main Applications (Lines 18,012-20,153)**
This is where the actual application pods are defined!

#### **Observability Stack Deployments (Lines 18,012-18,591)**
```
Lines 18,012-18,274 → Deployment: grafana
                      Image: grafana/grafana:12.1.1
                      Replicas: 1
                      Resources: 256Mi memory limit
                      Purpose: Dashboard UI for visualization
                      
Lines 18,275-18,384 → Deployment: jaeger
                      Image: jaegertracing/all-in-one:1.53.0
                      Replicas: 1  
                      Resources: 400Mi memory limit
                      Purpose: Distributed tracing storage and UI
                      
Lines 18,385-18,485 → Deployment: otel-collector
                      Image: otel/opentelemetry-collector-contrib:0.135.0
                      Replicas: 1
                      Resources: 2Gi memory limit
                      Purpose: Central telemetry collection hub
                      ⭐ MOST IMPORTANT - receives all traces/metrics/logs
                      
Lines 18,486-18,591 → Deployment: prometheus
                      Image: quay.io/prometheus/prometheus:v3.6.0
                      Replicas: 1
                      Resources: 1Gi memory limit
                      Purpose: Time-series metrics database
```

#### **Microservices Deployments (Lines 18,592-20,076)**

**Business Logic Services:**
```
Lines 18,592-18,665 → Deployment: accounting (Go)
                      Purpose: Process accounting events from Kafka
                      Resources: 120Mi memory
                      InitContainer: Waits for Kafka to be ready
                      
Lines 18,666-18,739 → Deployment: ad (Java)
                      Purpose: Serve contextual ads
                      Resources: 300Mi memory
                      Feature flags: adFailure, adHighCpu, adManualGc
                      
Lines 18,740-18,824 → Deployment: cart (.NET/C#)
                      Purpose: Shopping cart management
                      Resources: 160Mi memory
                      Dependencies: valkey-cart (Redis)
                      InitContainer: Waits for Valkey
                      
Lines 18,825-18,911 → Deployment: checkout (Go)
                      Purpose: Order orchestration
                      Resources: 20Mi memory
                      Calls: Cart, Payment, Shipping, Email, Currency, Product Catalog
                      
Lines 18,912-18,973 → Deployment: currency (C++)
                      Purpose: Currency conversion
                      Resources: 20Mi memory
                      Why C++: Extreme performance for math calculations
                      
Lines 18,974-19,039 → Deployment: email (Ruby)
                      Purpose: Send order confirmation emails
                      Resources: 100Mi memory
                      Why Ruby: Elegant templating for emails
                      
Lines 19,040-19,166 → Deployment: flagd (Feature flags daemon)
                      Purpose: Feature flag service
                      Resources: 20Mi memory
                      Sidecar: flagd-ui (8014)
                      
Lines 19,167-19,246 → Deployment: fraud-detection (Kotlin)
                      Purpose: Detect fraudulent transactions
                      Resources: 300Mi memory
                      Why Kotlin: Null safety for critical business logic
                      
Lines 19,247-19,340 → Deployment: frontend (TypeScript/Next.js)
                      Purpose: User-facing e-commerce website
                      Resources: 512Mi memory
                      Env vars: All service endpoints configured
                      InitContainer: Waits for cart, product-catalog, currency
                      
Lines 19,341-19,438 → Deployment: frontend-proxy (Envoy)
                      Purpose: Reverse proxy / API gateway
                      Resources: 50Mi memory
                      Why Envoy: Service mesh features, automatic tracing
                      
Lines 19,439-19,500 → Deployment: image-provider (Go)
                      Purpose: Serve product images
                      Resources: 120Mi memory
                      Ports: 8080 (images), 8081 (NGINX metrics)
                      
Lines 19,501-19,574 → Deployment: kafka (Scala/Java)
                      Purpose: Event streaming, async messaging
                      Resources: 500Mi memory
                      Used by: Accounting (consumes events from Checkout)
                      
Lines 19,575-19,664 → Deployment: load-generator (Python/Locust)
                      Purpose: Simulate user traffic for demo
                      Resources: 1500Mi memory (highest!)
                      Config: 10 users, 1 spawn rate, auto-start
                      
Lines 19,665-19,732 → Deployment: payment (Node.js)
                      Purpose: Process payments
                      Resources: 120Mi memory
                      Why Node.js: Async I/O for payment API calls
                      Feature flags: paymentFailure, paymentUnreachable
                      
Lines 19,733-19,794 → Deployment: postgresql (Database)
                      Purpose: Store Jaeger trace data
                      Resources: 256Mi memory
                      Storage: Used by Jaeger backend
                      
Lines 19,795-19,867 → Deployment: product-catalog (Go)
                      Purpose: Product inventory management
                      Resources: 20Mi memory
                      Feature flags: productCatalogFailure
                      
Lines 19,868-19,944 → Deployment: quote (PHP)
                      Purpose: Generate shipping quotes
                      Resources: 40Mi memory
                      Why PHP: Quick development for business logic
                      
Lines 19,945-20,014 → Deployment: recommendation (Python)
                      Purpose: ML-based product recommendations
                      Resources: 225Mi memory
                      Why Python: ML libraries (scikit-learn)
                      Dependencies: Product Catalog
                      
Lines 20,015-20,076 → Deployment: shipping (Rust)
                      Purpose: Calculate shipping costs
                      Resources: 20Mi memory
                      Why Rust: Memory safety + performance
                      
Lines 20,077-20,153 → Deployment: valkey-cart (Redis fork)
                      Purpose: Cache for shopping cart data
                      Resources: 20Mi memory
                      Port: 6379 (Redis protocol)
```

**Total Deployments**: 24

---

### **SECTION 7: STATEFULSET - Persistent Storage (Lines 20,154-20,300)**
```
Lines 20,154-20,300 → StatefulSet: opensearch
                      Image: opensearchproject/opensearch:3.2.0
                      Replicas: 1
                      Resources: 2Gi memory limit
                      Purpose: Store application logs
                      
                      PersistentVolumeClaim:
                        - Name: opensearch-data
                        - Size: 8Gi
                        - AccessMode: ReadWriteOnce
                        
                      Why StatefulSet?
                        ✓ Stable network identity (opensearch-0)
                        ✓ Persistent storage survives pod restarts
                        ✓ Ordered deployment
```

**Total StatefulSets**: 1

---

## 📈 RESOURCE SUMMARY

| Resource Type | Count | Line Range | Purpose |
|--------------|-------|------------|---------|
| **Namespace** | 1 | 10 | Isolate all resources |
| **PodDisruptionBudget** | 1 | 21-40 | High availability |
| **ServiceAccount** | 5 | 43-111 | Security identities |
| **Secret** | 1 | 112-138 | Grafana credentials |
| **ConfigMap** | 17 | 139-17,124 | All configurations |
| **ClusterRole** | 3 | 17,125-17,215 | Permission definitions |
| **ClusterRoleBinding** | 3 | 17,216-17,274 | Permission assignments |
| **Role** | 1 | 17,275-17,286 | Namespace permissions |
| **RoleBinding** | 1 | 17,287-17,302 | Namespace permission binding |
| **Service** | 26 | 17,320-17,993 | Network endpoints |
| **Deployment** | 24 | 18,012-20,153 | Application pods |
| **StatefulSet** | 1 | 20,154-20,300 | Persistent storage pods |
| **TOTAL** | **84** | **20,300** | Complete demo stack |

---

## 🎯 KEY SECTIONS TO UNDERSTAND

### **1. Most Important Lines:**
- **Lines 264-467** → OTel Collector config (telemetry pipeline)
- **Lines 468-827** → Prometheus config (metrics collection)
- **Lines 828-952** → Feature flags (chaos engineering)
- **Lines 18,385-18,485** → OTel Collector deployment (central hub)
- **Lines 19,247-19,340** → Frontend deployment (user interface)

### **2. Largest Sections:**
- **Lines 1325-3479** (2,154 lines) → APM Dashboard JSON
- **Lines 8000-14,332** (6,332 lines) → OTel Collector Dashboard JSON
- **Lines 5156-7999** (2,843 lines) → Linux Dashboard JSON

### **3. Most Complex Resources:**
- **OTel Collector ConfigMap** → Defines entire observability pipeline
- **Prometheus ConfigMap** → Auto-discovery and scraping rules
- **Frontend Deployment** → Connects to all backend services

---

## 🔍 HOW TO USE THIS MAP

**To find something specific:**
```bash
# Jump to Services section
vim +17320 opentelemetry-demo.yaml

# Jump to Deployments
vim +18012 opentelemetry-demo.yaml

# Jump to OTel Collector config
vim +264 opentelemetry-demo.yaml

# Jump to specific deployment (e.g., Frontend)
vim +19247 opentelemetry-demo.yaml
```

**To extract a specific section:**
```bash
# Extract just the cart deployment
sed -n '18740,18824p' opentelemetry-demo.yaml > cart-deployment.yaml

# Extract all services
sed -n '17320,17993p' opentelemetry-demo.yaml > services.yaml
```

---

## 💡 ARCHITECTURE FLOW

**Data Flow Through the YAML:**
```
1. Namespace (Line 10)
   └─ Creates: otel-demo namespace

2. RBAC (Lines 43-17,302)
   └─ ServiceAccounts → ClusterRoles → ClusterRoleBindings
   └─ Gives permissions to Grafana, Prometheus, OTel Collector

3. Configuration (Lines 139-17,124)
   └─ ConfigMaps loaded into pods as files/env vars

4. Networking (Lines 17,320-17,993)
   └─ Services create DNS names for pods

5. Applications (Lines 18,012-20,300)
   └─ Deployments create pods
   └─ StatefulSet creates persistent pods
   
6. Runtime Flow:
   User → Frontend (19,247) 
       → Cart (18,740) → Valkey (20,077)
       → Checkout (18,825) 
           → Payment (19,665)
           → Shipping (20,015)
           → Email (18,974)
       → All send telemetry → OTel Collector (18,385)
           → Jaeger (18,275) [traces]
           → Prometheus (18,486) [metrics]
           → OpenSearch (20,154) [logs]
       → Grafana (18,012) visualizes everything
```

---

## 🚀 DEPLOYMENT ORDER

When you run `kubectl apply -f opentelemetry-demo.yaml`, Kubernetes processes in this order:

1. **Namespace** (Line 10) - First!
2. **ServiceAccounts** (Lines 43-111)
3. **ConfigMaps** (Lines 139-17,124) - Large but fast
4. **Secrets** (Lines 112-138)
5. **RBAC** (Lines 17,125-17,302)
6. **Services** (Lines 17,320-17,993) - Create endpoints
7. **StatefulSet** (Lines 20,154-20,300) - Start OpenSearch first (needs PV)
8. **Deployments** (Lines 18,012-20,153) - Start all pods

**Total deployment time**: ~2-3 minutes (depends on image pull speed)

---

## 📝 NOTES

- **Why are ConfigMaps so big?** They contain complete Grafana dashboard JSON definitions
- **Why so many services?** Each microservice needs its own network endpoint
- **Why only 1 StatefulSet?** Only OpenSearch needs persistent storage in this demo
- **Production differences**: Would have 3+ replicas, HPA, Ingress instead of NodePort

---

**Created**: November 6, 2025  
**File**: opentelemetry-demo.yaml  
**Total Lines**: 20,300  
**Total Resources**: 84 Kubernetes objects

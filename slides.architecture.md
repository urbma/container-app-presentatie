---
theme: seriph
background: /en/arch-title-bg.svg
title: 360FP High Level IT Architecture
colorSchema: dark
info: |
  ## 360FP High Level IT Architecture
  360 Fleet Portal on Azure Container Apps.
class: text-center
drawings:
  persist: false
transition: fade
comark: true
duration: 25min
---

<h1 class="!text-5xl">360FP: High Level IT Architecture</h1>

The 360 Fleet Portal on Azure: what runs where, and why

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press space for the next slide <carbon:arrow-right />
</div>

<!--
Goal: give the team and newcomers one coherent picture of the 360 Fleet Portal (APP-33134): the context, the containers, the services inside, and the Azure infrastructure it runs on. Source: Confluence "360 Fleet Portal - IT Architecture" and the Container App Migration page.
-->

---

# What is the 360 Fleet Portal?

<div class="w-[85%] text-lg">

<v-clicks>

- The **front door** for Alphabet fleet customers and admins
- An **app store** for existing apps such as AlphaRent and AlphaView. They open in a new tab, with **Single Sign-On**
- A **CMS** for the portal: news, banners, topics, FAQs, documents, per market and language
- **Notifications**: email and real-time in-app messages
- Registered in ConnectIT as **APP-33134**

</v-clicks>

</div>

<!--
The portal-service is the heart. Apps are not embedded in an iframe; the user logs in once via Alphabet UAM and is authenticated in the served apps through SSO. Content is market (tenant) and locale specific.
-->

---

# System context: who talks to whom?

```mermaid {scale: 0.5}
flowchart LR
  U([Customers and admins]) --> P[360FP<br/>portal-service]
  P -->|SSO| A[AlphaRent / AlphaView]
  P -->|OIDC| K[Alphabet UAM<br/>Keycloak]
  P -->|M2M| W[WebEAM]
  P -->|articles| C[Alphabet CMS]
  P -->|ITSM| S[ServiceNow]
  P -->|ICAP scan| V[Symantec<br/>virus scanner]
  P -->|QR codes| Q[QR generator]
  P -->|SMTP| M[BMW mail]
  X[3rd-party systems] -->|REST| P
```

<!--
Walk through the relations: UAM/Keycloak for authentication and roles (which app, which market, which role). WebEAM for machine-to-machine. ServiceNow via API key. Uploaded files are scanned via ICAP before they are stored. Mail goes asynchronously through Service Bus and the notification-service. Third parties notify users through the external-notification-service.
-->

---

# Containers: four Quarkus services and a frontend

<div class="text-base">

| Container | Role |
|---|---|
| **portal-app** (SPA on NGINX) | The UI, plus reverse proxy to the backends |
| **portal-service** | GraphQL + REST. Apps, content, documents, topics, users |
| **notification-service** | Consumes events, sends email, stores and streams notifications (SSE) |
| **external-notification-service** | Rate-limited public REST API for 3rd parties |
| **translation-service** | GraphQL API for market/locale translations. Deployed, integration planned |

</div>

<!--
All backends are Quarkus applications running as container apps. The translation-service is deployed and reachable via Front Door but portal-service does not call it yet (planned, CUSE-12076).
-->

---

# The big picture

```mermaid {scale: 0.52}
flowchart LR
  I([Internet]) --> FD[Front Door<br/>+ WAF]
  FD --> WA[Web App<br/>NGINX + SPA]
  FD --> PS[portal-service]
  FD --> NS[notification-service]
  FD --> ENS[external-<br/>notification]
  FD --> TS[translation-service]
  WA -->|proxy| PS
  PS --> DB[(PostgreSQL)]
  NS --> DB
  TS --> DB
  PS --> SB{{Service Bus}}
  ENS --> SB
  SB --> NS
  NS --> M[BMW mail]
```

<div class="text-sm opacity-70 text-center mb-4">Front Door reaches all origins via Private Link. notification-service also streams to the browser via SSE.</div>

<div class="text-base">

**Service to service communication**

- **notification-service → portal-service, external-notification-service**: notification and email templates via REST
- **portal-service → notification-service**: notifications and emails as events on Service Bus
- **external-notification-service → notification-service**: notifications as events on Service Bus
- **portal-service, notification-service → translation-service**: translations via GraphQL

</div>

<!--
Public traffic only enters through Front Door with WAF. Everything behind it is private. Service to service communication: the notification-service exposes a REST API from which portal-service and external-notification-service fetch notification and email templates. In the other direction, portal-service publishes notifications and emails as events on Service Bus, and external-notification-service publishes notifications. The notification-service consumes them, stores them in its own database, sends mail and streams to the browser via SSE. Both portal-service and notification-service send translations to the translation-service via GraphQL.
-->


---

# Inside portal-service

<div class="w-[85%] text-base">

<v-clicks>

- **App**: merges dynamic, per-market data with static config. Knows statuses such as `PENDING`
- **Content**: banners, news, teasers, videos, widgets, forms, service catalog, with draft/publish workflow
- **Document**: save and share files, ICAP virus scan on upload
- **Topic**: topics, subtopics, FAQs and the contact form
- **Dashboard**: personal widget order and bookmarks
- **User** and **Compliance**: profile, market, language, access requests, privacy policy
- **Mail** and **Locale**: Qute email templates, locale handling

</v-clicks>

</div>

<!--
Component view of the portal-service. UserComponent is used by all others, so those relations are left out of the diagram on Confluence. Translation handling is being migrated to the standalone translation-service.
-->

---

# Async by design: notifications

```mermaid {scale: 0.7}
flowchart LR
  PS[portal-service] -->|mail-queue<br/>notification-queue<br/>notification-topic| SB{{Azure Service Bus}}
  ENS[external-notification-service] --> SB
  SB --> NS[notification-service]
  NS --> M[BMW mail server]
  NS --> DB[(notification-db)]
  NS -->|SSE| B[Browser]
```

<v-click>

- A user requests access to an app, the contact person gets a mail, the user sees it in real time
- **Dead-lettering** and alerts on backlogs keep it observable

</v-click>

<!--
Service Bus Premium, private endpoint only, local auth disabled, Managed Identity for authentication. Two queues and one topic with a subscription.
-->

---

# Where does it run?

<div class="w-[85%] text-lg">

<v-clicks>

- **Backend**: one **Azure Container Apps** environment, internal load balancer, Consumption profile
- **Frontend**: Azure **Web App** running NGINX, static files mounted from Blob Storage
- **Data**: Azure Database for **PostgreSQL** Flexible Server with three databases
- **Three environments**: test, int and prod, each in its own Azure subscription
- Everything as code with **Terraform** (CGBP modules)

</v-clicks>

</div>

<!--
Each business service runs with at least 2 replicas; external-notification-service can scale up to 5. Configuration (application.properties, market-locale.yml) is fetched from Azure Blob Storage. Images come from a shared Azure Container Registry in the shared subscription.
-->

---

# Entry point: Front Door and WAF

<div class="w-[85%] text-base">

<v-clicks>

- **Azure Front Door Premium** is the only public entry point
- TLS termination, path routing to origin groups, HTTP to HTTPS redirect
- **WAF**: Microsoft Default Rule Set 2.1, Bot Manager, custom rules, BMW MISP blocklist
- GraphQL introspection is blocked outside test
- Origins are reached via **Private Link**, approved manually after deployment

</v-clicks>

</div>

<!--
Two domains: 360fp-<env>.azure.bmw.cloud and 360fp-<env>.alphabet.com publicly, 360fp-<env>.azure.cloud.bmw on the intranet via the Web App private endpoint. If the private endpoint connections are not approved, Front Door returns a 502.
-->

---

# Fully private by default

<div class="w-[85%] text-base">

<v-clicks>

- **VNet** peered with the GEN2 firewall hub. `0.0.0.0/0` goes through the hub firewall
- Six subnets, each with its own **NSG**: private endpoints, database, service bus, container apps, storage, web app
- Key Vault, Service Bus, Storage, PostgreSQL, ACR and Web App only via **private endpoints** and private DNS
- **Managed Identities** instead of passwords. Secrets live in **Key Vault**
- PostgreSQL: Entra ID auth, customer managed key encryption
- **Wiz** sensor as sidecar in every container app

</v-clicks>

</div>

<!--
On-prem destinations such as the BMW mail server and the ICAP scanner go through the on-prem firewall, managed on IP/port level via Tufin. The hub firewall filters on FQDN with URL whitelisting.
-->

---

# Observability

```mermaid {scale: 0.65}
flowchart LR
  Q[Quarkus apps] -->|OpenTelemetry| AL[Grafana Alloy]
  AL -->|traces| T[Tempo]
  AL -->|logs| L[Loki]
  AL -->|scrapes /q/metrics| MI[Mimir]
  T & L & MI --> G[Grafana]
  AM[Azure Monitor<br/>App Insights<br/>Log Analytics] --> G
```

<v-click>

- Self-hosted stack runs as container apps in the **same environment**, Blob Storage as backend
- Azure Monitor **alerts**: restarts, CPU, memory, replicas, no requests, dead letters

</v-click>

<!--
Grafana is reachable through NGINX at /grafana/. Loki has 31 days retention. Alerts go to the 360FP_Alerts action group.
-->

---

# Reliability and recovery

<div class="w-[85%] text-lg">

- At least **2 replicas** per service, with autoscaling
- **Liveness and readiness probes** restart unhealthy replicas and route only to ready ones
- Front Door **health probes** across healthy origins
- PostgreSQL: optional HA, backup retention, geo-redundant backups
- Disaster recovery: Azure **runbooks** and the operations manual

</div>

<!--
Links to the Azure runbooks and the operations manual are on the Confluence architecture page.
-->

---

# What do we take away?

<div class="w-[85%] text-lg">

- A **thin, private** Azure setup: Front Door, NGINX Web App, Container Apps, PostgreSQL
- **Quarkus services** with clear responsibilities, connected asynchronously through Service Bus
- **Security by default**: private endpoints, managed identities, WAF, hub firewall
- **Observable** with Grafana, Loki, Tempo and Mimir next to Azure Monitor
- Next up: connect **translation-service** to portal-service

</div>

<!--
Wrap-up. Source of truth: the Confluence page "360 Fleet Portal - IT Architecture" and the Terraform repository FP360/architecture.
-->

---
layout: center
class: text-center
---

# Questions?

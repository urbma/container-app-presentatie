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
| **translation-service** | GraphQL API for market/locale translations, used by portal-service and notification-service |

</div>

<!--
All backends are Quarkus applications running as container apps. The translation-service is reachable via Front Door and is called by portal-service and notification-service. This integration was completed this week and is planned to go to production this week.

SSE (Server-Sent Events) is a standard where the browser opens one long-lived HTTP connection and the server pushes updates over it, one way, from server to browser. Unlike polling, the browser does not keep asking for news, and unlike WebSockets it is simple: plain HTTP, automatic reconnect, text events. Here the notification-service uses it to show new notifications to the signed-in user in real time.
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
- **Mail** and **Locale**: publishes mail events on Service Bus, notification-service sends the mail (Qute templates live there). Locale handling

</v-clicks>

</div>

<!--
Component view of the portal-service. UserComponent is used by all others, so those relations are left out of the diagram on Confluence. Translation handling has moved to the standalone translation-service, which is integrated this week and planned for production this week.

App: an app combines static config with dynamic, per-market data. Examples of static config, the same in every market: the appId, the type (APP or SERVICE), the integration type (TAB or IFRAME), the icon name and thumbnail, and flags such as isNew and isSsoConnected. Examples of dynamic, per-market data: the localized name, description, application URL and learn-more link, the roles that may see the app, the access request strategies and the contact strategy.
-->

---

# GraphQL: ask for exactly what you need

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

**Request** `POST /portal-service/graphql`

```graphql
query {
  getTranslations(input: { locale: "en-GB" }) {
    key
    translation
  }
}
```

</div>
<div v-click>

**Response**

```json
{
  "data": {
    "getTranslations": [
      { "key": "login.title",
        "translation": "Sign in" },
      { "key": "login.submit",
        "translation": "Continue" }
    ]
  }
}
```

</div>
</div>

<div class="w-[85%] text-base mt-4">
<v-clicks>

- **One endpoint**, a typed schema as the contract between frontend and backends
- **No over-fetching**: the client picks the fields, so payloads stay small
- **One round trip** for data that would need several REST calls
- **Self-documenting**: schema and descriptions are generated from the Quarkus code
- Used by the **portal-app**, and between **portal-service**, **notification-service** and **translation-service**

</v-clicks>
</div>

<!--
GraphQL is a query language for APIs. Instead of many endpoints that each return a fixed shape, there is one endpoint and the client describes the fields it needs. The example is the getTranslations query of portal-service: the client sends a locale and asks only for key and translation, and the response has exactly that shape, nothing more. In Quarkus this is SmallRye GraphQL: Java methods annotated with Query and Mutation become the schema, and the same schema is used by the Angular app and by service to service calls. Mutations, for example createTranslations, are protected with roles, while queries like getTranslations are public. REST is still used where it fits, for example for the notification and email templates.

Is GraphQL a layer on top of REST? No. It is an alternative to REST, not a layer on top of it. It is its own query language and runtime with a typed schema. It is usually served over plain HTTP, normally a single POST endpoint, but it does not call REST endpoints underneath: the resolvers in the Quarkus service fetch data directly from the business services and the database. REST has many endpoints with fixed response shapes, GraphQL has one endpoint where the client selects the fields. The two can live side by side in the same service, which is what we do.
-->

---

# Frontend: the portal-app

<div class="w-[85%] text-base">

<v-clicks>

- **Angular 22** single page application in an **Nx** monorepo (`alphabet-portal`), TypeScript 6, SCSS
- **NgRx** (store, effects, router-store) with strict immutability. One data-access slice per domain: apps, news, markets, user, notifications, ...
- **ALDS**: the Alphabet Design System, our own Angular component library, plus **Angular Material / CDK**
- **ngx-translate**, with translations loaded from the translation-service. **CKEditor 5** for admin content editing
- Talks to the backends via **GraphQL and REST**, and receives notifications via **SSE**
- Tested with **Jest**, **Playwright** (e2e) and **Pact** (contract tests)

</v-clicks>

</div>

<!--
Stack of the alphabet-portal repository: Angular 22, Nx 24, NgRx 22, RxJS 7.8, ngx-translate 18, CKEditor 5, Jest, Playwright and Pact. All data is treated as immutable, and IndexedDB is preferred over LocalStorage. The screens are built mobile first. The ALDS (alphabet-design-system) lives in the same monorepo and has its own showcase app.
-->

---

# Frontend: shells, features and libraries

```mermaid {scale: 0.6}
flowchart LR
  APP[App<br/>bootstrap, routes] --> SH[Shells]
  SH --> F[Features<br/>dashboard, app-store,<br/>news, forms, admin, ...]
  F --> DA[data-access<br/>NgRx]
  F --> ALDS[ALDS UI]
  DA --> SHR[shared<br/>http, i18n, storage]
  F --> SHR
```

<v-clicks>

- **Shells** bootstrap, route and compose features. **Features** are self-contained and do not depend on each other
- **ALDS** is the shared component library: buttons, forms, data table, navigation, notification, tabs, ...

</v-clicks>

<!--
Shell-and-feature standard from the Nx micro frontend architecture guidance. The app itself is thin: main.ts, bootstrap.ts and a single route to the portal shell, which lazy loads. The shell lazy loads about 20 feature libraries (dashboard, app-store, contact, forms, user-preferences, whats-new, admin, qr, report-an-incident, ...). data-access holds the NgRx state per domain. The shared libs contain the GraphQL services (portal, notification, translation), the i18n module and storage on IndexedDB.

A shell is the top-level application that boots the app and wires everything together: root component, routing and global providers. It lazy loads the feature libraries and holds little business logic itself. We have shell-alphabet-portal for the portal and shell-alphabet-portal-login for the login.

History: the portal started as a mono repo together with fleet reporting. During development the two applications have separated.
-->

---

# Frontend: state with NgRx

```mermaid {scale: 0.55}
flowchart LR
  C[Component] -->|dispatch| A([Action])
  A --> R[Reducer]
  R --> S[(Store)]
  S -->|select| SEL[Selector]
  SEL -->|data| C
  A -.-> E[Effect]
  E -->|GraphQL / REST| API[Backend]
  E -.->|success or failure action| A
```

<div class="w-[85%] text-base">
<v-clicks>

- **Single source of truth**: one store slice per feature, kept in the data-access library
- **Predictable**: state only changes through actions and pure reducers
- **Side effects isolated** in effects, so components stay free of HTTP logic
- **Selectors** give components exactly the data they need, memoized
- **Easy to test and debug** with Redux DevTools and time travel

</v-clicks>
</div>

<!--
NgRx is the Redux pattern for Angular, built on RxJS. A component dispatches an action, for example load forms. A reducer, a pure function, produces the new state in the store. Effects listen to actions, call the backend via GraphQL or REST, and dispatch a success or failure action. Components read data through selectors. In our workspace every feature has a slice with actions, reducer, effects and selectors in the data-access library, so feature libraries only talk to the store and never to the backend directly.

Memoized means a selector caches its last result. It only recomputes when its input state changes, otherwise it returns the cached value with the same object reference. This avoids recalculating expensive derived data, such as filtering or mapping a list, on every state change, and it prevents components from re-rendering when nothing relevant changed.
-->

---

# Frontend: internal and external

```mermaid {scale: 0.55}
flowchart LR
  U1([BMW employees<br/>intranet]) --> I1[360fp-env.azure.cloud.bmw]
  U2([Customers<br/>internet]) --> I2[360fp-env.alphabet.com<br/>Front Door + WAF]
  I1 --> WA[Web App<br/>NGINX + portal-app]
  I2 --> WA
  WA -->|/portal-service| PS[portal-service]
  WA -->|/notification-service| NS[notification-service]
  WA -->|/translation-service| TS[translation-service]
  WA -->|/auth| UAM[Alphabet UAM]
```

<v-clicks>

- **One codebase, two flavours**: an *intranet* and an *internet* config (`host` in `app.config.json`)
- The internet flavour adds customer specifics, such as the OneID edit-profile link
- NGINX serves the SPA and **proxies** the backends under the same origin

</v-clicks>

<!--
The build has separate configurations for intranet and internet. They only differ in app.config.json (host: intranet or internet, and for internet an editProfileUrl). Locally, the dev proxy configs map /auth, /portal-service, /notification-service and /translation-service to the test environment, the same paths NGINX proxies in the deployed Web App. NGINX also picks the language suffix from the Accept-Language header (en-US, de-DE, pl-PL, nl-NL, en-DK).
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

<div class="w-[85%] text-lg text-left">

<v-clicks>

- At least **2 replicas** per service, with autoscaling
- **Liveness and readiness probes** restart unhealthy replicas and route only to ready ones
- Front Door **health probes** across healthy origins
- PostgreSQL: optional HA, backup retention, geo-redundant backups
- Disaster recovery: Azure **runbooks** and the operations manual

</v-clicks>

</div>

<!--
Links to the Azure runbooks and the operations manual are on the Confluence architecture page.
-->

---

# CI/CD: from commit to production

```mermaid {scale: 0.55}
flowchart LR
  D([Developer]) -->|push| GH[GitHub Actions<br/>build, test, scan]
  RW[Reusable workflows<br/>repo] -.->|uses| GH
  GH -->|push image| ACR[(Azure Container<br/>Registry)]
  GH -->|PR with new image tag| INF[infra repo<br/>Terraform]
  INF --> SF[SFCI<br/>Jenkins pipeline]
  SF -->|terraform apply| ACA[Azure environments<br/>test, int, prod]
```

<v-clicks>

- **Build**: GitHub Actions. Every project has its own `.github/workflows` folder that calls shared **reusable workflows**
- **Reusable workflows** repo: Maven/Quarkus image, Angular build, Sonar, CodeQL, Docker build and push
- A build bumps the version, runs tests, scans the image with **Wiz**, pushes to ACR and **updates the image tag** in the infra repo
- **Deploy**: **SFCI** runs the pipelines from the infra project, one per environment (test, int, prod, shared)

</v-clicks>

<!--
Build and deploy are separated. Build: each project (portal-service, notification-service, portal-app, ...) has a small workflow that calls a reusable workflow from the 360FP/github-actions-reusable-workflows repository, for example java-maven-publish-quarkus-image for the Quarkus services. That workflow gets a JFrog OIDC token, sets up JDK and Maven, bumps the version and tags, builds and tests, builds the container image, scans it with Wiz, pushes it to the shared Azure Container Registry and finally updates the image tag in the infra repository through a pull request. Sonar analysis runs as a separate job. Deploy: SFCI (the BMW Jenkins based CI platform) runs the Jenkinsfiles in the infra project (Deployment/AZURE-TEST, INT, PROD and SHARED). The pipeline runs Terraform (init, workspace select, plan, apply) for the backend and deploys the frontend, with a manual approval before the infrastructure and frontend changes are applied. For test and int it afterwards triggers the Playwright smoke tests. Backend and frontend can be deployed separately, and every environment is a deliberate, manually triggered run.
-->

---

# What do we take away?

<div class="w-[85%] text-lg">

- A **thin, private** Azure setup: Front Door, NGINX Web App, Container Apps, PostgreSQL
- **Quarkus services** with clear responsibilities, connected asynchronously through Service Bus
- **Security by default**: private endpoints, managed identities, WAF, hub firewall
- **Observable** with Grafana, Loki, Tempo and Mimir next to Azure Monitor
- Next up: **translation-service** goes to production

</div>

<!--
Wrap-up. Source of truth: the Confluence page "360 Fleet Portal - IT Architecture" and the Terraform repository FP360/architecture.
-->

---
layout: center
class: text-center
---

# Questions?

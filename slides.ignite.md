---
theme: seriph
background: /title-bg.svg
title: Van AKS naar ACA (Ignite)
colorSchema: dark
class: text-center
drawings:
  persist: false
transition: fade
comark: true
duration: 5min
---

# Van AKS naar ACA

Wat komt er kijken bij een applicatie in de cloud?

<!--
Goedenavond! Hou je vast, want ik heb weinig tijd en veel te vertellen. Ik laat zien wat er écht komt kijken bij het deployen van een applicatie in de cloud, aan de hand van onze migratie van AKS naar Azure Container Apps. Spoiler: het was niet met één commando, en we hebben onderweg veel geleerd.
-->

---

# De tests zijn groen. Nu begint het pas.

<img src="/frame-4.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Niet de code, maar alles eromheen:

**netwerk · security · DNS · logging · frontend**

<!--
De build slaagt, de tests zijn groen. En dan begint het deployen. Het lastige zit niet in de code, maar in het opzetten van netwerk, security, DNS en logging. Staat het eenmaal, dan staat het als een huis, als je het tenminste goed aanpakt.
-->

---

# Wat is een Azure Container App?

<div class="mt-6">

Een **serverless containerplatform** van Azure: jij levert de container, Azure regelt de rest.

</div>

<img src="/aca-schip.svg" class="mx-auto mt-8 h-72 rounded-xl shadow-xl relative -left-12" />

<!--
Azure Container Apps is een serverless clouddienst waarmee je containers draait, zonder zelf Kubernetes of servers te beheren. Jij levert alleen je container aan. Azure regelt het schalen, zelfs terug naar nul om kosten te besparen, de netwerkbeveiliging en het verkeersbeheer.
-->

---

# Wat krijg je?

<img src="/krijg-7.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

- Geen Kubernetes-kennis nodig
- Schalen naar nul, op HTTP, queues of events
- Ingress, HTTPS en revisions ingebouwd
- Betalen per gebruik
- VNet-integratie en private endpoints

<!--
Je hebt geen Kubernetes-kennis nodig. Je schaalt automatisch, zelfs naar nul: geen verkeer, geen kosten. Ingress en certificaten zijn ingebouwd, en je draait in je eigen VNet. Standaard containers, dus je zit niet vast aan Azure.
-->

---

# Onder de motorkap

<img src="/motorkap-4.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Kubernetes + **KEDA** + **Dapr** + **Envoy**

Allemaal open source, allemaal door Azure beheerd

<!--
Onder de motorkap draait gewoon Kubernetes, maar die laag is verborgen. KEDA doet het schalen op basis van events, Dapr levert bouwstenen voor microservices en Envoy regelt het verkeer. Geschikt voor API's, microservices, jobs en achtergrondverwerking: alles wat in een container past.
-->

---

# Waarom weg van AKS?

<img src="/aks-kosten.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

AKS was stabiel. **Maar:**

- Zelf het cluster onderhouden en upgraden
- Nodes draaien 24/7, voor maar 4 workloads
- Steile leercurve: YAML, Helm, RBAC

<!--
AKS is Kubernetes in Azure: een eigen cluster dat je zelf beheert. Het was niet het probleem qua stabiliteit. Maar we betaalden voor nodes die 24/7 draaiden voor slechts vier workloads. En de upgrades en het onderhoud kostten veel tijd en Kubernetes-kennis.
-->

---

# Waarom weg van AKS (2)

- Kennis bij weinig mensen: zonder infra-team hangt het cluster af van **één of twee mensen** (bus factor 1)
- Incidenten en security? **Zijn van ons.**

<img src="/aks-buszijn.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

<!--
De bus factor: hoeveel mensen mogen er door een bus geraakt worden voordat het project stilvalt? Bij ons was dat één. Problemen met nodes, netwerk of kwetsbaarheden moeten wij zelf oplossen, zonder specialistisch team.
-->

---

# Eén commando en je app draait 😇

<img src="/mig-makkelijk.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Publieke URL. HTTPS. Cadeau.

**Dan komt de eis: alleen via het VNet 🔒**

<!--
Een container app maken lijkt in het begin heel makkelijk. Eén commando, en je krijgt een publieke URL en een certificaat erbij. Perfect voor een demo. Maar bij ons mag geen enkele applicatie of server publiek bereikbaar zijn. En daar begon de ellende.
-->

---

# Het Azure-woordenboek

<img src="/term-kantoor.svg" class="absolute right-8 bottom-4 w-96 rounded-xl" />

<div class="w-[55%]">

| | |
|---|---|
| **VNet / subnet** | je eigen virtuele LAN |
| **NSG** | de portier van je subnet |
| **Private endpoint** | een achterdeur met privé-IP |
| **Private DNS zone** | een geheim telefoonboek |

</div>
<!--
Eerst even wat terminologie. Zie je VNet als een kantoorgebouw met afgesloten afdelingen, de subnets. Bij elke afdeling staat een portier, de NSG, die bepaalt wie erin mag. Voor speciale diensten maak je een eigen ingang, het private endpoint, en DNS zorgt dat iedereen die vindt.
-->

---

# Alleen via het VNet

<img src="/aca-netwerk.svg" class="absolute right-8 bottom-8 w-[26rem] rounded-xl" />

- **Container App Environment** met eigen **subnet** (/27) en delegation
- **NSG** en **route table** erbij
- Key Vault, Service Bus, Storage en registry: ook privé

<!--
Container apps draaien in een container app environment. Dat komt in een eigen subnet, exclusief voor Container Apps. Alle diensten eromheen zijn alleen privé bereikbaar. Dat betekent dat je private endpoints en private DNS zones nodig hebt.
-->

---

# Ons VNet is geen eiland 🏝️

<img src="/hub-4.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

- **Hub-Spoke** netwerk
- Ons VNet is een **spoke**, gepeerd met de **firewall-hub** van BMW
- Alles naar buiten komt langs de firewall 🧱

<!--
De hub is het hoofdkantoor, met de firewall en de verbinding naar het bedrijfsnetwerk. Ons VNet is een spoke, een vestiging die aan het hoofdkantoor gekoppeld is. Verkeer naar buiten gaat eerst langs de firewall. Azure-diensten staan open, de rest is dicht.
-->

---

# Wachten op Tufin ⏳

<img src="/term-nsg-ignite.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Een link naar een externe URL werkt niet: je hebt een firewall rule nodig.

Vier ogen goedkeuren. Dan gemiddeld **3 dagen** wachten.

<!--
Een link naar een externe URL werkt niet zomaar, dan heb je een firewall rule nodig. Die vraag je aan en komt in Tufin terecht, het systeem waarin firewallregels worden beheerd en goedgekeurd. Voor die approval wacht je gemiddeld drie dagen. Plan dat dus vooruit, anders sta je stil.
-->

---

# Infrastructure as Code, behalve het deel dat je moet klikken

<img src="/term-pingpong.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

- 🖱️ **Portal**: VNet, service principal, DNS-zones aanvragen
- ⌨️ **Terraform**: subnets, NSG's, apps, endpoints
- 🖱️ **Portal** (alweer): DNS onboarden
- ⏳ **Tufin**: firewallregels

<!--
Alles als code in Terraform, dat is het doel. Maar in de praktijk lukt dat niet helemaal, we moeten afwisselen: VNet aanvragen in de portal, andere componenten in Terraform, DNS-zones weer onboarden in de portal, en firewallregels via Tufin. Dus niet alles kan in Terraform.
-->

---

# Ingress: wie mag erin?

<img src="/term-ingress.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

`external_enabled = true`

klinkt als *internet*, maar betekent in een interne environment: **iedereen in het VNet** 🤯

<!--
Ingress bepaalt welk verkeer je containers mag bereiken. Je hebt twee deuren: de buitendeur op environment-niveau, intern of publiek, en de binnendeur per container app: external of internal. In een interne environment betekent external dus alleen: iedereen in het VNet.
-->

---

# De frontend: een Azure App Service

<img src="/app-service-5.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

nginx-container met de Angular-app

- **VNet-integratie**: naar buiten
- **Private endpoint**: naar binnen

<!--
De frontend draait op een Azure App Service: een cloudplatform (PaaS) voor webapplicaties. VNet-integratie regelt het uitgaande verkeer, een private endpoint het inkomende. Je hebt allebei nodig, en vergeet je er één, vergeet het dan maar.
-->

---

# De DNS-hack 🕵️

<img src="/app-dns-4.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Custom domain = domeinvalidatie in de **publieke** DNS

Maar ons adres is **intern**...

→ publieke `TXT` + `CNAME` voor een interne naam

<!--
Wil je een custom domeinnaam, dan wil App Service bewijs van eigenaarschap in de publieke DNS, terwijl onze app volledig intern is. Dus moeten we een publieke CNAME en TXT zetten voor een interne naam. Het verkeer loopt pas daarna via de private DNS zone.
-->

---

# Front Door: de verkeersleider 🚦

<img src="/app-routes-4.svg" class="absolute right-8 bottom-12 w-[34rem] rounded-xl" />

- `/` → App Service (nginx)
- `/<service>/*` → container apps
- Alles via **Private Link**

<!--
Publiek verkeer komt binnen via Front Door. Die routeert de root naar de App Service en de services naar de container apps. Alles via Private Link. De moeilijkheid: elke private link moet je goedkeuren bij de doelresource zelf, dus op de App Service en op de container app environment. Daar kwamen we pas laat achter.
-->

---

# Logging: wat zegt de app nu?

<img src="/mon-stack-4.svg" class="absolute right-8 bottom-12 w-[26rem] rounded-xl" />

- Log Analytics: eerst **KQL** leren, dan 5 minuten wachten 😴
- Log stream: geen historie, geen zoeken
- Logs, traces, metrics: **op verschillende plaatsen, nul overzicht**

Ons alternatief: **Grafana · Loki · Tempo · Mimir** 🔥

<!--
De ingebouwde Azure-logging beviel niet: KQL, vertraging, en logs, traces en metrics op verschillende plaatsen. Dus hosten we zelf Grafana met Loki voor logs, Tempo voor traces en Mimir voor metrics, als container apps in dezelfde environment. Eindelijk alles op één plek.
-->

---

# Wat werd het bij ons?

<img src="/aca-landschap.svg" class="absolute right-8 bottom-8 w-[30rem] rounded-xl" />

**Internet** → Front Door (WAF) → Private Link → spoke VNet

**Intranet** → VPN → firewall-hub → spoke VNet

Per dienst een subnet met NSG, private endpoints en private DNS

<!--
Het eindresultaat. Jullie hebben nu 15 seconden om dit plaatje te lezen, succes! Internet komt binnen via Front Door, intranet via VPN en de firewall-hub. In ons VNet heeft elke dienst een eigen subnet met NSG, private endpoints en private DNS.
-->

---

# Wat nemen we mee?

<img src="/migratie.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

- Je applicatie is maar een deel van het verhaal
- Praat vroeg met de infra-architecten
- Leg alles vast als **Infrastructure as Code**
- *Serverless* = het netwerk blijft wél jouw probleem

<!--
Vier lessen. Je applicatie is een klein deel, de rest is netwerk, security en beheer. Praat vroeg met de infra-architecten, soms hebben ze nuttige tips. Leg alles vast als code. En bij serverless draai je nog steeds op servers, maar die zijn niet meer jouw probleem. Het netwerk blijft dat wel. Dank je wel!
-->

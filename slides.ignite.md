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

Wat komt er kijken bij een applicatie in de cloud? 20 slides, 15 seconden per slide

<!--
Goedemiddag! Vijf minuten, twintig slides. Ik laat zien wat er écht komt kijken bij het deployen van een applicatie in de cloud, aan de hand van onze migratie van AKS naar Azure Container Apps. Met de littekens erbij.
-->

---

# De tests zijn groen. Nu begint het pas.

<img src="/frame-4.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Niet de code, maar alles eromheen:

**netwerk · security · DNS · logging · frontend**

<!--
De build slaagt, de tests zijn groen. Dan begint het deployen pas. Als developer denk je aan een pipeline en een container, maar het meeste werk zit in alles eromheen: netwerk, security, DNS en logging.
-->

---

# Wat is een Azure Container App?

Een **serverless containerplatform**: containers draaien zonder zelf een cluster te beheren.

<img src="/aca-schip.svg" class="mx-auto mt-4 h-60 rounded-xl shadow-xl" />

<!--
Container Apps zit qua beheer tussen App Service en AKS in. Meer vrijheid dan App Service, minder werk dan AKS. Jij levert containers, Azure beheert het Kubernetes-cluster eronder.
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
Geen nodes, upgrades of manifests. Je schaalt automatisch, zelfs naar nul: geen verkeer, geen kosten. Ingress, certificaten en revisions zitten erin, en je draait in je eigen VNet. Standaard containers, dus geen lock-in.
-->

---

# Onder de motorkap

<img src="/motorkap-4.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Kubernetes + **KEDA** + **Dapr** + **Envoy**

Allemaal open source, allemaal door Azure beheerd

<!--
Onder de motorkap draait gewoon Kubernetes, maar die laag is verborgen. KEDA doet het schalen, Dapr de microservice-bouwstenen en Envoy het verkeer. Wij hoeven niets te installeren of te upgraden.
-->

---

# Waarom weg van AKS?

<img src="/aks-kosten.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

AKS was stabiel. **Maar:**

- Zelf het cluster onderhouden en upgraden
- Nodes draaien 24/7, voor maar 4 workloads
- Steile leercurve: YAML, Helm, RBAC

<!--
AKS was niet het probleem qua stabiliteit. Maar we betaalden voor nodes die 24/7 draaiden voor slechts vier workloads. En de upgrades en het onderhoud kostten veel tijd en Kubernetes-kennis.
-->

---

# Waarom weg van AKS (2)

- Kennis bij weinig mensen: zonder infra-team hangt het cluster af van **één of twee mensen** (bus factor 1)
- Incidenten en security? **Zijn van ons.**

<img src="/aks-buszijn.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

<!--
De bus factor: hoeveel mensen mogen er door een bus geraakt worden voordat het project stilvalt? Bij ons was dat één. Problemen met nodes, netwerk of kwetsbaarheden lossen wij zelf op, zonder specialistisch team.
-->

---

# Eén commando en je app draait 😇

<img src="/mig-makkelijk.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Publieke URL. HTTPS. Cadeau.

**Dan komt de eis: alleen via het VNet 🔒**

<!--
Een container app maken is in het begin heel makkelijk. Eén commando, publieke URL, certificaat erbij. Perfect voor een demo. Maar bij ons mag niets publiek bereikbaar zijn. En daar begon het gedoe.
-->

---

# Alleen via het VNet

<img src="/aca-netwerk.svg" class="absolute right-8 bottom-8 w-[26rem] rounded-xl" />

- Environment in een eigen **subnet** (/27, delegation)
- **NSG** en **route table** erbij
- Key Vault, Service Bus, Storage en registry: ook privé

<!--
Geen publiek endpoint betekent: de environment in een eigen subnet met eisen aan grootte en delegation. Daarnaast moeten alle diensten eromheen ook privé bereikbaar zijn. Dat vraagt private endpoints en private DNS.
-->

---

# Het Azure-woordenboek

<img src="/term-vnet.svg" class="absolute right-8 bottom-4 w-80 rounded-xl" />

| | |
|---|---|
| **VNet / subnet** | je eigen virtuele LAN |
| **NSG** | de uitsmijter van je subnet |
| **Route table** | het verkeersbord |
| **Private endpoint** | een achterdeur met privé-IP |
| **Private DNS zone** | een geheim telefoonboek |

<!--
Even de begrippen. Een VNet is je eigen netwerk, een subnet een stukje daarvan. De NSG is de uitsmijter, de route table het verkeersbord. Een private endpoint is een achterdeur naar een Azure-dienst, en de private DNS zone het telefoonboek erbij.
-->

---

# Hub en spoke: ons VNet is geen eiland

<img src="/hub-4.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Ons VNet is een **spoke**, gepeerd met de **firewall-hub** van BMW

Alles naar buiten komt langs de portier 🛂

<!--
Ons VNet hangt aan een centrale firewall-hub. Een route table stuurt al het uitgaande verkeer eerst langs die firewall. Azure-diensten staan open, de rest is dicht.
-->

---

# Wachten op Tufin ⏳

<img src="/term-nsg.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Extra URL nodig? Aanvragen in het Manage Portal.

Vier ogen goedkeuren. Dan **±15 minuten** wachten.

<!--
Wil je naar een externe URL, dan vraag je een whitelisting aan in het Manage Portal. Die wordt in Tufin door vier ogen goedgekeurd, en dan wacht je zo'n vijftien minuten. Plan dat dus vooruit in je ontwikkelwerk.
-->

---

# Infrastructure as Code, behalve het deel dat je moet klikken

<img src="/term-pingpong.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

- 🖱️ **Portal**: VNet, service principal, DNS-zones aanvragen
- ⌨️ **Terraform**: subnets, NSG's, apps, endpoints
- 🖱️ **Portal** (alweer): DNS onboarden
- ⏳ **Tufin**: firewallregels

<!--
Alles in Terraform, was het idee. In de praktijk wisselen we af: VNet aanvragen in de portal, infra in Terraform, DNS-zones weer onboarden in de portal, en firewallregels via Tufin. Eén commando bestaat niet.
-->

---

# Ingress: wie mag erin?

<img src="/term-ingress.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

`external_enabled = true`

klinkt als *internet*, maar betekent in een interne environment: **iedereen in het VNet** 🤯

<!--
Ingress heeft twee knoppen: de environment en de app. external_enabled klinkt als internet, maar in een interne environment betekent het alleen: iedereen in het VNet. Het internet komt bij ons via Front Door, collega's via VPN.
-->

---

# De frontend: een App Service

<img src="/app-service-5.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

nginx-container met de Angular-app

- **VNet-integratie**: naar buiten
- **Private endpoint**: naar binnen

<!--
De frontend draait als nginx-container op een App Service, met de bestanden in Blob Storage. VNet-integratie regelt het uitgaande verkeer, een private endpoint het inkomende. Je hebt meestal allebei nodig, en dat is een veelgemaakte fout.
-->

---

# De DNS-hack 🕵️

<img src="/app-dns-4.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

Custom domain = domeinvalidatie in de **publieke** DNS

Maar ons adres is **intern**...

→ publieke `TXT` + `CNAME` voor een interne naam

<!--
De lastigste stap. App Service wil bewijs van eigenaarschap in de publieke DNS, terwijl onze app volledig intern is. Dus zetten we een publieke CNAME en TXT voor een interne naam. Het echte verkeer loopt daarna via de private DNS zone.
-->

---

# Front Door: de verkeersleider 🚦

<img src="/app-routes-4.svg" class="absolute right-8 bottom-12 w-[34rem] rounded-xl" />

- `/` → App Service (nginx)
- `/<service>/*` → container apps
- Alles via **Private Link**

<!--
Publiek komt het verkeer binnen via Front Door. Die routeert de root naar de App Service en de services naar de container apps, allemaal via Private Link. Zo blijft het internet buiten het VNet.
-->

---

# Logging: wat zegt de app nu?

<img src="/mon-stack-4.svg" class="absolute right-8 bottom-12 w-[26rem] rounded-xl" />

- Log Analytics: eerst **KQL** leren, dan 5 minuten wachten 😴
- Log stream: geen historie, geen zoeken
- Logs, traces, metrics: **drie schermen, nul overzicht**

Ons alternatief: **Grafana · Loki · Tempo · Mimir** 🔥

<!--
De ingebouwde Azure-logging beviel niet: KQL, vertraging en losse schermen. Dus hosten we zelf Grafana met Loki voor logs, Tempo voor traces en Mimir voor metrics, als container apps in dezelfde environment. Eindelijk alles op één plek.
-->

---

# Wat werd het bij ons?

<img src="/aca-landschap.svg" class="absolute right-8 bottom-8 w-[30rem] rounded-xl" />

**Internet** → Front Door (WAF) → Private Link → spoke VNet

**Intranet** → VPN → firewall-hub → spoke VNet

Per dienst een subnet met NSG, private endpoints en private DNS

<!--
Het eindresultaat. Internet komt binnen via Front Door met WAF en Private Link. Intranet via VPN en de firewall-hub. In ons spoke-VNet heeft elke dienst een eigen subnet met NSG, private endpoints en private DNS. Container apps, App Service en Grafana-stack erin.
-->

---

# Wat nemen we mee?

<img src="/migratie.svg" class="absolute right-12 bottom-16 w-96 rounded-xl" />

- Je applicatie is maar een deel van het verhaal
- Praat vroeg met de netwerk- en firewallbeheerders
- Leg alles vast als **Infrastructure as Code**
- *Serverless* = het netwerk blijft wél jouw probleem

<!--
Vier lessen. Je applicatie is een klein deel, de rest is netwerk, security en beheer. Praat vroeg met de mensen met de sleutels. Leg alles vast als code. En serverless betekent niet geen servers, maar dat het niet meer jouw probleem is. Het netwerk blijft dat wel. Dank je wel!
-->

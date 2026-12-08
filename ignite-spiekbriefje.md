# Ignite spiekbriefje: kernzin per slide

1. **Titel:** Wat komt er kijken bij een app in de cloud? Het was niet met één commando.
2. **Tests groen:** Het lastige zit in het opzetten, niet in de code.
3. **Wat is ACA:** Jij levert de container, Azure beheert de servers.
4. **Wat krijg je:** Geen Kubernetes-kennis nodig, schaalt naar nul, in je eigen VNet.
5. **Onder de motorkap:** Kubernetes verborgen, met KEDA, Dapr en Envoy.
6. **Waarom weg van AKS:** Eigen cluster, eigen beheer, hoge kosten.
7. **Waarom weg (2):** Kennis bij weinig mensen, bus factor 1.
8. **Eén commando:** Publieke URL, maar bij ons mag niets publiek.
9. **Woordenboek:** Netwerk is een kantoorgebouw met portiers.
10. **Alleen via VNet:** Eigen subnet, private endpoints, private DNS.
11. **Hub en spoke:** Ons VNet hangt aan het hoofdkantoor, verkeer gaat langs de firewall.
12. **Tufin:** Externe URL betekent firewall rule, gemiddeld 3 dagen wachten.
13. **IaC:** Het doel is alles in Terraform, maar dat lukt niet helemaal.
14. **Ingress:** Twee deuren, en external betekent iedereen in het VNet.
15. **App Service:** VNet-integratie én private endpoint, anders werkt het niet.
16. **DNS-hack:** Publieke TXT en CNAME voor een interne naam.
17. **Front Door:** Alles via Private Link, en de private links moet je goedkeuren.
18. **Logging:** Azure-logging staat verspreid, dus eigen Grafana-stack.
19. **Wat werd het:** Grap over 15 seconden, dan internet en intranet.
20. **Wat nemen we mee:** Praat vroeg met de infra-architecten. Dank je wel!

---
last_reviewed: 2026-12-01
owner: info@conduction.nl
---

# Traefik als opvolger van ingress-nginx

## Waarom

`kubernetes/ingress-nginx` is in maart 2026 door upstream gearchiveerd: geen
CVE-patches meer. De meeste workloads komen uit externe Helm-charts die een
`Ingress` renderen, en voor Envoy Gateway (zie [gateway-api.md](gateway-api.md))
moet per tenant een `HTTPRoute` komen en de DNS om naar een tweede
loadbalancer. Dat kost veel werk per tenant.

Traefik met de `kubernetesIngressNGINX`-provider leest dezelfde `Ingress`-objecten
(class `nginx`, inclusief de `nginx.ingress.kubernetes.io/*`-annotaties) en
neemt het verkeer over op **hetzelfde** publieke IP. Apps en DNS veranderen niet.
Envoy Gateway blijft de route voor tenants die naar `HTTPRoute` gaan; de twee
bijten elkaar niet.

## Hoe

1. Traefik draait naast ingress-nginx, in de namespace van de LB-Service
   (een Service kan alleen pods in zijn eigen namespace selecteren). Traefik's
   eigen Service is `ClusterIP`.
2. De switch: alleen de `selector` en `targetPort`s van de bestaande
   LoadBalancer-Service gaan naar de Traefik-pods. Het IP en de OpenStack-LB
   blijven staan. Terugdraaien is dezelfde patch andersom, zolang de
   nginx-pods nog draaien.
3. Na een observatieperiode: `helm uninstall` van ingress-nginx. De Service en
   de IngressClass `nginx` hebben `helm.sh/resource-policy: keep` en blijven
   staan.
4. Een Application `edge-<cluster>` adopteert die Service en IngressClass, met
   `Prune=false,Delete=false` op beide objecten.

## Wie bezit wat

| Waar | Wat |
|---|---|
| `argo/projects/ingress-migration.yaml` | AppProject: alleen de gemigreerde clusters, alleen de namespace van hun LB-Service; staat de cluster-scoped `IngressClass` toe |
| `argo/applications/traefik-<cluster>.yaml` | Traefik (chart `traefik/traefik`, gepind) op dat cluster |
| `traefik/<cluster>/values.yaml` | de values, afgeleid van de live nginx-configuratie (gegenereerd, elke waarde verklaard in de bijbehorende `decisions.md`) |
| `edge/<cluster>/` en `argo/applications/edge-<cluster>.yaml` | komen pas na `helm uninstall` (stap 4) |

Per cluster een eigen Application-naam: één Argo CD beheert meerdere clusters.

## Wat afwijkt van de andere Applications, en waarom

- **Geen `resources-finalizer`, `prune: false`.** Na de switch ís Traefik de
  edge. Het verwijderen van de Application mag Traefik nooit meenemen.
- **Applications en AppProject worden met de hand toegepast** (`kubectl apply`
  op het Argo CD-cluster), zoals elk onderdeel in deze repo.
- **Geen `helm upgrade` op ingress-nginx na de switch**: dat zet de
  nginx-selector terug op de Service.

## Clusters

| Cluster | Namespace | Stand |
|---|---|---|
| test-accept | `default` (release `loadbalancer`) | Traefik naast nginx; switch volgt na de parity-test |

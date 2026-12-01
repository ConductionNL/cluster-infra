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
   de IngressClass `nginx` blijven staan dankzij `helm.sh/resource-policy: keep`
   (zie hieronder).
4. Een Application `edge-<cluster>` adopteert die Service en IngressClass, met
   `Prune=false,Delete=false` op beide objecten.

## Wie bezit wat

| Waar | Wat |
|---|---|
| `argo/projects/ingress-migration.yaml` | AppProject: alleen de gemigreerde clusters, alleen de namespace van hun LB-Service; staat de cluster-scoped `IngressClass` toe |
| `argo/applications/traefik-<cluster>.yaml` | Traefik (chart `traefik/traefik`, gepind) op dat cluster |
| `traefik/<cluster>/values.yaml` | de values, afgeleid van de live nginx-configuratie; waarden die een nginx-instelling spiegelen noemen die in een comment |
| `edge/<cluster>/` en `argo/applications/edge-<cluster>.yaml` | komen pas na `helm uninstall` (stap 4) |

Per cluster een eigen Application-naam: één Argo CD beheert meerdere clusters.

## Wat je moet weten voor je iets aanraakt

**`resource-policy: keep` zit in de release-values, niet in de chart.** Helm
leest de policy uit het release-manifest, dus `kubectl annotate` helpt niet.
De keep-annotaties zijn vóór de switch via de values van de ingress-nginx-release
gezet (`controller.service.annotations` en
`controller.ingressClassResource.annotations`; die laatste bestaat pas vanaf
chart 4.11.0). Controleer het per cluster vlak voor `helm uninstall`:

    helm -n <namespace> get manifest <release> | grep -B2 resource-policy

Beide objecten moeten erin staan. Zonder keep op de Service verdwijnt bij de
uninstall het publieke IP; zonder keep op de IngressClass stopt Traefik met
routeren van alle Ingresses met `ingressClassName: nginx` tot `edge` hem
terugzet.

**PROXY-protocol volgt de loadbalancer, per cluster.** Stuurt de OpenStack-LB
een PROXY-header (annotatie `loadbalancer.openstack.org/proxy-protocol` op de
Service, `use-proxy-protocol: "true"` in de nginx-ConfigMap), dan heeft Traefik
`ports.{web,websecure}.proxyProtocol.trustedIPs` nodig; zonder sluit elke
verbinding direct na de switch. Een parity-test via port-forward of ClusterIP
ziet dat niet, alleen verkeer via het publieke IP.

| Cluster | PROXY-protocol | Hoe vastgesteld |
|---|---|---|
| test-accept | nee | geen proxy-protocol-annotatie op de Service, `use-proxy-protocol: "false"`, en TLS via het publieke IP komt direct bij de controller aan |

**Snippets staan aan, en dat is hier geen injectie.**
`allowSnippetAnnotations: true` spiegelt nginx: zonder zouden de
`server-snippet`/`configuration-snippet`-Ingresses hun gedrag verliezen.
[gateway-api.md](gateway-api.md) noemt snippet-injectie het eigenlijke probleem
van ingress-nginx: daar wordt de tekst letterlijk nginx-configuratie, inclusief
Lua. Bij Traefik komt er geen tekst in een configuratie terecht: de provider
vertaalt een vaste lijst directives naar eigen gedrag (headers zetten, `set`,
`if`, `return`, `location`, en in `configuration-snippet` ook `rewrite`); andere
directives worden niet uitgevoerd. Dat maakt van een snippet routering en
headers, geen willekeurige proxyconfiguratie.

**Timeouts.** `readTimeout: 3600s` op beide entrypoints. Bij Traefik dekt die
het héle request inclusief body, en is het ook de enige header-timeout (nginx
heeft daar 60s voor). 0 zou trage headers onbeperkt toestaan; de default van 60s
breekt trage uploads af. 3600s is de langste `proxy-read-timeout` die in gebruik
is; gechunkte Nextcloud-uploads blijven daar ver onder.
`lifeCycle.graceTimeOut: 240s` (nginx' `worker-shutdown-timeout`) binnen
`terminationGracePeriodSeconds: 300`: lopende requests krijgen bij een rollout
de tijd. Traefik's eigen default is 10s.

## Wat afwijkt van de andere Applications, en waarom

- **Geen `resources-finalizer`, `prune: false`.** Na de switch ís Traefik de
  edge. Het verwijderen van de Application mag Traefik nooit meenemen.
- **Applications en AppProject worden met de hand toegepast** (`kubectl apply`
  op het Argo CD-cluster), zoals elk onderdeel in deze repo.
- **Geen `helm upgrade` op ingress-nginx na de switch**: dat zet de
  nginx-selector terug op de Service.

## Reikwijdte van het AppProject

De Traefik-chart heeft CRD's, ClusterRoles en ClusterRoleBindings nodig, dus
het project staat die toe. Daarmee heeft wie in `main` van deze repo kan mergen
in feite cluster-admin op de doelclusters. Dat is hetzelfde vertrouwensmodel
als `cluster-infra` op het Argo CD-cluster; de bescherming zit in review en
branch-protectie op `main`, niet in het project.

## Clusters

| Cluster | Namespace | Stand |
|---|---|---|
| test-accept | `default` (release `loadbalancer`) | Traefik naast nginx; switch volgt na de parity-test |

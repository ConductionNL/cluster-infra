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
2. Vóór de switch: een vergelijkingstest. Per host en pad gaan dezelfde
   verzoeken rechtstreeks naar de Service van nginx én die van Traefik, en
   worden status, redirect, certificaat en HSTS-header vergeleken. Pas als die
   gelijk zijn (of een verschil bewust geaccepteerd is) volgt de switch.
3. De switch: alleen de `selector` en `targetPort`s van de bestaande
   LoadBalancer-Service gaan naar de Traefik-pods. Het IP en de OpenStack-LB
   blijven staan. Terugdraaien is dezelfde patch andersom, zolang de
   nginx-pods nog draaien.
4. Na een observatieperiode: `helm uninstall` van ingress-nginx. De Service en
   de IngressClass `nginx` blijven staan dankzij `helm.sh/resource-policy: keep`
   (zie hieronder).
5. Een Application `edge-<cluster>` adopteert die Service en IngressClass, met
   `Prune=false,Delete=false` op beide objecten.

## Wie bezit wat

| Waar | Wat |
|---|---|
| `argo/projects/ingress-migration.yaml` | AppProject voor de gemigreerde clusters; doel-namespace is die van hun LB-Service, maar cluster-scoped objecten mogen ook (zie § Reikwijdte) |
| `argo/applications/traefik-<cluster>.yaml` | Traefik (chart `traefik/traefik`, gepind) op dat cluster |
| `traefik/<cluster>/values.yaml` | de values, afgeleid van de live nginx-configuratie; waarden die een nginx-instelling spiegelen noemen die in een comment |
| `edge/<cluster>/` en `argo/applications/edge-<cluster>.yaml` | komen pas na `helm uninstall` (stap 5) |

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
verbinding direct na de switch. De vergelijkingstest gaat rechtstreeks naar de
Services en ziet dat niet; alleen verkeer via het publieke IP laat het zien.

| Cluster | PROXY-protocol | Vastgesteld op | Hoe |
|---|---|---|---|
| test-accept | nee | 2026-12-01 | `kubectl -n default get svc loadbalancer-ingress-nginx-controller -o jsonpath='{.metadata.annotations}'` (geen proxy-protocol-annotatie); `use-proxy-protocol: "false"` in de ConfigMap; `openssl s_client` op het publieke IP krijgt direct het certificaat van de controller (met PROXY-protocol zou nginx die verbinding weigeren) |

**HTTP/2 gaat bij de switch bewust weer aan.** Op nginx staat HTTP/2 sinds
2026-12-01 uit (`use-http2: "false"` in de release-values) als mitigatie voor
de nginx2root-kwetsbaarheden CVE-2026-123007 en CVE-2026-123633, die in de
HTTP/2-afhandeling van nginx zitten. Traefik gebruikt die code niet, en voor
CVE-2026-118899 (de TLS 1.3-request-body-loop) helpt alleen de overstap. HTTP/2
terugkrijgen is daarmee een van de redenen om te migreren: na de switch
onderhandelen clients weer `h2`. Er komt dus geen TLSOption die Traefik op
`http/1.1` vastzet.

**Snippets staan aan, en dat is hier geen injectie.**
`allowSnippetAnnotations: true` spiegelt nginx: zonder zouden de
`server-snippet`/`configuration-snippet`-Ingresses hun gedrag verliezen.
[gateway-api.md](gateway-api.md) noemt snippet-injectie het eigenlijke probleem
van ingress-nginx: daar wordt de tekst letterlijk nginx-configuratie, inclusief
Lua. Bij Traefik komt er geen tekst in een configuratie terecht: een snippet
wordt geparsed en vertaald naar een eigen middleware, met een vaste lijst
directives (Traefik v3.7, `pkg/middlewares/ingressnginx/snippet/directive_context.go`):

`add_header`, `more_set_headers`, `more_clear_headers`, `more_set_input_headers`,
`more_clear_input_headers`, `proxy_set_header`, `proxy_hide_header`,
`proxy_method`, `auth_request_set`, `set`, `if`, `return`, `rewrite`, `allow`,
`deny`, `expires`, en `location` (alleen in `server-snippet`).

Elke directive mag alleen in bepaalde contexten (`if` niet binnen `if`,
`proxy_set_header` niet binnen `if`). **Een directive buiten de lijst wordt niet
overgeslagen:** de snippet-middleware kan dan niet gebouwd worden, en de
routers van dat Ingress komen niet op. Daarom wordt elke snippet vóór de
switch tegen deze lijst gecontroleerd. Een snippet is bij Traefik dus routering,
headers en toegangsregels, geen willekeurige proxyconfiguratie.

**Timeouts.** `readTimeout: 3600s` op beide entrypoints. Bij nginx zijn dit
twee instellingen aan de clientkant: `client_header_timeout` en
`client_body_timeout`, beide 60s en per leesactie, zonder limiet op het hele
request. Traefik heeft er één, en die geldt voor het héle request inclusief
body; het is ook de enige header-timeout.

De waarde volgt uit de uploads die we toestaan. De grootste eindige
`proxy-body-size` op test-accept is 4G (één Ingress heeft geen limiet). 4 GiB
over een upstream van 10 Mbit/s duurt ongeveer 55 minuten; de default van 60s
zou zo'n upload afbreken. Gechunkte Nextcloud-uploads (web, desktop, mobiel)
blijven ver onder de 3600s.

De prijs: een client kan een verbinding tot een uur openhouden door headers
traag te sturen (slowloris). Bij nginx is dat na 60s voorbij. Een open
verbinding kost Traefik weinig, en we accepteren dat risico; zien we misbruik,
dan gaat de waarde omlaag en moeten grote niet-gechunkte uploads via een eigen
entrypoint.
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
het project staat die toe. Wie een Application in dit project kan aanmaken of
wijzigen, heeft daarmee in feite cluster-admin op de doelclusters. Dat kan langs
twee wegen:

- **Een merge in `main`** van deze repo (review en branch-protectie).
- **Rechtstreeks in Argo CD, zonder merge.** `sourceRepos` bevat de
  Traefik-chartrepo, dus een Application kan de chart met inline values
  (inclusief `extraObjects`) gebruiken. Volgens `argocd/patches/argocd-rbac-cm.yaml`
  mogen dat `kc-admins` (`role:admin`) en het account `syncbot`
  (`applications, create, */*` en `update, */*`).

Dat is bewust zo gelaten: `kc-admins` zijn al beheerders, en `syncbot` heeft
dezelfde rechten op het project `cluster-infra`. Wordt RBAC per project
ingeperkt, dan hoort dit project erbij.

## Clusters

| Cluster | Namespace | Stand |
|---|---|---|
| test-accept | `default` (release `loadbalancer`) | Traefik naast nginx; switch volgt na de vergelijkingstest |

De resource-requests van de Traefik-pods zijn overgenomen van nginx (100m CPU,
90Mi, geen limiet): dezelfde capaciteit als vandaag. Requests zijn geen limiet,
dus er wordt niets afgeknepen. Na de observatieperiode worden ze op echt
verbruik bijgesteld.

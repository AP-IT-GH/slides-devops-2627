# Monitoring

note:

- optimaliseren lokale development is relatief transparant
  - debuggers
    - (check even dat werking breakpoints,... gekend is)
  - log files
  - benchmarks
- container stacks: lastiger
  - andere tools om gedrag en performance te inspecteren:
    - health checks
    - logaggregatie
    - tracing
    - metrics
  - vaak aparte tools voor het verzamelen van data en visualiseren ervan

---

## Health checks

``` yaml
services:
  db:
    image: postgres:16
    healthcheck:
      # voor webapps vaak vorm van curl
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s

  app:
    image: myapp
    # depends_on hebben we eerder al gezien
    # maar kijkt standaard gewoon of container er is
    depends_on:
      db:
        condition: service_healthy
```

---

## Logs

note:

- "gebeurtenis X" heeft zich voorgedaan in het systeem
- typisch opgenomen in een log file, met timestamp
- vergelijk met print statements in code, maar met controle over afhandeling en niveaus

---

Vlak of gestructureerd

```text
[DEBUG] 127.0.0.1 alice Alice [06/May/2021:11:26:42 +0200] "GET / HTTP/1.1" 200 3477
``` 

```json
{
  "level": "debug",
  "ip_address": "127.0.0.1",
  "user_identifier": "alice",
  "user_authentication": "Alice",
  "timestamp": "06/May/2021:11:26:42 +0200",
  "request_method": "GET",
  "request_url": "/",
  "protocol": "HTTP/1.1",
  "status_code": 200,
  "response_size": 3477
}
```

---

Aggregatie

note:
- logs gaan naar soort database
  - worden op uniforme wijze doorzoekbaar gemaakt (bv. met SQL-achtige taal)
- LogTail, Loggly, Logstash,...
- compatibiliteit is goede reden om logging niet te ad hoc te doen maar met de tools van je stack

---

## Metrics

note:
- vooral numerieke (of toch groepeerbare) data
- minder free-form, meer bedoeld als iets om te optimaliseren
- voorbeelden:
  - doorvoer (i.e. aantal request/response cycli)
  - resource usage (zijn we wel de geschikte hardware aan het gebruiken)?
  - aantal applicatiefouten
  - ...
- minder context over individuele gebeurtenissen (bv. "aantal applicatiefouten" is iets heel anders dan een volledige stack trace voor één specifieke fout, die we zouden loggen)
- typisch: eerst breed "overview", dan inzoomen via logs
- intuïtief visualiseerbaar
- verzamelen gebeurt bijvoorbeeld met Prometheus
- weergave gebeurt bijvoorbeeld met Grafana

---

Tracing

![call graph](./afbeeldingen/call-graph.png)

note:
- een pad doorheen de code achterhalen
- zie als een uitbreiding op het uittekenen van een call graph
  - call stack is momentopname van waar we in de call graph zitten
  - kan dit zien in debugger

---

Gedistribueerde tracing

![gedistribueerde tracing](./afbeeldingen/distributed-tracing.png)

note:

- gedistribueerde tracing is lastiger
  - vereist "instrumentaliseren" van onze diensten
- verzamelen kan bv. met OpenTelemetry
- visualisatie kan bv. met Zipkin

---

"en/en" verhaal

---

Werking Prometheus

![werking prometheus](./afbeeldingen/architectuur-prometheus.png)

note:
- server komt te weten welke services er zijn (hier via Kubernetes, maar kan ook via Docker Compose of Swarp)
  - "TSDB" staat voor "time series database"
    - database geoptimaliseerd voor het opmeten van zelfde waarden doorheen de tijd
- applicatiecode wordt eventueel aangepast om metrieken te kunnen verzamelen ("instrumentation")
  - "pull metrics" op de figuur betekent dat we die data gaan ophalen
- PromQL is querytaal (zoals SQL dat ook is) specifiek om metrics uit Prometheus te verzamelen

---

Demo: Prometheus+Grafana(+Express.js)

note:
- https://grafana.com/docs/grafana/latest/getting-started/get-started-grafana-prometheus/ eerst doorlezen
  - installatie node exporter is eigenlijk gewoon uitpakken van uitvoerbare file
  - images zoals `ubuntu/node-exporter` voor Docker
    - geeft info over de host node, dus één per node in een swarm, één in totaal in Docker Compose dus
  - Prometheus zelf:
    - `prometheus.yml` als config file
      - moeten hier aangeven welke nodes we willen monitoren
    - ook Docker image voor, bijvoorbeeld `ubuntu/prometheus`
      - we moeten `prometheus.yml` voorzien (bv. via bind mount)
        - hier werkt localhost:9100/metrics niet, want "localhost" verwijst naar de Prometheus container
        - kunnen de exporter wel aansluiten op een gemeenschappelijk netwerk
  - Grafana opzetten: officiële `grafana/grafana` image
    - let op met Prometheus config van website: die is voor Grafana **Cloud**, niet voor self-hosted
      - Grafana zal queries naar Prometheus sturen (zie figuur eerder), maar data wordt niet verstuurd
  - kijk wat [hier](https://grafana.com/docs/grafana-cloud/send-data/metrics/metrics-prometheus/prometheus-config-examples/docker-compose-linux/) van toepassing is en pas aan aan context
- check via `localhost:9090/targets` waar Prometheus data haalt (en of targets gecontacteerd kunnen worden)
- log in op Grafana (eerst met admin/admin), voeg data source toe, maak een klein dashboard, bekijk wat visualisaties
- zet (indien tijd) Express.js app op met middleware om metrics te verzamelen
  - voorbeeldconfiguratie uitgewerkt: `https://github.com/v-nys/voorbeeld-setup-grafana-express`

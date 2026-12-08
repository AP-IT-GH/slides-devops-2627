# Deployment

note:

- nodige tools en technieken gezien, nu nog bekijken wat verandert als we naar publieke Internet overstappen
- zelf een applicatie gemaakt die je online wil zetten? ⇒ volg deze stappen

---

## VPS huren

note:

- tal van providers: Azure, AWS, DigitalOcean, **Hetzner**,...
  - gebruik graag Hetzner omdat die heel flexibele pricing heeft en technologieneutraal is
- kan zijn dat je stappen kan skippen als je bij zelfde provider al zaken hebt geregistreerd zoals SSH keys
- ARM vs x86: check compatibiliteit Docker images, voor populaire images vind je vaak beide
- firewall: denk na over wat je nodig hebt, waarschijnlijk SSH + wat vermeld wordt onder Traefik entrypoints
- veronderstel niet meteen dat je een zware machine nodig hebt
  - voeg metrics toe als je twijfelt!
- kies een locatie die dicht bij je verwachte gebruikers ligt
- kies een Linuxdistributie waarop je weet hoe je zaken installeert...
- publiek IPv4: kost geld, maar is het normaal wel waard
- SSH key invullen: **public**, zoals (bijna) altijd
- volumes = extra opslag, niet echt nodig
- firewalls: bekijk wat je nodig hebt, sluit de rest!
  - hoeft geen bovengrens in te vullen indien het om één poort gaat
- backups: merk op wat er staat over volumes!
- placement groups: niet vereist als je gewoon één server wil opzetten
- labels: manier om servers te "taggen" zodat je later operaties kan toepassen op alle resources met een (combinatie van) tag(s)

---

## [cloud-init.yaml](https://community.hetzner.com/tutorials/basic-cloud-config)

note:
- aanpassingen tijdens demo:
  - user `admin` (niet zelfde als root, die is er sowieso!)
  - public key nog eens invullen
  - SSH hardening ⇒ met voorbeeld hier betekent dat andere poort en extra firewallregel!
  - Docker (Compose) installeren en admin toevoegen aan de groep
    - https://gist.github.com/kfrncs85/3fdbdb51114698296fe2a6f50b786510
  - Vim installeren
- voordeel: makkelijk nieuwe gelijkaardige servers op te zetten
- **opgelet**: configuratie kan bij klein foutje volledig genegeerd worden, dan staat blanco machine klaar
  - kan op machine in kwestie beginnen met `cloud-init --help`
    - https://cloudinit.readthedocs.io/en/latest/howto/debug_user_data.html#check-user-data-cloud-config indien nodig
  - kan eventueel eerst uittesten met Ubuntu Server in lokale VM of met Multipass
- ufw is firewall op de server, Hetzner firewall filtert voor de VPS bereikt wordt
- ter referentie:
  ```yaml
  #cloud-config
  groups:
    - docker
  
  users:
    - name: vincentn
      groups: users, admin, docker
      sudo: ALL=(ALL) NOPASSWD:ALL
      shell: /bin/bash
      ssh_authorized_keys:
        - "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDayzD/OPU9AGtc1J39gwZKBtgH5I3V0OQRxGPklf1hNJR6ShqYdOlKmacsfd65LSzMEZxihJUMOHyJ4T0rbGK2BKQXgEW/s30B3gsWPUg2mHpWdUiLdrNjAYP/UOuw2CdXv8xVBrDPXwiYQPGtVmSc2Xa4hAucn4OHBOThBcRqS0VyVlXMbD7Tqp20whS+5WookQvj1GCiPL7aCUrZdsHI5VBiMXP2Pk7QQwBeo4qyIC+Epz3exRqYIcYLl1x3pwSdHJH3rMqaO+ZsX8VYohGrOldu2i+CuGWFf7TEOpvSTZWzk1ZLSXR5z+jfA7d6nYYIW6VyVmKUTHxdeXaC447B7JOvyL4SiODakUy98yWnUmL2gVMnscCRfEKzocwzi5sqRGJp9lxNdYTHQ1OYuJCChHzhd6hbKGHROqJSDj4lhgv+nDl1a6L7rAbefhAm9uRO1khYmZYgY+0uPRqtMEJDqTxv1uyl+D/MKzQglv8W829wnsn9Ipz3fpHlD1XphX8= vincentn@nixos"
  packages:
    - ufw
    - docker.io
    - docker-compose
    - neovim
    - unattended-upgrades
  package_update: true
  package_upgrade: true
  runcmd:
    - reboot
  ```

---

## (sub)domein registreren

note:

- onthoud: niet ogenblikkelijk (gebruik https://www.whatsmydns.net/)
- Hetzner biedt tegenwoordig zelf ook DNS aan, maar demo is met subdomein van reeds aangekocht parent domain (dat is dan gratis)

---

## LetsEncrypt

note:

- https://doc.traefik.io/traefik/reference/install-configuration/tls/certificate-resolvers/overview/ en https://doc.traefik.io/traefik/reference/install-configuration/tls/certificate-resolvers/acme/ zijn hier de referenties
  - merk op: niet genoeg resolver in te stellen, moeten op niveau routers ook instellen
    - TLS op niveau entrypoint maakt het gewoon **mogelijk** voor routers!
- ACME = Automatic Certificate Management Environment
- kan alleen als je machine op het publieke Internet staat en in DNS geregistreerd is
  - Traefik contacteert eigenlijks LetsEncrypt om een certificaat aan te vragen, LetsEncrypt checkt of IP-adres aanvrager matcht met wat in DNS aanwezig is
- start **altijd** met "staging" server
  - vervelend: Traefik docs geven URL voor die van LetsEncrypt niet meer
    - de juiste waarde is: "https://acme-staging-v02.api.letsencrypt.org/directory"
  - pas aan naar "gewone" server wanneer je een self-signed certificaat hebt van LetsEncrypt
  - indien je dit vergeet, kan je tijdelijk geblokkeerd worden
  - check het self-signed certificaat: het zou van LetsEncrypt moeten komen
    - zo ja: switch server!
- voorbeeld:
  ```yaml
  services:
    traefik:
      image: traefik:v3.4
      container_name: traefik
      restart: unless-stopped
      security_opt:
        - no-new-privileges:true
  
      networks:
       # Connect to the 'traefik_proxy' overlay network for inter-container communication across nodes
        - proxy
  
      ports:
        - "80:80"
        - "443:443"
        - "8080:8080"
  
      volumes:
        - /var/run/docker.sock:/var/run/docker.sock:ro
        - ./letsencrypt:/letsencrypt
  
      command:
        # EntryPoints
        - "--entrypoints.web.address=:80"
        - "--entrypoints.web.http.redirections.entrypoint.to=websecure"
        - "--entrypoints.web.http.redirections.entrypoint.scheme=https"
        - "--entrypoints.web.http.redirections.entrypoint.permanent=true"
        - "--entrypoints.websecure.address=:443"
        - "--entrypoints.websecure.http.tls=true"
        - "--certificatesresolvers.le.acme.email=vincentn@programming-emu.com"
        - "--certificatesresolvers.le.acme.storage=/letsencrypt/acme.json"
        - "--certificatesresolvers.le.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory"
        - "--certificatesresolvers.le.acme.certificatesDuration=2160"
        - "--certificatesresolvers.le.acme.httpchallenge.entrypoint=web"
        - "--entrypoints.websecure.http.tls.certresolver=le"
  
        # Providers 
        - "--providers.docker=true"
        - "--providers.docker.exposedbydefault=false"
        - "--providers.docker.network=proxy"
  
        # API & Dashboard 
        - "--api.dashboard=true"
        - "--api.insecure=false"
  
        # Observability 
        - "--log.level=DEBUG"
        - "--accesslog=true"
        - "--metrics.prometheus=true"
  
      # Traefik Dynamic configuration via Docker labels
      labels:
        # Enable self‑routing
        - "traefik.enable=true"
  
        # Dashboard router
        - "traefik.http.routers.dashboard.rule=Host(`dashboardtheorie.programming-emu.com`)"
        - "traefik.http.routers.dashboard.entrypoints=websecure"
        - "traefik.http.routers.dashboard.service=api@internal"
        - "traefik.http.routers.dashboard.tls=true"
        - "traefik.http.routers.dashboard.tls.certresolver=le"
  
        # Basic‑auth middleware
        - "traefik.http.middlewares.dashboard-auth.basicauth.users=admin:$$apr1$$dymwqBRF$$fkuA7oRGAqikTebybN5ML."
        - "traefik.http.routers.dashboard.middlewares=dashboard-auth@docker"
  
  # Whoami application
    whoami:
      image: traefik/whoami
      container_name: whoami
      restart: unless-stopped
      networks:
        - proxy
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.whoami.rule=Host(`whoamitheorie.programming-emu.com`)"
        - "traefik.http.routers.whoami.entrypoints=websecure"
        - "traefik.http.routers.whoami.tls=true"
        - "traefik.http.routers.whoami.tls.certresolver=le"
  
  networks:
    proxy:
      name: proxy
  ```

---

## Totaalpakket

note:
- je kan de Docker Compose config ook via de cloud-init.yml aanmaken
- je kan de volledige setup zo onder versiebeheer plaatsen
  - let wel op: applicatiedata valt hier niet onder

---

## Tailscale

- privénetwerk: een **tailnet**
- versleutelde verbindingen

note:

- bv. laptop thuis en VPS bij Hetzner, of een server thuis achter NAT
- installeer een client op elk toestel en meld aan via een identity provider
- elk toestel krijgt een Tailscale-IP
  - met MagicDNS kan je ook namen gebruiken
- Tailscale coördineert welke toestellen elkaar mogen bereiken en helpt de verbinding opzetten
  - verkeer gaat waar mogelijk rechtstreeks tussen toestellen
  - als dat niet lukt: via een relay, nog steeds eind-tot-eind versleuteld
- meestal geen port forwarding op je router nodig; uitgaand netwerkverkeer moet wel toegelaten zijn
- geen vereiste om al je internetverkeer via een VPN-server te sturen
- alternatief voor wie de coördinatieserver zelf wil beheren: [Headscale](https://headscale.net/)
  - onafhankelijke, open source implementatie; geen volledige kopie van alle Tailscale-functionaliteit
  - vraagt eigen beheer

---

## Privé of publiek?

| | Wie kan de webapp bereiken? | Client nodig bij bezoeker? |
| --- | --- | --- |
| Tailscale Serve | toegelaten toestellen in je tailnet | ja |
| Tailscale Funnel | iedereen op het internet | nee |

note:

- Serve: bv. interne tool, testomgeving of dashboard
- Funnel: bv. tijdelijk een demo tonen aan iemand buiten je tailnet
- beide kunnen een lokale HTTP-server via een HTTPS-URL aanbieden
- Serve respecteert de toegangsregels van je tailnet (grants / ACLs)
  - controleer die regels: een nieuwe tailnet laat standaard vaak veel onderling verkeer toe
- Funnel maakt de gekozen webapp publiek: tailnet-toegangsregels schermen bezoekers daarvan niet af
  - authenticatie in je applicatie blijft nodig als de inhoud niet voor iedereen bedoeld is
- Funnel vervangt geen volledige productie-infrastructuur: denk aan beschikbaarheid, limieten en je eigen domeinnaam
  - momenteel in beta, met bandbreedtelimieten die je niet zelf kan aanpassen; Funnel gebruikt een `ts.net`-naam
- de machine moet aan en verbonden blijven, ook wanneer er geen inkomende poorten op je router openstaan

---

## Voorbereiding demo

- één Linuxserver met Docker en `curl`
- één "bezoeker" met de Tailscale-client
- beide aanmelden bij **dezelfde tailnet**

note:

- voer de servercommando's in Bash uit op host, niet in een container
- installeer op de bezoeker de client via [tailscale.com/download](https://tailscale.com/download) en meld aan
- op een verse Ubuntu-server (kan ook anders, demonstratie in de les is met Nix):
  ```bash
  curl -fsSL https://tailscale.com/install.sh -o /tmp/install-tailscale.sh
  less /tmp/install-tailscale.sh
  sudo sh /tmp/install-tailscale.sh
  sudo tailscale up
  ```
- volg de aanmeldlink die `tailscale up` toont; kies dezelfde account/tailnet als op de bezoekende machine
- keur de toestellen goed in de beheerconsole als "device approval" aanstaat
- controleer op de server:
  ```bash
  tailscale status
  tailscale ip -4
  ```
- verwacht: beide toestellen in de lijst, server heeft een adres uit `100.64.0.0/10` (privébereik!)
- installeer Tailscale alleen voor deze demo als dit een toestel is waarop je netwerkinstellingen mag aanpassen

---

## Een lokale webapp

Op de server:

```bash
# nota voor tijdens de les: ik heb dit al uitgevoerd op mijn PC thuis
docker run -d --name tailscale-demo \
  -p 127.0.0.1:8080:80 nginx:stable-alpine
curl http://127.0.0.1:8080
```

note:

- verwacht: HTML met “Welcome to nginx!”
- bewust een eenvoudige webserver: we demonstreren bereikbaarheid, niet de applicatie zelf
- Docker publiceert hier alleen op de loopbackinterface van de server
  - `http://PUBLIEK-IP:8080` en `http://TAILSCALE-IP:8080` bieden deze container dus niet rechtstreeks aan
  - open poort 8080 niet in de cloudfirewall; Tailscale Serve wordt straks de toegang
    - beetje vergelijkbaar met `--publish`: weet wat open moet staan en wat niet
- `localhost` op de laptop is een andere machine dan `localhost` op de server!

---

## Privé delen met Serve

Op de server:

```bash
sudo tailscale serve --bg http://127.0.0.1:8080
tailscale serve status
```

note:

- open de getoonde **HTTPS-URL** op de laptop
- gebruik hiervoor een demotoestel zonder bestaande Serve- of Funnel-configuratie
- de eerste keer kan de CLI een link tonen om HTTPS voor de tailnet in te schakelen
  - beheerder volgt die link; schakel indien gevraagd ook MagicDNS in via de DNS-instellingen van de beheerconsole
  - voer daarna het Serve-commando opnieuw uit
- de URL heeft de vorm `https://machinenaam.tailnet-naam.ts.net`; kopieer de echte URL uit de output
  - verwacht: dezelfde nginx-welkomstpagina, nu via HTTPS vanaf een ander toestel
- `--bg` laat de configuratie actief nadat de terminal gesloten is
- Serve werkt als reverse proxy naar de lokale HTTP-server, kan ook naar Traefik leiden
- zet Tailscale op de laptop tijdelijk uit en herlaad: de pagina hoort dan niet meer bereikbaar te zijn
  - zet Tailscale daarna weer aan
- bij problemen: controleer `tailscale status`, de tailnet-toegangsregels en lokaal `curl http://127.0.0.1:8080`
- meer in de documentatie: [Tailscale Serve](https://tailscale.com/kb/1242/tailscale-serve)

---

## Publiek delen met Funnel

Op de server:

```bash
sudo tailscale serve reset
sudo tailscale funnel --bg http://127.0.0.1:8080
tailscale funnel status
```


note:

- open de getoonde URL op een een toestel dat niet op het Tailnet is aangesloten
- vanaf deze stap is de nginx-demo publiek bereikbaar
- de eerste keer: volg indien gevraagd de link om Funnel toe te laten in je tailnet en voer het commando opnieuw uit
  - hiervoor zijn de juiste beheerrechten nodig; de policy moet Funnel voor dit toestel toelaten via het `funnel` node attribute
  - indien nodig in de beheerconsole: Access controls → Funnel → Add Funnel to policy
- verwacht: nginx-welkomstpagina zonder lidmaatschap van de tailnet en zonder Tailscale-client
  - bij de eerste activatie kan publieke DNS enkele minuten nodig hebben; controleer ook `tailscale funnel status`
- alleen een incognitovenster openen bewijst dit niet: de Tailscale-verbinding van het toestel blijft dan actief
- Funnel gebruikt een publieke relay om verkeer naar je toestel te sturen; HTTPS wordt op je toestel afgehandeld
- de CLI gebruikt hier standaard HTTPS-poort 443; Funnel ondersteunt slechts bepaalde publieke poorten (443, 8443, 10000)
  - 8080 is de **lokale** doelpoort
- geen domain registrar nodig
- uitgebreide documentatie: [Tailscale Funnel](https://tailscale.com/kb/1311/tailscale-funnel)

---

## Opruimen

Op de server:

```bash
sudo tailscale funnel reset
docker rm -f tailscale-demo
sudo tailscale logout
```

note:

- `reset` *wist* de volledige Funnel-configuratie van dit toestel
- Serve werd al gereset bij de overstap naar Funnel

---
title: "Pekan 12 DevOps: Routing Traefik dan Hardening Docker Swarm"
description: "Mengatur routing app1 dan app2, menguji sticky session dan canary 90/10, serta mengamankan Traefik dengan middleware, TLS, dan Docker socket proxy."
sidebar_label: "Pekan 12 - DevOps"
sidebar_position: 25
tags:
  - devops
  - devsecops
  - docker-swarm
  - traefik
  - canary-release
  - tls
---

# Routing Traefik dan Hardening Docker Swarm

## Menambahkan app2.btik.lab ke certificate dan `/etc/hosts`. 

Tambahkan `app2.btik.lab` di vm yg mau di test. Pada kasus ini aku edit di vm `manager1`.

```bash
sudo nano /etc/hosts
```

![Add app2 ke /etc/hosts](./img/pekan-12/add-app2-hosts-manager1.png)

Edit file `week12.ext` tambahkan `DNS:app2.btik.lab`.

```bash
cd week12

nano week12.ext
```

![Add app2 ke week12.ext](./img/pekan-12/add-app2-to-dot-ext-manager1.png)

copy file `~/week12/week12.csr` dan `~/week12/week12.ext` (yg sudah di tambahkan app2) dari vm `manager1` ke `infra`.

```bash
scp /home/ubuntu/week12/week12.csr ~/week12/week12.ext ubuntu@192.168.56.13:~/creds12
```

![](./img/pekan-12/scp-new-creds-to-infra.png)

Sign file `~/creds12/week12.ext` di vm `infra`.

```bash
openssl x509 -req -in ~/creds12/week12.csr \
  -CA ~/week-8/ca/ca.crt -CAkey ~/week-8/ca/ca.key \
  -CAcreateserial -out ~/creds12/week12-v2.crt -days 90 -sha256 \
  -extfile ~/creds12/week12.ext
```

![](./img/pekan-12/sign-di-vm-infra.png)

Lalu dari vm `manager1` kita akan ambil file `~/creds12/week12-v2.crt` yg ada di vm `infra` dengan `scp` :

```bash
scp ubuntu@192.168.56.13:~/creds12/week12-v2.crt ~/week12/week12-v2.crt

openssl verify -CAfile ~/btik-ca.crt -verify_hostname app2.btik.lab week12-v2.crt
```

![scp and verify crt](./img/pekan-12/cpy-and-verify.png)

## Aktifkan sticky session di `app1`

Tambahkan configurasi berikut di `stack.yml` pada bagian labels `services.app.deploy.labels` :

```
        - "traefik.http.routers.w12-app.service=w12-app"
        - "traefik.http.routers.w12-app.middlewares=app-rate@file,lab-headers@file"
        - "traefik.http.services.w12-app.loadbalancer.sticky.cookie.name=w12_app1"
        - "traefik.http.services.w12-app.loadbalancer.sticky.cookie.secure=true"
        - "traefik.http.services.w12-app.loadbalancer.sticky.cookie.httponly=true"
```

```yaml showLineNumbers {55-59} title="stack.yml"
version: "3.8"

services:
  traefik:
    image: traefik:v3
    command:
      - "--providers.swarm.endpoint=unix:///var/run/docker.sock"
      - "--providers.swarm.exposedbydefault=false"
      - "--providers.file.filename=./tls.yml"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.web.http.redirections.entrypoint.to=websecure"
      - "--entrypoints.web.http.redirections.entrypoint.scheme=https"
      - "--entrypoints.websecure.address=:443"
      - "--api.dashboard=true"
    ports:
      - "80:80"
      - "443:443"
    networks:
      - proxy
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    configs:
      - source: tls_config
        target: ./tls.yml
    secrets:
      - source: tls_cert
        target: week12.crt
      - source: tls_key
        target: week12.key
    deploy:
      placement:
        constraints:
          - node.role == manager
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.w12-dashboard.rule=Host(`traefik.btik.lab`)"
        - "traefik.http.routers.w12-dashboard.entrypoints=websecure"
        - "traefik.http.routers.w12-dashboard.service=api@internal"
        - "traefik.http.routers.w12-dashboard.tls=true"
        - "traefik.http.services.w12-dashboard-dummy.loadbalancer.server.port=9999"

  app:
    image: traefik/whoami:v1.11.0
    networks:
      - proxy
    deploy:
      replicas: 3
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.w12-app.rule=Host(`app1.btik.lab`)"
        - "traefik.http.routers.w12-app.entrypoints=websecure"
        - "traefik.http.routers.w12-app.tls=true"
        - "traefik.http.services.w12-app.loadbalancer.server.port=80"
        # additional conf for devops and devsecops
        - "traefik.http.routers.w12-app.service=w12-app"
        - "traefik.http.routers.w12-app.middlewares=app-rate@file,lab-headers@file"
        - "traefik.http.services.w12-app.loadbalancer.sticky.cookie.name=w12_app1"
        - "traefik.http.services.w12-app.loadbalancer.sticky.cookie.secure=true"
        - "traefik.http.services.w12-app.loadbalancer.sticky.cookie.httponly=true"
networks:
  proxy:
    driver: overlay

configs:
  tls_config:
    file: ./tls.yml

secrets:
  tls_cert:
    file: $HOME/week12.crt
  tls_key:
    file: $HOME/week12/week12.key
```

## Tambahkan versi stable dan canary untuk `app2`

Tambahkan dua service di bawah `services:` pada `stack.yml`:

```
  app2-stable:
    image: traefik/whoami:v1.11.0
    hostname: app2-stable
    networks:
      - proxy

  app2-canary:
    image: traefik/whoami:v1.11.0
    hostname: app2-canary
    networks:
      - proxy
```

```yaml showLineNumbers {61-71}
version: "3.8"

services:
  traefik:
    image: traefik:v3
    command:
      - "--providers.swarm.endpoint=unix:///var/run/docker.sock"
      - "--providers.swarm.exposedbydefault=false"
      - "--providers.file.filename=./tls.yml"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.web.http.redirections.entrypoint.to=websecure"
      - "--entrypoints.web.http.redirections.entrypoint.scheme=https"
      - "--entrypoints.websecure.address=:443"
      - "--api.dashboard=true"
    ports:
      - "80:80"
      - "443:443"
    networks:
      - proxy
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    configs:
      - source: tls_config
        target: ./tls.yml
    secrets:
      - source: tls_cert
        target: week12.crt
      - source: tls_key
        target: week12.key
    deploy:
      placement:
        constraints:
          - node.role == manager
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.w12-dashboard.rule=Host(`traefik.btik.lab`)"
        - "traefik.http.routers.w12-dashboard.entrypoints=websecure"
        - "traefik.http.routers.w12-dashboard.service=api@internal"
        - "traefik.http.routers.w12-dashboard.tls=true"
        - "traefik.http.services.w12-dashboard-dummy.loadbalancer.server.port=9999"

  app:
    image: traefik/whoami:v1.11.0
    networks:
      - proxy
    deploy:
      replicas: 3
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.w12-app.rule=Host(`app1.btik.lab`)"
        - "traefik.http.routers.w12-app.entrypoints=websecure"
        - "traefik.http.routers.w12-app.tls=true"
        - "traefik.http.services.w12-app.loadbalancer.server.port=80"
        # additional conf for devops and devsecops
        - "traefik.http.routers.w12-app.service=w12-app"
        - "traefik.http.routers.w12-app.middlewares=app-rate@file,lab-headers@file"
        - "traefik.http.services.w12-app.loadbalancer.sticky.cookie.name=w12_app1"
        - "traefik.http.services.w12-app.loadbalancer.sticky.cookie.secure=true"
        - "traefik.http.services.w12-app.loadbalancer.sticky.cookie.httponly=true"

  app2-stable:
    image: traefik/whoami:v1.11.0
    hostname: app2-stable
    networks:
      - proxy

  app2-canary:
    image: traefik/whoami:v1.11.0
    hostname: app2-canary
    networks:
      - proxy

networks:
  proxy:
    driver: overlay

configs:
  tls_config:
    file: ./tls.yml

secrets:
  tls_cert:
    file: $HOME/week12.crt
  tls_key:
    file: $HOME/week12/week12.key
```

## Buat secret Basic Auth untuk dashboard

Pastikan sudah meng install package `apache2-utils` :

```bash
sudo apt install apache2-utils -y
```

buat kredensial admin dashboard dengan `htpasswd` command :

```bash
htpasswd -cB dashboard.passwd admin
```

Ikat kredensial `dashboard.passwd` ke `docker secret`.

```bash
docker secret create week12_dashboard_users dashboard.htpasswd
```

Basic Auth akan membaca hash dari `docker secret`.

Hapus kredensial dari `dashboard.passwd` :

```bash
rm dashboard.htpasswd
```

![Secret dashboard traefik](./img/pekan-12/secret-for-dashboard-traefik-manager1.png)

## Buat `~/week12/dynamic-v2.yml`

Pada file `dynamic-v2.yml`, mengandung konfigurasi tls, middleware, dan routing berbobot untuk `app2`.

```yaml
tls:
  certificates:
    - certFile: /run/secrets/week12.crt
      keyFile: /run/secrets/week12.key
  options:
    default:
      minVersion: VersionTLS12

http:
  middlewares:
    dashboard-ip:
      ipAllowList:
        sourceRange:
          - "192.168.56.0/24"

    dashboard-auth:
      basicAuth:
        usersFile: /run/secrets/dashboard_users

    app-rate:
      rateLimit:
        average: 20
        period: 1s
        burst: 10

    lab-headers:
      headers:
        contentTypeNosniff: true
        frameDeny: true
        referrerPolicy: no-referrer

  routers:
    w12-app2:
      rule: "Host(`app2.btik.lab`)"
      entryPoints:
        - websecure
      service: app2-weighted
      middlewares:
        - app-rate
        - lab-headers
      tls: {}

  services:
    app2-weighted:
      weighted:
        services:
          - name: app2-stable
            weight: 9
          - name: app2-canary
            weight: 1

    app2-stable:
      loadBalancer:
        servers:
          - url: "http://app2-stable:80"

    app2-canary:
      loadBalancer:
        servers:
          - url: "http://app2-canary:80"
```

## Update service Traefik dan tambahkan socket proxy

Pada file `stack.yml` edit konfigurasi pada service traefik berikut :
- Ganti flag endpoind menjadi `--providers.swarm.endpoint=tcp://socket-proxy:2375`. Lalu hapus mount `/var/run/docker.sock` dari service traefik.

- Ganti flag file provider menjadi `--providers.file.filename=/dynamic.yml`. Pertahankan redirect dan `--api.dashboard=true`.

- Ganti bagian `ports`, `networks`, `configs`, dan `secrets` dengan block di bawah.

```
    ports:
      - target: 80
        published: 80
        protocol: tcp
        mode: host
      - target: 443
        published: 443
        protocol: tcp
        mode: host
    networks:
      - proxy
      - socket_net
    configs:
      - source: dynamic_v2
        target: /dynamic.yml
    secrets:
      - source: tls_cert_v2
        target: week12.crt
      - source: tls_key
        target: week12.key
      - source: dashboard_users
        target: dashboard_users
```

Port memakai `mode: host` agar tes IP allowlist tidak melewati routing mesh. Dengan 1 manager di lab, domain akan tetap diarahkan ke `manager1`. Pada traefik.deploy.labels, pertahankan `entrypoints=websecure`, `tls=true`, `service=api@internal`, dan label dummy port dari lab Bersama. Ganti rule dashboard dan tambahkan middleware berikut:

```
        - "traefik.http.routers.w12-dashboard.rule=Host(`traefik.btik.lab`) && (PathPrefix(`/api`) || PathPrefix(`/dashboard`))"
        - "traefik.http.routers.w12-dashboard.middlewares=dashboard-ip@file,dashboard-auth@file,lab-headers@file"
```

Tambahkan service berikut di bawah `services:`. Socket proxy berjalan pada manager dan hanya terhubung ke jaringan `socket_net`. Jangan tambahkan `ports:` pada service ini. Proxy membatasi request Docker API melalui pengaturan seperti `POST: "0"`. mount socket dengan `:ro` saja tidak membatasi metode HTTP yang diterima Docker API.

```
  socket-proxy:
    image: tecnativa/docker-socket-proxy
    environment:
      POST: "0"
      PING: "1"
      VERSION: "1"
      EVENTS: "1"
      SERVICES: "1"
      TASKS: "1"
      NETWORKS: "1"
      NODES: "1"
      CONTAINERS: "0"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - socket_net
    deploy:
      placement:
        constraints:
          - node.role == manager
```

Terakhir, ganti blok tingkat atas `networks`, `configs`, dan `secrets`:

```
networks:
  proxy:
    driver: overlay
  socket_net:
    driver: overlay
    internal: true

configs:
  dynamic_v2:
    file: ./dynamic-v2.yml

secrets:
  tls_cert_v2:
    file: /home/ubuntu/week12-v2.crt
  tls_key:
    file: /home/ubuntu/week12/week12.key
  dashboard_users:
    external: true
    name: week12_dashboard_users
```

## Deploy dan verifikasi


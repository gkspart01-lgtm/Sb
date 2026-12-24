[[public/stack/Silverbullet]]
[[public/stack/UptimeKuma]]
[[public/stack/Frp]]

/docker-vol/portainer-traefik-stack.yml
```yaml
services:
  traefik:
    image: traefik:v3.7
    container_name: traefik
    environment:
      - "IONOS_API_KEY_FILE=/run/secrets/ionos_api_key"
    command:
      # Dashboard
      - "--api.dashboard=true"

      # Docker Provider
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"

      # Dynamische Config (Basic Auth etc.)
      - "--providers.file.directory=/config"

      # EntryPoints
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"

      # Let's Encrypt
      - "--certificatesresolvers.letsencrypt.acme.dnschallenge=true"
      - "--certificatesresolvers.letsencrypt.acme.dnschallenge.provider=ionos"
      - "--certificatesresolvers.letsencrypt.acme.email=f.thomale@gmail.com"
      - "--certificatesresolvers.letsencrypt.acme.storage=/acme.json"
      - "--certificatesresolvers.letstls.acme.tlschallenge=true"
      - "--certificatesresolvers.letstls.acme.email=f.thomale@gmail.com"
      - "--certificatesresolvers.letstls.acme.storage=/acme.json"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
      - "/docker-vol/traefik/acme.json:/acme.json"
      - "/docker-vol/traefik/config:/config"
    networks:
      - traefik-net
    secrets:
      - ionos_api_key
    labels:
      - "traefik.enable=true"

      # === Global HTTP → HTTPS Redirect ===
      - "traefik.http.routers.http-catchall.rule=hostregexp(`{host:.+}`)"
      - "traefik.http.routers.http-catchall.entrypoints=web"
      - "traefik.http.routers.http-catchall.middlewares=redirect-to-https"
      - "traefik.http.middlewares.redirect-to-https.redirectscheme.scheme=https"
      - "traefik.http.middlewares.redirect-to-https.redirectscheme.permanent=true"

      # Dashboard
      - "traefik.http.routers.dashboard.rule=Host(`traefik.mehrwert.icu`)"
      - "traefik.http.routers.dashboard.service=api@internal"
      - "traefik.http.routers.dashboard.entrypoints=websecure"
      - "traefik.http.routers.dashboard.tls.certresolver=letsencrypt"
      - "traefik.http.routers.dashboard.middlewares=auth-traefik@file"

  portainer:
    image: portainer/portainer-ce:sts
    container_name: portainer
    command: -H unix:///var/run/docker.sock
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
      - "/docker-vol/portainer:/data"
    networks:
      - traefik-net
    labels:
      - "traefik.enable=true"

      # Router (nur HTTPS)
      - "traefik.http.routers.portainer.rule=Host(`portainer.mehrwert.icu`)"
      - "traefik.http.routers.portainer.entrypoints=websecure"
      - "traefik.http.routers.portainer.tls.certresolver=letsencrypt"
      - "traefik.http.routers.portainer.middlewares=auth-portainer@file"

      # Wichtig: Portainer läuft intern auf 9000
      - "traefik.http.services.portainer.loadbalancer.server.port=9000"

networks:
  traefik-net:
    name: traefik-net
    driver: bridge

secrets:
  ionos_api_key:
    file: /docker-vol/traefik/secrets/ionos_api_key
```

/docker-vol/traefik/config/middlewares.yml
```yaml
http:
  middlewares:
    auth-traefik:
      basicAuth:
        users:
          - "admin:$apr1$..."
    auth-portainer:
      basicAuth:
        users:
          - "admin:$apr1$..."
    auth-user:
      basicAuth:
        users:
          - "user:$apr1$..."
```

/docker-vol/traefik/secrets/ionos_api_key
```
dein_public_prefix.dein_secret_suffix
```


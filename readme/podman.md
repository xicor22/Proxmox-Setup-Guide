# Podman LXC Compose Stacks

Compose files and locations for all containers running on the `podman` Proxmox LXC (`10.0.0.251` / `100.104.69.117`).

---

- ## Stack Directories
    ```
    mkdir -p /opt/dockge /opt/stacks/arr /opt/stacks/jellyfin /opt/stacks/piper
    ```

- ## Backup Location & Prep (Before Restoring Any Stack)
    Backups are created by `/usr/local/bin/backup-lxc110-configs.sh` on the Proxmox host:
    - **Local:** `/mnt/storage/backups/lxc110/lxc110-configs-YYYY-MM-DD.tar.gz` (keeps last 7)
    - **Off-site (Google Drive):** `/mnt/gdrive/ProxUp/lxc110/lxc110-configs-YYYY-MM-DD.tar.gz` (keeps last 7)

    Push the archive from the Proxmox host into LXC `110` and extract it to a staging folder first:
    ```
    # Run on Proxmox host (swap path to /mnt/gdrive/ProxUp/lxc110/... if restoring from Google Drive)
    pct push 110 /mnt/storage/backups/lxc110/lxc110-configs-<DATE>.tar.gz /tmp/lxc110-configs.tar.gz

    # Run inside LXC 110
    rm -rf /tmp/restore-110 && mkdir -p /tmp/restore-110
    tar -xzf /tmp/lxc110-configs.tar.gz -C /tmp/restore-110
    ```
    *(When finished restoring all needed stacks, clean up with `rm -rf /tmp/restore-110 /tmp/lxc110-configs.tar.gz`.)*

- ## Dockge compose `/opt/dockge/compose.yaml`
    ```
    services:
      dockge:
        image: docker.io/louislam/dockge:1
        restart: always
        ports:
          - 5001:5001
        volumes:
          - /run/podman/podman.sock:/var/run/docker.sock
          - ./data:/app/data
          - /opt/stacks:/opt/stacks
        environment:
          - DOCKGE_STACKS_DIR=/opt/stacks
          - DOCKGE_ENABLE_CONSOLE=true
    ```
    - ### Restore Dockge from backup
    ```
    cd /opt/dockge && podman compose down
    mkdir -p /opt/dockge/data
    cp /tmp/restore-110/opt/dockge/compose.yaml /opt/dockge/compose.yaml
    cp /tmp/restore-110/opt/dockge/data/db-config.json /opt/dockge/data/db-config.json
    rm -f /opt/dockge/data/dockge.db-wal /opt/dockge/data/dockge.db-shm
    cp /tmp/restore-110/sqlite/dockge.db /opt/dockge/data/dockge.db
    cd /opt/dockge && podman compose up -d
    ```

- ## Arr Stack compose `/opt/stacks/arr/compose.yaml`
    - ### Env file `/opt/stacks/arr/.env`
    ```
    WIREGUARD_PRIVATE_KEY=<check KeePassXC>
    SERVER_COUNTRIES=<optional, e.g. Netherlands, Switzerland, Singapore>
    ```
    - ### Notes
        - Uses `/opt/stacks/arr/config/gluetun/sync-qbt-port.sh` for syncing Gluetun's forwarded port to qBittorrent.
        - Recyclarr reads its API key from `/opt/stacks/arr/config/recyclarr/.server-api-key`.
        - Media/downloads mount from `/mnt/arr`.
    - ### Compose file `/opt/stacks/arr/compose.yaml`
    ```
    services:
      gluetun:
        image: ghcr.io/qdm12/gluetun:latest
        container_name: gluetun
        restart: always
        cap_add:
          - NET_ADMIN
        devices:
          - /dev/net/tun:/dev/net/tun
        ports:
          # qBittorrent WebUI (exposed here because qbittorrent shares gluetun's network)
          - 8080:8080
          # Optional: if you later move prowlarr behind VPN, uncomment:
          # - 9696:9696
        volumes:
          - ./config/gluetun:/gluetun
        environment:
          - TZ=Asia/Kolkata
          - VPN_SERVICE_PROVIDER=protonvpn
          - VPN_TYPE=wireguard
          - WIREGUARD_PRIVATE_KEY=${WIREGUARD_PRIVATE_KEY}
          - SERVER_COUNTRIES=${SERVER_COUNTRIES}
          - PORT_FORWARD_ONLY=on
          - VPN_PORT_FORWARDING=on
          - HTTPPROXY=on
          - HTTPPROXY_LOG=off
          - VPN_PORT_FORWARDING_UP_COMMAND=/bin/sh -c "/gluetun/sync-qbt-port.sh {{PORTS}} >> /gluetun/port-sync.log 2>&1 &"
          # Allows LAN (10.0.0.0/24) to reach qBittorrent WebUI through gluetun's kill switch
          - FIREWALL_OUTBOUND_SUBNETS=10.0.0.0/24,100.64.0.0/10
          # Optional: uncomment if Gluetun complains about IPv6 inside LXC
          # - DOT=off
        healthcheck:
          test: ["CMD", "/gluetun-entrypoint", "healthcheck"]
          interval: 15s
          timeout: 5s
          retries: 3
          start_period: 20s

      qbittorrent:
        image: lscr.io/linuxserver/qbittorrent:latest
        container_name: qbittorrent
        restart: always
        network_mode: "service:gluetun"
        depends_on:
          gluetun:
            condition: service_healthy
        volumes:
          - ./config/qbittorrent:/config
          - /mnt/arr:/data
        environment:
          - PUID=1000
          - PGID=1000
          - TZ=Asia/Kolkata
          - WEBUI_PORT=8080

      prowlarr:
        image: lscr.io/linuxserver/prowlarr:latest
        container_name: prowlarr
        restart: always
        ports:
          - 9696:9696
        volumes:
          - ./config/prowlarr:/config
        environment:
          - PUID=1000
          - PGID=1000
          - TZ=Asia/Kolkata

      radarr:
        image: lscr.io/linuxserver/radarr:latest
        container_name: radarr
        restart: always
        ports:
          - 7878:7878
        volumes:
          - ./config/radarr:/config
          - /mnt/arr:/data
        environment:
          - PUID=1000
          - PGID=1000
          - TZ=Asia/Kolkata

      sonarr:
        image: lscr.io/linuxserver/sonarr:latest
        container_name: sonarr
        restart: always
        ports:
          - 8989:8989
        volumes:
          - ./config/sonarr:/config
          - /mnt/arr:/data
        environment:
          - PUID=1000
          - PGID=1000
          - TZ=Asia/Kolkata

      bazarr:
        image: lscr.io/linuxserver/bazarr:latest
        container_name: bazarr
        restart: always
        ports:
          - 6767:6767
        volumes:
          - ./config/bazarr:/config
          - /mnt/arr:/data
        environment:
          - PUID=1000
          - PGID=1000
          - TZ=Asia/Kolkata

      seerr:
        image: docker.io/seerr/seerr:latest
        container_name: seerr
        restart: always
        init: true
        user: "1000:1000"
        ports:
          - 5055:5055
        volumes:
          - ./config/seerr:/app/config
        environment:
          - TZ=Asia/Kolkata
          - LOG_LEVEL=info

      recyclarr:
        image: ghcr.io/recyclarr/recyclarr:9
        container_name: recyclarr
        restart: always
        user: "1000:1000"
        volumes:
          - ./config/recyclarr:/config
        environment:
          - TZ=Asia/Kolkata
          - RECYCLARR_API_KEY_FILE=/config/.server-api-key

      maintainerr:
        image: ghcr.io/maintainerr/maintainerr:latest
        container_name: maintainerr
        restart: always
        user: "1000:1000"
        ports:
          - 6246:6246
        volumes:
          - ./config/maintainerr:/opt/data
        environment:
          - TZ=Asia/Kolkata
    ```
    - ### Restore Arr stack from backup
    ```
    cd /opt/stacks/arr && podman compose down
    mkdir -p /opt/stacks/arr/config
    cp /tmp/restore-110/opt/stacks/arr/compose.yaml /opt/stacks/arr/compose.yaml
    cp /tmp/restore-110/opt/stacks/arr/.env /opt/stacks/arr/.env
    cp -a /tmp/restore-110/opt/stacks/arr/config/. /opt/stacks/arr/config/

    # Remove stale WAL/SHM files and restore clean SQLite snapshots
    find /opt/stacks/arr/config \( -name '*.db-wal' -o -name '*.db-shm' -o -name '*.sqlite-wal' -o -name '*.sqlite-shm' -o -name '*.sqlite3-wal' -o -name '*.sqlite3-shm' \) -delete
    mkdir -p /opt/stacks/arr/config/{radarr,sonarr,prowlarr,bazarr/db,seerr/db,maintainerr,recyclarr/state}
    cp /tmp/restore-110/sqlite/radarr.db /opt/stacks/arr/config/radarr/radarr.db
    cp /tmp/restore-110/sqlite/sonarr.db /opt/stacks/arr/config/sonarr/sonarr.db
    cp /tmp/restore-110/sqlite/prowlarr.db /opt/stacks/arr/config/prowlarr/prowlarr.db
    cp /tmp/restore-110/sqlite/bazarr.db /opt/stacks/arr/config/bazarr/db/bazarr.db
    cp /tmp/restore-110/sqlite/seerr.sqlite3 /opt/stacks/arr/config/seerr/db/db.sqlite3
    cp /tmp/restore-110/sqlite/maintainerr.sqlite /opt/stacks/arr/config/maintainerr/maintainerr.sqlite
    cp /tmp/restore-110/sqlite/recyclarr-server.db /opt/stacks/arr/config/recyclarr/state/server.db

    chown -R 1000:1000 /opt/stacks/arr/config/{radarr,sonarr,prowlarr,bazarr,seerr,recyclarr,maintainerr,qbittorrent}
    cd /opt/stacks/arr && podman compose up -d
    ```
    *(Media/downloads in `/mnt/arr` are not in this backup. Gluetun's `sync-qbt-port.sh` and Recyclarr's `.server-api-key` are inside `/opt/stacks/arr/config/` and restored automatically.)*

- ## Jellyfin compose `/opt/stacks/jellyfin/compose.yaml`
    *(Start the `arr` stack first — Jellyfin joins the external `arr_default` network and routes outbound HTTP/HTTPS through `gluetun:8888`.)*
    ```
    services:
      jellyfin:
        image: docker.io/jellyfin/jellyfin:latest
        container_name: jellyfin
        restart: always
        user: "1000:1000"
        group_add:
          - "992" # render GID inside LXC 110
          - "44"  # video GID inside LXC 110
        ports:
          - 8096:8096
        devices:
          - /dev/dri/renderD128:/dev/dri/renderD128
          - /dev/dri/card0:/dev/dri/card0
        volumes:
          - ./config:/config
          - ./cache:/cache
          - /mnt/arr/transcodes:/transcodes
          - /mnt/arr/media:/media:ro
        environment:
          - TZ=Asia/Kolkata
          - JELLYFIN_CACHE_DIR=/cache
          - HTTP_PROXY=http://gluetun:8888
          - HTTPS_PROXY=http://gluetun:8888
          - http_proxy=http://gluetun:8888
          - https_proxy=http://gluetun:8888
          - NO_PROXY=localhost,127.0.0.1,10.0.0.0/24,100.64.0.0/10,gluetun,qbittorrent,radarr,sonarr,prowlarr,bazarr,seerr,jellyfin,maintainerr
          - no_proxy=localhost,127.0.0.1,10.0.0.0/24,100.64.0.0/10,gluetun,qbittorrent,radarr,sonarr,prowlarr,bazarr,seerr,jellyfin,maintainerr
        networks:
          - default
          - arr_default

    networks:
      arr_default:
        external: true
    ```
    - ### Restore Jellyfin from backup
    ```
    cd /opt/stacks/jellyfin && podman compose down
    mkdir -p /opt/stacks/jellyfin/config/{config,data/introskipper,plugins} /opt/stacks/jellyfin/cache
    cp /tmp/restore-110/opt/stacks/jellyfin/compose.yaml /opt/stacks/jellyfin/compose.yaml
    cp -a /tmp/restore-110/opt/stacks/jellyfin/config/config/. /opt/stacks/jellyfin/config/config/
    cp -a /tmp/restore-110/opt/stacks/jellyfin/config/data/. /opt/stacks/jellyfin/config/data/
    cp -a /tmp/restore-110/opt/stacks/jellyfin/config/plugins/. /opt/stacks/jellyfin/config/plugins/

    # Remove stale WAL/SHM files and restore clean SQLite snapshots
    find /opt/stacks/jellyfin/config/data \( -name '*.db-wal' -o -name '*.db-shm' \) -delete
    cp /tmp/restore-110/sqlite/jellyfin.db /opt/stacks/jellyfin/config/data/jellyfin.db
    cp /tmp/restore-110/sqlite/introskipper-v2.db /opt/stacks/jellyfin/config/data/introskipper/introskipper-v2.db

    chown -R 1000:1000 /opt/stacks/jellyfin/config /opt/stacks/jellyfin/cache
    cd /opt/stacks/jellyfin && podman compose up -d
    ```
    *(Make sure the `arr` stack is already up for `arr_default`. Cache, transcodes, and `/mnt/arr/media` are excluded from the config backup.)*

- ## AI / Voice Stack compose `/opt/stacks/piper/compose.yaml`
    *(Requires NVIDIA GPU passthrough + CDI `nvidia.com/gpu=all` for `speaches-gpu` and `ollama`.)*
    ```
    services:
      piper:
        container_name: piper
        restart: always
        image: docker.io/rhasspy/wyoming-piper:latest
        command: >
          --uri tcp://0.0.0.0:10200 --data-dir /data --download-dir /data --voice
          en_US-danny-low
        ports:
          - 10200:10200
        volumes:
          - ./piper-data:/data
        environment:
          - TZ=Asia/Kolkata
      speaches:
        container_name: speaches-gpu
        restart: always
        image: ghcr.io/speaches-ai/speaches:latest-cuda
        ports:
          - 8000:8000
        volumes:
          - ./speaches-data:/home/ubuntu/.cache/huggingface/hub
        environment:
          - TZ=Asia/Kolkata
          - LOG_LEVEL=info
          - WHISPER__INFERENCE_DEVICE=cuda
          - WHISPER__MODEL=Systran/faster-whisper-small
          - WHISPER__COMPUTE_TYPE=int8_float16
          - WHISPER__TTL=-1
        devices:
          - nvidia.com/gpu=all
        healthcheck:
          test:
            - CMD
            - curl
            - -fsS
            - http://localhost:8000/health
          interval: 30s
          timeout: 5s
          retries: 3
          start_period: 20s
      wyoming-openai:
        container_name: wyoming-openai
        restart: always
        image: ghcr.io/roryeckel/wyoming_openai:latest
        ports:
          - 10300:10300
        environment:
          - TZ=Asia/Kolkata
          - WYOMING_URI=tcp://0.0.0.0:10300
          - WYOMING_LOG_LEVEL=INFO
          - WYOMING_LANGUAGES=en hi
          - STT_OPENAI_URL=http://speaches:8000/v1
          - STT_MODELS=Systran/faster-whisper-small
          - STT_BACKEND=SPEACHES
        depends_on:
          speaches:
            condition: service_healthy
      ollama:
        container_name: ollama
        restart: always
        image: docker.io/ollama/ollama:latest
        ports:
          - 11434:11434
        volumes:
          - ./ollama-data:/root/.ollama
        environment:
          - TZ=Asia/Kolkata
          - OLLAMA_KEEP_ALIVE=-1
          - OLLAMA_FLASH_ATTENTION=1
          - OLLAMA_KV_CACHE_TYPE=q8_0
          - OLLAMA_CONTEXT_LENGTH=4096
          - OLLAMA_MAX_LOADED_MODELS=1
          - OLLAMA_NUM_PARALLEL=1
        devices:
          - nvidia.com/gpu=all
    networks: {}
    ```
    - ### Restore AI / Voice stack (`piper`) from backup
    ```
    cd /opt/stacks/piper && podman compose down
    mkdir -p /opt/stacks/piper
    cp /tmp/restore-110/opt/stacks/piper/compose.yaml /opt/stacks/piper/compose.yaml
    cp /tmp/restore-110/opt/stacks/piper/.env /opt/stacks/piper/.env
    cd /opt/stacks/piper && podman compose up -d
    ```
    *(No SQLite DBs or model caches are stored in this backup — `piper-data`, `speaches-data`, and `ollama-data` are excluded to keep backups small. Piper and Speaches re-download their models on startup; pull your Ollama model(s) again with `podman exec -it ollama ollama pull <model>`.)*

- ## Start the services
    ```
    cd /opt/dockge && podman compose up -d

    cd /opt/stacks/arr && podman compose up -d

    cd /opt/stacks/jellyfin && podman compose up -d

    cd /opt/stacks/piper && podman compose up -d
    ```

- ## Optional: Restore Host / System Configs Included in Backup
    The same `lxc110-configs-*.tar.gz` archive also contains LXC system configs (restore only if rebuilding LXC `110` from scratch):
    ```
    mkdir -p /etc/cdi /etc/nvidia-container-runtime /etc/containers/containers.conf.d /etc/tmpfiles.d /etc/systemd/system/podman-tcp.service.d /etc/systemd/system/podman-restart.service.d /var/lib/tailscale
    cp -a /tmp/restore-110/etc/cdi/nvidia.yaml /etc/cdi/nvidia.yaml
    cp -a /tmp/restore-110/etc/nvidia-container-runtime/config.toml /etc/nvidia-container-runtime/config.toml
    cp -a /tmp/restore-110/etc/nftables.conf /etc/nftables.conf
    cp -a /tmp/restore-110/etc/containers/containers.conf.d/. /etc/containers/containers.conf.d/
    cp -a /tmp/restore-110/etc/tmpfiles.d/podman-docker-sock.conf /etc/tmpfiles.d/podman-docker-sock.conf
    cp -a /tmp/restore-110/etc/systemd/system/podman-tcp.service /etc/systemd/system/podman-tcp.service
    cp -a /tmp/restore-110/etc/systemd/system/podman-tcp.service.d/. /etc/systemd/system/podman-tcp.service.d/
    cp -a /tmp/restore-110/etc/systemd/system/podman-restart.service.d/. /etc/systemd/system/podman-restart.service.d/
    cp -a /tmp/restore-110/var/lib/tailscale/tailscaled.state /var/lib/tailscale/tailscaled.state
    systemctl daemon-reload
    systemctl enable --now nftables podman.socket podman-tcp.service podman-restart.service
    ```

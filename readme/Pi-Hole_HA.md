# Pi-Hole setup for RPI 4 for high availability using nebula sync and keepalived

```
sudo apt update && sudo apt upgrade -y && sudo apt install wget curl && sudo apt autoremove -y
curl -sSL https://get.docker.com | sh
sudo usermod -aG docker $USER
mkdir -p /opt/dockge /opt/stacks/pihole_sync /opt/stacks/dashdot
sudo reboot
```

## Installing Pi-Hole and Unbound
```
curl -sSL https://install.pi-hole.net | bash
pihole setpassword
sudo reboot
sudo apt install unbound -y
sudo nano /etc/unbound/unbound.conf.d/pi-hole.conf
sudo service unbound restart
```
- ### Unbound Config
```
server:
  verbosity: 0
  interface: 127.0.0.1
  port: 5335
  do-ip6: yes
  do-ip4: yes
  do-udp: yes
  do-tcp: yes
  incoming-num-tcp: 1024
  outgoing-range: 8192
  num-queries-per-thread: 4096
  tcp-upstream: yes
  num-threads: 4
  hide-identity: yes
  hide-version: yes
  harden-glue: yes
  harden-dnssec-stripped: yes
  harden-referral-path: yes
  use-caps-for-id: no
  harden-algo-downgrade: no
  qname-minimisation: yes
  aggressive-nsec: yes
  rrset-roundrobin: yes
  cache-min-ttl: 300
  cache-max-ttl: 14400
  msg-cache-slabs: 8
  rrset-cache-slabs: 8
  infra-cache-slabs: 8
  key-cache-slabs: 8
  serve-expired: yes
  serve-expired-ttl: 3600
  edns-buffer-size: 1232
  prefetch: yes
  prefetch-key: yes
  target-fetch-policy: "3 2 1 1 1"
  unwanted-reply-threshold: 10000000
  rrset-cache-size: 256m
  msg-cache-size: 128m
  so-rcvbuf: 1m
  private-address: 192.168.1.0/24
  private-address: 192.168.29.0/24
  private-address: 172.16.0.0/12
  private-address: 10.0.0.0/8
  private-address: fd00::/8
  private-address: fe80::/10
  tls-cert-bundle: "/etc/ssl/certs/ca-certificates.crt"
forward-zone:
  name: "."
  forward-tls-upstream: yes
  forward-first: no

  forward-addr: 8.8.8.8@853#dns.google
  forward-addr: 8.8.4.4@853#dns.google
  forward-addr: 2001:4860:4860::8888@853#dns.google
  forward-addr: 2001:4860:4860::8844@853#dns.google

  forward-addr: 1.1.1.1@853#cloudflare-dns.com
  forward-addr: 1.0.0.1@853#cloudflare-dns.com
  forward-addr: 2606:4700:4700::1111@853#cloudflare-dns.com
  forward-addr: 2606:4700:4700::1001@853#cloudflare-dns.com

  forward-addr: 9.9.9.9@853#dns.quad9.net
  forward-addr: 149.112.112.112@853#dns.quad9.net
  forward-addr: 2620:fe::fe@853#dns.quad9.net
  forward-addr: 2620:fe::9@853#dns.quad9.net
```

## KeepAlived (Same setup for Primary and Secondary device)

```
sudo apt install keepalived
sudo nano /etc/keepalived/keepalived.conf
```

- ### /etc/keepalived/check_pihole.sh
```
#!/bin/bash

pidof pihole-FTL > /dev/null
```

- ### config for primary device `/etc/keepalived/keepalived.conf`
```
vrrp_script chk_pihole {
    script "/etc/keepalived/check_pihole.sh"
    interval 2
    weight -20
}

vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 150
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass piholevip
    }
    virtual_ipaddress {
        192.168.1.245
    }
    track_script {
        chk_pihole
    }
}
```

- ### config for secondary device `/etc/keepalived/keepalived.conf`
```
vrrp_script chk_pihole {
    script "/etc/keepalived/check_pihole.sh"
    interval 2
    weight -20
}

vrrp_instance VI_1 {
    state BACKUP
    interface eth0
    virtual_router_id 51
    priority 100
    advert_int 1
    virtual_ipaddress {
        192.168.1.245
    }
    authentication {
        auth_type PASS
        auth_pass piholevip
        }
    track_script {
        chk_pihole
    }
}
```

```
sudo systemctl enable keepalived.service
sudo reboot
```
- # Docker

- ## Dockge compose 
    ```
    cd /opt/dockge
    sudo wget https://raw.githubusercontent.com/louislam/dockge/master/compose.yaml
    ```

- ## Nebula-Sync compose `/opt/stacks/pihole_sync/compose.yaml`
    ```
    services:
    nebula-sync:
        container_name: nebula-sync
        environment:
        - PRIMARY=http://192.168.1.252|<check KeePassXC>
        - REPLICAS=http://192.168.1.20|<check KeePassXC>
        - FULL_SYNC=true
        - RUN_GRAVITY=true
        - CRON=*/15 * * * *
        - SYNC_CONFIG_DNS=true
        - SYNC_CONFIG_DHCP=false
        - SYNC_CONFIG_NTP=true
        - SYNC_CONFIG_RESOLVER=true
        - SYNC_CONFIG_DATABASE=true
        - SYNC_CONFIG_MISC=true
        - SYNC_CONFIG_DEBUG=true
        - SYNC_GRAVITY_DHCP_LEASES=true
        - SYNC_GRAVITY_GROUP=true
        - SYNC_GRAVITY_AD_LIST=true
        - SYNC_GRAVITY_AD_LIST_BY_GROUP=true
        - SYNC_GRAVITY_DOMAIN_LIST=true
        - SYNC_GRAVITY_DOMAIN_LIST_BY_GROUP=true
        - SYNC_GRAVITY_CLIENT=true
        - SYNC_GRAVITY_CLIENT_BY_GROUP=true
        - TZ=Asia/Calcutta
        image: ghcr.io/lovelaze/nebula-sync:latest
        restart: always
    networks: {}
    ```

- ## Dashdot compose `/opt/stacks/dashdot/compose.yaml`
    ```
    services:
    dashdot:
        stdin_open: true
        tty: true
        ports:
        - 90:3001
        volumes:
        - /:/mnt/host:ro
        privileged: true
        image: mauricenino/dashdot
        restart: always
        networks: []
        environment: []
        depends_on: []
    networks: {}
    ```

## Start the services
```
cd /opt/dockge && docker compose up -d

cd /opt/stacks/dashdot && docker compose up -d

cd /opt/stacks/pihole_sync && docker compose up -d
```

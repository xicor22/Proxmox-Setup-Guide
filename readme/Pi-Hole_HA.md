# Pi-Hole setup for RPI 4 for high availability using nebula sync and keepalived

```
sudo apt update && sudo apt upgrade -y && sudo apt install -y wget curl podman podman-compose podman-docker docker-compose nftables && sudo apt autoremove -y
sudo mkdir -p /opt/dockge /opt/stacks/pihole_sync /opt/stacks/glances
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
        10.0.0.245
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
        10.0.0.245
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
- # Podman

- ## Enable Podman socket and auto-restart
    ```
    sudo systemctl enable --now podman.socket podman-restart.service
    ```

- ## Enable Podman TCP API for Homarr (`/etc/systemd/system/podman-tcp.service`)
    ```
    [Unit]
    Description=Podman API TCP Service (Docker-compatible)
    After=network-online.target
    Wants=network-online.target

    [Service]
    Type=simple
    ExecStart=/usr/bin/podman system service --time=0 tcp://0.0.0.0:2375
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target
    ```
    ```
    sudo systemctl daemon-reload
    sudo systemctl enable --now podman-tcp.service
    ```

- ## Restrict Podman TCP API (port 2375) to Homarr with nftables (`/etc/nftables.conf`)
    > Note: Update the allowed IP(s) if your Homarr LAN or Tailscale IP changes. Uses `flush table inet filter` instead of `flush ruleset` so Podman (`netavark`) and Tailscale rules are preserved.
    ```
    #!/usr/sbin/nft -f

    add table inet filter
    flush table inet filter

    table inet filter {
        chain input {
            type filter hook input priority filter; policy accept;

            # Restrict unencrypted Podman TCP API (2375) to localhost + Homarr only
            iif "lo" tcp dport 2375 accept
            ip saddr { 10.0.0.249, 100.117.245.19 } tcp dport 2375 accept
            tcp dport 2375 counter drop
        }
        chain forward {
            type filter hook forward priority filter; policy accept;
        }
        chain output {
            type filter hook output priority filter; policy accept;
        }
    }
    ```
    ```
    sudo systemctl enable --now nftables
    ```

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
    ```

- ## Nebula-Sync compose `/opt/stacks/pihole_sync/compose.yaml`
    ```
    services:
      nebula-sync:
        container_name: nebula-sync
        environment:
          - PRIMARY=http://10.0.0.252|<check KeePassXC>
          - REPLICAS=http://10.0.0.20|<check KeePassXC>
          - FULL_SYNC=true
          - RUN_GRAVITY=true
          - CRON=*/15 * * * *
          - SYNC_CONFIG_DNS=true
          - SYNC_CONFIG_DHCP=false
          - SYNC_CONFIG_NTP=true
          - SYNC_CONFIG_RESOLVER=true
          - SYNC_CONFIG_DATABASE=true
          - SYNC_CONFIG_MISC=false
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

- ## Glances compose `/opt/stacks/glances/compose.yaml`
    ```
    services:
      monitoring:
        image: docker.io/nicolargo/glances:latest
        container_name: glances
        restart: always
        pid: host
        network_mode: host
        security_opt:
          - label=disable
        volumes:
          - /run/podman/podman.sock:/var/run/docker.sock:ro
          - /etc/os-release:/etc/os-release:ro
          - /home/saksham/glances.conf:/etc/glances/glances.conf:ro
        environment:
          - GLANCES_OPT=-w -B 0.0.0.0
    ```

- ### Glances config `/home/saksham/glances.conf`
    ```
    [global]
    refresh=5
    check_update=False
    history_size=1200

    [outputs]
    max_processes_display=25

    [quicklook]
    disable=False
    list=cpu,mem,load
    bar_char=▪
    cpu_careful=50
    cpu_warning=70
    cpu_critical=90
    mem_careful=50
    mem_warning=70
    mem_critical=90
    swap_careful=50
    swap_warning=70
    swap_critical=90
    load_careful=70
    load_warning=100
    load_critical=500
    gpu_proc_careful=50
    gpu_proc_warning=70
    gpu_proc_critical=90
    gpu_mem_careful=50
    gpu_mem_warning=70
    gpu_mem_critical=90

    [system]
    disable=False

    [cpu]
    disable=False
    total_careful=65
    total_warning=75
    total_critical=85
    total_log=True
    user_careful=50
    user_warning=70
    user_critical=90
    user_log=False
    system_careful=50
    system_warning=70
    system_critical=90
    system_log=False
    steal_careful=50
    steal_warning=70
    steal_critical=90

    [percpu]
    disable=False
    max_cpu_display=4
    user_careful=50
    user_warning=70
    user_critical=90
    iowait_careful=50
    iowait_warning=70
    iowait_critical=90
    system_careful=50
    system_warning=70
    system_critical=90

    [gpu]
    disable=False
    proc_careful=50
    proc_warning=70
    proc_critical=90
    mem_careful=50
    mem_warning=70
    mem_critical=90
    temperature_careful=60
    temperature_warning=70
    temperature_critical=80

    [npu]
    disable=True

    [mpp]
    disable=True

    [mem]
    disable=False
    careful=50
    warning=70
    critical=90

    [memswap]
    disable=False
    careful=50
    warning=70
    critical=90

    [load]
    disable=False
    careful=0.7
    warning=1.0
    critical=5.0

    [network]
    disable=False
    rx_careful=70
    rx_warning=80
    rx_critical=90
    tx_careful=70
    tx_warning=80
    tx_critical=90
    hide_no_up=True
    hide_no_ip=True
    hide_zero=False

    [ip]
    disable=False
    refresh=60
    public_disabled=True
    public_refresh_interval=300
    public_api=https://ipv4.ipleak.net/json/
    public_field=ip
    public_template={continent_name}/{country_name}/{city_name}

    [connections]
    disable=True

    [wifi]
    disable=False
    careful=-65
    warning=-75
    critical=-85

    [diskio]
    disable=False
    hide=loop.*,/dev/loop.*,zram.*,.*p[0-9]+$
    hide_zero=False
    show=mmcblk0$
    rx_latency_careful=10
    rx_latency_warning=20
    rx_latency_critical=50
    tx_latency_careful=10
    tx_latency_warning=20
    tx_latency_critical=50

    [fs]
    disable=False
    refresh=60
    show=^\/home\/saksham$
    careful=50
    warning=70
    critical=90

    [irq]
    disable=True

    [folders]
    disable=False
    refresh=60

    [cloud]
    disable=True

    [raid]
    disable=True

    [smart]
    disable=True

    [hddtemp]
    disable=False
    host=127.0.0.1
    port=7634

    [sensors]
    disable=False
    refresh=10
    hide=unknown.*
    temperature_core_careful=45
    temperature_core_warning=65
    temperature_core_critical=80

    [processcount]
    disable=False

    [processlist]
    disable=False
    disable_stats=cpu_num
    cpu_careful=50
    cpu_warning=70
    cpu_critical=90
    mem_careful=50
    mem_warning=70
    mem_critical=90
    nice_warning=-20,-19,-18,-17,-16,-15,-14,-13,-12,-11,-10,-9,-8,-7,-6,-5,-4,-3,-2,-1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19
    status_ok=R,W,P,I
    status_critical=Z,D

    [ports]
    disable=False
    refresh=30
    timeout=3
    port_default_gateway=False

    [vms]
    disable=True

    [containers]
    disable=False
    refresh=30
    max_name_size=20
    disable_stats=command
    all=False

    [amps]
    disable=False

    [alert]
    disable=False
    ```

## Start the services
```
cd /opt/dockge && sudo podman compose up -d

cd /opt/stacks/glances && sudo podman compose up -d

cd /opt/stacks/pihole_sync && sudo podman compose up -d
```

- # Fan Control (PWM)

Uses [ar51an/raspberrypi-fan-control](https://github.com/ar51an/raspberrypi-fan-control) (WiringPi build) to dynamically control a PWM fan on **GPIO 18** based on CPU temperature.

- ## 1. Enable hardware PWM (`/boot/firmware/config.txt`)
    Add this line to `/boot/firmware/config.txt`:
    ```
    dtoverlay=pwm-2chan,pin=18,func=2
    ```

- ## 2. Install WiringPi
    ```
    wget https://github.com/WiringPi/WiringPi/releases/download/3.18/wiringpi_3.18_arm64.deb
    sudo apt install ./wiringpi_3.18_arm64.deb
    rm wiringpi_3.18_arm64.deb
    ```

- ## 3. Install `fan-control` binary
    Download the WiringPi `fan-control` binary from the [latest release](https://github.com/ar51an/raspberrypi-fan-control/releases/latest) (under `build/`) and place it in `/opt/gpio/fan/`:
    ```
    sudo mkdir -p /opt/gpio/fan
    # Copy fan-control into /opt/gpio/fan/fan-control
    sudo chmod +x /opt/gpio/fan/fan-control
    sudo chown root:root /opt/gpio/fan/fan-control
    ```
    *(If you ever need to compile from source instead: `sudo apt install -y libsystemd-dev` then `sudo gcc -Wall -O2 fan-control-wiringpi.c -o fan-control -lwiringPi -lsystemd`.)*

- ## 4. Config `/opt/gpio/fan/params.conf`
    ```
    PWM_PIN=18
    TACHO_PIN=23
    RPM_MAX=6500
    RPM_MIN=2000
    RPM_OFF=0
    TEMP_MAX=80
    TEMP_LOW=55
    WAIT=5000
    TACHO_ENABLED=0
    THERMAL_FILE=/sys/class/thermal/thermal_zone0/temp
    ```
    ```
    sudo chown root:root /opt/gpio/fan/params.conf
    ```

- ## 5. Systemd service `/etc/systemd/system/fan-control.service`
    ```
    [Unit]
    Description=Fan Speed Control Service
    DefaultDependencies=no

    [Service]
    Type=simple
    User=root
    ExecStart=/opt/gpio/fan/fan-control
    ExecStop=/bin/kill -s SIGINT $MAINPID
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target
    ```
    ```
    sudo chown root:root /etc/systemd/system/fan-control.service
    sudo systemctl daemon-reload
    sudo systemctl enable --now fan-control.service
    sudo reboot
    ```

- ## Verify
    ```
    sudo systemctl status fan-control.service
    sudo journalctl -u fan-control
    ```

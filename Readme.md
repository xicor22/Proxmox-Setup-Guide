# Proxmox setup

Guide to setup my proxmox machine so I don't need to google everything everytime I need to setup a new machine.

---
- ## [ISO Link](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso)<br>
- ## Update
```
apt update && apt upgrade -y && apt autoremove -y
```

- ## Resize local and remove local-lvm

    - From the Proxmox GUI: <br>
      Go to Datacenter → Storage. <br>
      Select local-lvm & remove.<br>
      Run these:
        ```
        lvremove /dev/pve/data 
        lvextend -l +100%FREE /dev/pve/root
        resize2fs /dev/mapper/pve-root
        ```

- ## Install SSH 
```
apt install -y openssh-server
systemctl enable --now ssh
```

### /etc/ssh/sshd_config

```
port 2205
PermitRootLogin yes
PubkeyAuthentication yes
PasswordAuthentication no
```
### .ssh/authorized_keys

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKuVL6zOjO+PGsnlVa6KkulK85NcMMD+ULhojcPHyDai Moto_Termux
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINSsfdvBG1FG9Wi4ZuSOg134IacoypG8cI4JZpjTOvjt saksham singh@DESKTOP-5QVDGS5
```

- ## Install Powertop 
```
apt install powertop -y
powertop --auto-tune
```

- ## Install [Proxmorph](https://github.com/IT-BAER/proxmorph)
```
apt install lm-sensors -y
bash <(curl -fsSL https://raw.githubusercontent.com/IT-BAER/proxmorph/main/install.sh) install
```

- ## Install [Tailscale](https://tailscale.com/download/linux)
```
curl -fsSL https://tailscale.com/install.sh | sh
echo 'net.ipv4.ip_forward = 1' | tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | tee -a /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
tailscale up
tailscale set --accept-routes=false --accept-dns=false --advertise-routes=192.168.1.0/24 --ssh --accept-risk=ssh --auto-update --advertise-exit-node --exit-node-allow-lan-access 
```

- ## Setup Google Drive for backups
    ### [Synbricks Tutorial Link](https://syncbricks.com/proxmox-google-drive-integration-rclone-setup-guide/)
    ### Service file `/etc/systemd/system/gdrive.service`

```
[Unit]
Description=rclone for G drive for proxup
AssertPathIsDirectory=/mnt/gdrive
After=network.service

[Service]
Type=simple
ExecStart=/usr/bin/rclone mount drive: /mnt/gdrive --config=/root/.config/rclone/rclone.conf --allow-other --poll-interval 10m --vfs-cache-mode full --cache-dir /mnt/pve/NAS/rclone-cache --vfs-cache-max-age 24h --buffer-size 64M --drive-chunk-size 64M --transfers 1 --tpslimit 4 --timeout 1h
ExecStop=/bin/fusermount -u /mnt/gdrive
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
```
### Rclone config - `/root/.config/rclone/rclone.conf`
    ```
    Check KeePassXC
    ```

- ## Run [Proxmox Community Scripts](https://community-scripts.org)
```
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/microcode.sh)" 

bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"

bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/cron-update-lxcs.sh)"

alias upp='var_backup=no var_container=all var_unattended=yes var_skip_confirm=yes var_auto_reboot=yes bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/update-apps.sh)"' #alias to run updates for lxc services

bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/addon/cronmaster.sh)"
```

- ## Install services

    - ### [Home Assistant OS](https://community-scripts.org/scripts/haos-vm)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/vm/haos-vm.sh)"
    ```

    - ### [Pi-Hole](https://community-scripts.org/scripts/pihole) | [Pi-Hole HA Setup](https://github.com/xicor22/Proxmox-Setup-Guide/tree/main/readme/Pi-Hole_HA.md)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/pihole.sh)"

    ### Run in LXCs console
    pihole setpassword
    ```

    - ### [Dockge](https://community-scripts.org/scripts/dockge) 
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/addon/dockge.sh)"
    ```

    - ### [DDNS-Updater](https://community-scripts.org/scripts/ddns-updater)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/ddns-updater.sh)"
    ```

    - ### [Pi.Alert](https://community-scripts.org/scripts/pialert)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/pialert.sh)"
    ```

    - ### [Speedtest-Tracker](https://community-scripts.org/scripts/speedtest-tracker)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/speedtest-tracker.sh)"
    ```

    - ### [ConvertX](https://community-scripts.org/scripts/convertx)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/convertx.sh)"
    ```

    - ### [Homelable](https://community-scripts.org/scripts/homelable)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/homelable.sh)"
    ```

    - ### [Homarr](https://community-scripts.org/scripts/homarr)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/homarr.sh)"
    ```

    - ### [Alpine-IT-Tools](https://community-scripts.org/scripts/alpine-it-tools)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/alpine-it-tools.sh)"
    ```

    - ### [Nginx Proxy Manager](https://community-scripts.org/scripts/nginxproxymanager)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/nginxproxymanager.sh)"
    ```

    - ### [Bambuddy](https://community-scripts.org/scripts/bambuddy)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/bambuddy.sh)"
    ```

    - ### [HomeBox](https://community-scripts.org/scripts/homebox)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/homebox.sh)"
    ```

    - ### 
    ```
    
    ```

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
tailscale set --accept-routes=false --accept-dns=false  --auto-update --advertise-exit-node --exit-node-allow-lan-access #Only advertise a single subnet router per network  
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
alias upd="apt update && apt install pve-headers && apt upgrade -y && apt autoremove -y"

bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/addon/cronmaster.sh)"
```

- ## Install NVIDIA Drivers (LXC GPU Passthrough)
    > Note: LXC GPU passthrough and VM (VFIO) GPU passthrough conflict with each other — choose one. If reverting from VM passthrough, remove or comment out your entries in `/etc/modprobe.d/vfio.conf` and `/etc/modprobe.d/blacklist-nvidia.conf`, run `update-initramfs -u -k all`, and reboot.

    - ### Prerequisites
        - Disable **Secure Boot** in BIOS/UEFI (otherwise unsigned kernel modules will prompt for signing).
        - Install build prerequisites and Proxmox headers:
        ```
        apt update
        apt install -y build-essential software-properties-common make pve-headers
        update-initramfs -u
        ```

    - ### Install on Proxmox Host
        - Download the latest Linux `.run` driver for your GPU from the [NVIDIA Driver Downloads](https://www.nvidia.com/en-us/drivers/) page and copy it to `/root/` on the Proxmox host. *(Alternatively, you can run `apt install -y nvidia-driver` for the Debian repo version, though it may not be the latest.)*
        - Make it executable, run the installer, and follow the wizard prompts:
        ```
        cd /root
        chmod +x NVIDIA-Linux-*.run
        ./NVIDIA-Linux-*.run
        ```
        - Reboot the host and verify:
        ```
        reboot
        # After reboot
        nvidia-smi
        ```

    - ### Pass GPU Devices to LXC Container
        - Identify the NVIDIA device nodes on the host:
        ```
        ls -al /dev/nvidia*
        ```
        - In the Proxmox GUI, open your LXC → **Resources** → **Add** → **Device Passthrough**, and add each listed device (for example: `/dev/nvidia0`, `/dev/nvidiactl`, `/dev/nvidia-uvm`, `/dev/nvidia-uvm-tools`, `/dev/nvidia-caps/nvidia-cap1`, `/dev/nvidia-caps/nvidia-cap2`).

    - ### Install Inside LXC Container
        - With the LXC container powered on, push the **exact same** `.run` driver file from the host into the container:
        ```
        pct push <CTID> /root/NVIDIA-Linux-<version>.run /root/NVIDIA-Linux-<version>.run
        ```
        - Inside the LXC console, install the userspace driver **without** kernel modules:
        ```
        chmod +x /root/NVIDIA-Linux-<version>.run
        /root/NVIDIA-Linux-<version>.run --no-kernel-module
        ```
        - *(Optional — only if running Docker inside the LXC)* Install the CUDA and NVIDIA Container Toolkit:
        ```
        apt update
        apt install -y nvidia-cuda-toolkit nvidia-container-toolkit
        ```
        - Verify inside the container:
        ```
        nvidia-smi
        ```

    - ### Update NVIDIA Drivers
        1. Ensure Proxmox kernel headers and packages are up to date (or run your `upd` alias):
        ```
        apt update && apt install pve-headers && apt upgrade -y && apt autoremove -y
        ```
        2. Download the new NVIDIA `.run` driver file to `/root/` on the Proxmox host (remove older `.run` files first if needed), install it, and reboot:
        ```
        cd /root
        chmod +x NVIDIA-Linux-<new-version>.run
        ./NVIDIA-Linux-<new-version>.run
        reboot
        ```
        3. After reboot, verify on the host and check that your device paths haven't changed:
        ```
        nvidia-smi
        ls -al /dev/nvidia*
        ```
        4. Push the **exact same** `.run` file to each GPU-enabled LXC container:
        ```
        pct push <CTID> /root/NVIDIA-Linux-<new-version>.run /root/NVIDIA-Linux-<new-version>.run
        ```
        5. Inside each LXC container, run the installer with `--no-kernel-module` and verify:
        ```
        chmod +x /root/NVIDIA-Linux-<new-version>.run
        /root/NVIDIA-Linux-<new-version>.run --no-kernel-module
        nvidia-smi
        ```
        *(If running Docker inside the LXC, also keep `nvidia-cuda-toolkit` and `nvidia-container-toolkit` up to date via `apt`. Reboot the LXC if `nvidia-smi` reports a version mismatch.)*

    > **Credit / Post Note:** Based on [How to Enable GPU Passthrough to LXC Containers in Proxmox](https://www.virtualizationhowto.com/2025/05/how-to-enable-gpu-passthrough-to-lxc-containers-in-proxmox/) by Brandon Lee (*Virtualization Howto*, May 2025).

- ## Install services

    - ### Copy Community Script Variables
    ```
    mkdir -p /usr/local/community-scripts/defaults
    curl -fsSL https://github.com/xicor22/Proxmox-Setup-Guide/archive/refs/heads/main.tar.gz | tar -xz -C /usr/local/community-scripts/defaults --strip-components=2 "Proxmox-Setup-Guide-main/variables"
    ```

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

    - ### [Podman](https://community-scripts.org/scripts/podman) 
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/podman.sh)"
    ```

    - ### [DDNS-Updater](https://community-scripts.org/scripts/ddns-updater)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/ddns-updater.sh)"
    ```

    - ### [Excalidraw](https://community-scripts.org/scripts/excalidraw)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/excalidraw.sh)"
    ```

    - ### [MySpeed](https://community-scripts.org/scripts/myspeed)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/myspeed.sh)"
    ```

    - ### [OpenWebUI](https://community-scripts.org/scripts/openwebui)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/openwebui.sh)"
    ```

    - ### [Homarr](https://community-scripts.org/scripts/homarr)
    ```
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/homarr.sh)"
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

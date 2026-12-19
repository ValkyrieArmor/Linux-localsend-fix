# Arch-linux-localsend-fix

This short tutorial explains how to get LocalSend discovering devices on your local network after installing it via `yay` on Arch Linux or EndeavourOS.

## Cause

LocalSend uses port **53317** (TCP and UDP) to discover devices and transfer files. `firewalld` blocks this port by default, so other devices on the network cannot see your machine.

Do not open this port in the `public` zone. Doing so exposes your machine to every public network you join. Open it only in the `home` zone, and assign the `home` zone only to your home network.

## Requirements

- `firewalld` is running: `systemctl status firewalld`
- NetworkManager manages your network (the default on EndeavourOS)

## Steps

### 1. Remove the port from the `public` zone (if you added it earlier)

```
sudo firewall-cmd --zone=public --permanent --remove-port=53317/tcp
sudo firewall-cmd --zone=public --permanent --remove-port=53317/udp
```

### 2. Open the port in the `home` zone

```
sudo firewall-cmd --zone=home --permanent --add-port=53317/tcp
sudo firewall-cmd --zone=home --permanent --add-port=53317/udp
sudo firewall-cmd --reload
```

### 3. Assign the `home` zone to your home network

List your connections:

```
nmcli connection show
```

Replace `HOME_WIFI` with the name of your home Wi-Fi connection:

```
sudo nmcli connection modify "HOME_WIFI" connection.zone home
sudo nmcli connection up "HOME_WIFI"
```

### 4. Verify

```
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=home --list-ports
```

Expected result: your home network is in the `home` zone, and `53317/tcp` and `53317/udp` appear in the port list.

## Daily use

- **At home:** the machine connects to your home Wi-Fi, the `home` zone applies, and LocalSend works without any extra steps.
- **In public places:** the machine uses the `public` zone, and LocalSend cannot see other devices. This is the intended behavior.
- **Sending files away from home:** use a hotspot from your own phone. Assign the `home` zone to that hotspot with the same command as step 3, replacing `HOTSPOT_NAME`.

## Notes

- Networks you have not assigned to the `home` zone will not open the port. This is intentional.
- Guests on your home network can also see your machine in LocalSend.
- To close the port completely:

```
sudo firewall-cmd --zone=home --permanent --remove-port=53317/tcp
sudo firewall-cmd --zone=home --permanent --remove-port=53317/udp
sudo firewall-cmd --reload
```

## References

- Arch Wiki, firewalld: https://wiki.archlinux.org/title/Firewalld
- Arch Wiki, NetworkManager: https://wiki.archlinux.org/title/NetworkManager
- LocalSend: https://localsend.org

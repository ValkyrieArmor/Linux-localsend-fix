# Arch-linux-localsend-fix
This short tutorial explains how to resolve local connecting issues with LocalSend after installing it via yay. The problem is probably about not enabling TCP/UDP for 53317 by default.

```
sudo firewall-cmd --permanent --add-port=53317/tcp
```
```
sudo firewall-cmd --permanent --add-port=53317/udp
```
```
sudo firewall-cmd --reload
```

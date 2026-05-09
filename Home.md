Welcome to the iac wiki!

Voici un exemple de procédure sur Proxmox

L'objectif est de garder en mémoire les différents  tests effectués

Version de proxmox : 8.4.17

- Installation d'un Debian 12.8.0 netinst de base afin d'avoir un OS de base
- Vérifier bien que Qemu-guest-agent est bien installé 

`apt-get install qemu-guest-agent`

L'option de proxmox "QEMU Guest Agent" doit être activé. Il faut Arrêter la VM et la redémarrer après avoir activé l'option.

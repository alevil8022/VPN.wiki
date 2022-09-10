**### Desplegar VPN Personal en GCLOUD**

1.- Abrir una cuenta Free en Gcloud

2.- Ir a Marketplace y Buscar "Docker Compose Server on Ubuntu"

3.- Seleccionar la imagen de preferencia

4.- Luego de iniciada la Imagen, entrar via ssh a la VM Creada.

5.- con el usuario root crear un directorio llamado wireguard

6.- Crear el archivo docker-compose.yaml

> version: '3.7'
>
> services:
>   wireguard:
>     image: linuxserver/wireguard
>     container_name: wireguard
>     cap_add:
>       - NET_ADMIN
>       - SYS_MODULE
>     environment:
>       - PUID=1000
>       - PGID=1000
>       - TZ=America/Los_Angeles     # Cambiar el TimeZone segun sea el caso y la zona donde se desplego la VM
>       - SERVERURL=34.125.188.1     # Cambiar la ip Publica otorgada por gcloud para la VM creada  
>       - SERVERPORT=51820 #optional
>       - PEERS=2 #optional
>       - PEERDNS=auto #optional
>       - INTERNAL_SUBNET=10.0.2.0 #optional
>     volumes:
>       - /root/wireguard:/config
>       - /lib/modules:/lib/modules
>       - /usr/src:/usr/src
>     ports:
>       - 51820:51820/udp
>     sysctls:
>       - net.ipv4.conf.all.src_valid_mark=1
>     restart: unless-stopped


7.- Crear la regla de Firewall 

> **Nombre de la regla:** vpn51820
>
> **Priority:** 1000
>
> **Targets:** All Instance in the Network
>
> **Souce Filter:** IPv4 ranges
>
> **Source IPv4 ranges:** 0.0.0.0/0
>
> **Second source filter:** None
>
> **Specified protocols and ports**
>
> TCP 51820
>
> UDP 51820


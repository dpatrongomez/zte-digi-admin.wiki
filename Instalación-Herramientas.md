# Instalar herramientas necesarias
En mi caso voy a enseñar como instalar todas las herramientas necesarias desde la consola para llevar a cabo el tutorial en un **Kubuntu 20.04.1 LTS**.

Si no te quieres complicar puedes instalar todo lo necesario con el script **install.sh**. Para ello, debes ejecutar los siguientes comandos:
1. Damos permiso de ejecución
`chmod +x ./install.sh`
2. Ejecutamos el script con permisos de root
`sudo ./install.sh`
## wireshark
`sudo apt install wireshark`
## network-manager
Esta herramienta ya se encuentra instalada en el sistema operativo
## mitmproxy 
`sudo apt install python3-pip`

`sudo pip3 install mitmproxy`
## lighttpd y stunnel
`sudo apt install lighttpd`

`sudo apt install gamin`

`sudo systemctl start lighttpd`

`sudo systemctl enable lighttpd`

`sudo apt install stunnel4`

## rp-pppoe
`sudo apt install ppp ppp-dev pppoeconf build-essential`

`wget -O rp-pppoe.tar.gz https://dianne.skoll.ca/projects/rp-pppoe/download/rp-pppoe-3.14.tar.gz`

`tar xvf rp-pppoe.tar.gz`

`cd rp-pppoe-3.14/src`

`./configure`

`sudo make`

`sudo make install`

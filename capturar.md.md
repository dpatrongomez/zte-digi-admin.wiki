# capturar la comunicación con el servidor tr-069 de digi (opcional)

Arrancamos mitmproxy

`mitmproxy --mode transparent --showhost --listen-port 8080 --ssl-insecure`

y redirigimos a el todos los mensajes para el servidor tr-069 de digi

`iptables -t nat -A PREROUTING -p tcp --dest 188.26.208.7 -j REDIRECT --to-port 8080`

Arracamos el servidor PPPoE

`pppoe-server -C ftth -L 10.0.0.1 -I vlan20usb -p /etc/ppp/allip -F`

y podremos ver la comunicación en mitmproxy. No tiene mucha utilidad, la verdad.

# reset de fábrica

Si se hace un reset de fábrica al router se ve algo más pero no llega a provisionar del todo.
Durante la fase inicial el usuario/password PPPoE son `digiuser@digi`/`123456`

# quitar la redirección

Para el siguiente paso hay que quitar la redirección a mitmproxy

`iptables -t nat -D PREROUTING -p tcp --dest 188.26.208.7 -j REDIRECT --to-port 8080`

[Continuar](simula-tr069.md)

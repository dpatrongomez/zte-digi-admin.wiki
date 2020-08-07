# entrar el en router con password de admin y obtener el fichero config.bin

Intentamos entrar con el usuario admin y la password que acabamos de ajustar.
En el apartado `Management & diagnosis`, `System management`, `User configuration management`,
pulsando el botón `backup configuration` podremos guardar el fichero `config.bin`.

## reglas digi

En el `firewall`, `local service control` podemos ver las reglas que autorizan el acceso 
a digi e impiden el acceso por ssh (por otro lado bastante inútil) desde la red local.

Yo he cambiado `access1..4` a `discard` y `lan_ssh` a `allow`

## deshabilitar tr-069

Para deshabilitar tr-069 hay que poner una dirección del servidor ficticia, o incluso poner la
dirección de nuestro propio servidor para interceptar los comandos. No estoy seguro de que funcione.

[Continuar](descifrar-config.md)
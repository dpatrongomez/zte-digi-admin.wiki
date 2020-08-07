# descifrar el fichero config.bin

El fichero config.bin contiene todos los parámetros **menos** la configuración del voip.

Primero hay que seguir las instrucciones para instalar [zte-config-utility](https://github.com/mkst/zte-config-utility), después para descifrar el fichero

`python3 examples/decode.py --serial ZTEXXXXXXXXXXXX config.bin config.txt`

(usando el numero de serie del router en lugar de `ZTEXXXXXXXXXXXX`).

[Continuar](crear-config.md)


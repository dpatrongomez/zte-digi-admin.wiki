# entrar por telnet al router, obtener el fichero db_user_cfg.xml y descifrarlo

Ponemos una memoria usb formateada en fat o ntfs en el puerto usb del router, entramos por telnet al router

```
$ telnet 192.168.1.1
Trying 192.168.1.1...
Connected to 192.168.1.1.
Escape character is '^]'.
ZXHN H298A
Login: usuario
Password: 

BusyBox v1.17.2 (2019-07-26 10:35:26 CST) built-in shell (ash)
Enter 'help' for a list of built-in commands.
```

copiamos el fichero db_user_cfg.xml a la memoria usb

```
$ cp /proc/cfg/db_user_cfg.xml /mnt/usb1_1/
```

y lo copiamos a nuestro ordenador (bien quitando la memoria, bien usando el servidor samba/ftp del router).

Después se descifra igual que el config.bin

`python3 examples/decode.py --serial ZTEXXXXXXXXXXXX db_user_cfg.xml db_user_cfg.txt`

y ahí sí que están todos los parámetros.

Y colorin colorado, este cuento se ha acabado (o no, no os he contado todo amiguitos....)

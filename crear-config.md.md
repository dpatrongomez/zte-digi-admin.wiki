# crear un nuevo config.bin con el acceso telnet habilitado

En el fichero `config.txt` creado en el paso anterior, buscamos la sección `<Tbl name="TelnetCfg" RowCount="1">` y la
modificamos de la siguiente manera:

```
<Tbl name="TelnetCfg" RowCount="1">
<Row No="0">
<DM name="TS_Enable" val="1"/>
<DM name="Wan_Enable" val="0"/>
<DM name="Lan_Enable" val="0"/>
<DM name="TS_Port" val="23"/>
<DM name="TS_UName" val="usuario"/>
<DM name="TS_UPwd" val="password"/>
<DM name="Max_Con_Num" val="5"/>
<DM name="Max_Auth_Tries" val="30000"/>
<DM name="Auth_Lock_Time" val="1"/>
<DM name="ProcType" val="0"/>
<DM name="Level" val="2"/>
<DM name="DSCPRemark" val="-1"/>
<DM name="VLanPrioRemark" val="-1"/>
<DM name="QueueNum" val="-1"/>
</Row>
</Tbl>
```

No sé si valen las mismas restricciones de la password de admin, yo por no saber ni leer ni escribir he usado el mismo patrón
(mayusculas, minusculas, simbolos y numeros).

Después creamos un nuevo config 

`python3 examples/encode.py --serial ZTEXXXXXXXXXXXX --signature 'ZXHN H298A V1.0' config.txt config.test`

(usando el numero de serie real)

y lo enviamos al router en la sección `Management & diagnosis`, `System management`, `User configuration management`.

si todo va bien el router rearrancará y podremos acceder por telnet con el usuario y password que acabamos de ajustar.

[Continuar](obtener-db_user_cfg.md)

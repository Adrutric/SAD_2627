# Parte A · Cortafuegos del propio equipo (cadena input)

## A.1 Tabla de reglas (antes de escribir comandos)
Completa la tabla con lo que debe permitirse hacia dmz-vpn. Ya tienes las dos primeras:
Política drop
| # | Origen | Protocolo / puerto | Acción | Motivo |
| --- | --- | --- | --- | --- |
| 1 | cualquiera (conexiones ya aceptadas) | estado established,related | accept | Que vuelvan las respuestas |
| 2 |	interfaz de gestión enp0s3(La NAT) | cualquiera | accept | Para no quedarnos sin acceso |
| 3 | cliente (203.0.113.50) | tcp/22 | accept | el cliente tiene que poder administrar  |			
| 4 | ping (echo-request) | cualquiera | accept | por que quieren poder hacer ping  |			
| 5 | OpenVPN (1194/udp) | udp/1194 | accept | Para que siga funcionando OpenVPN |	


Debe incluir: SSH solo desde el cliente (203.0.113.50), ping (echo-request) y el puerto de OpenVPN (1194/udp) para no romper la Práctica 2. Todo lo demás se descarta (política drop).

## A.2 Escribirlas
Primero la politica ACCEPT para no quedarse fuera 
```
sudo nft flush ruleset
sudo nft add table inet practica
sudo nft add chain inet practica input '{ type filter hook input priority 0 ; policy accept ; }'

Añade las reglas de tu tabla con sudo nft add rule inet practica input .... Ejemplo de la regla 1:

sudo nft add rule inet practica input ct state established,related accept

```
Aquí hay que escribir el resto de regalas que aplicamos de la tabla de A.1

sudo nft add rule inet practica input ct state established,related accept
sudo nft add rule inet practica input iifname "enp0s3" accept
sudo nft add rule inet practica input ip saddr 203.0.113.50 tcp dport 22 accept
sudo nft add rule inet practica input icmp type echo-requiest accept
sudo nft add rule inet practica input udp dport 1194 accept

AL FINAL:
```
sudo nft add chain inet practica input '{ policy drop ; }'
sudo nft -a list ruleset
```

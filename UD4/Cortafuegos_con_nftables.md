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
sudo nft add rule inet practica input icmp type echo-request accept
sudo nft add rule inet practica input udp dport 1194 accept

AL FINAL:
```
sudo nft add chain inet practica input '{ policy drop ; }'
sudo nft -a list ruleset
```
¿qué habría pasado si hubieras puesto policy drop antes de la regla 2?
que no hubiera perdido el acceso y tendría que acceder de manera manual con la consola directamente sobre la maquina para establecer las reglas del firewall 

## A.3 Comprobar desde cliente

Pruebas desde el cliente
```
ping -c 2 203.0.113.10
nmap -Pn -p 22,80,1194 203.0.113.10
ssh <usuario>@203.0.113.10
```

| Prueba | Resultado esperado | Resultado obtenido |
| --- | --- | --- |
| ping | todos los paquetes llegan y son respondidos | <img width="627" height="182" alt="image" src="https://github.com/user-attachments/assets/73ae980a-4a62-43db-a83d-76802af903f5" />  |
| ssh (22) | funciona y te puedes conectar desde el cliente | <img width="670" height="152" alt="image" src="https://github.com/user-attachments/assets/51178c3a-036b-4bbe-b156-65abd898b54f" /> |
| puerto 80	 | aparece pero esta filtrado y no deja por que no hay nada especificado | <img width="638" height="217" alt="image" src="https://github.com/user-attachments/assets/e4ba24e6-7362-4a20-af93-62c9be2fb03a" /> |

# Parte B · Cortafuegos de paso (cadena forward)

## B.1 Listado de reglas

Se te entrega este listado. Escribe la tabla de reglas equivalente antes de ejecutar nada:

Se aceptan las respuestas de conexiones ya aceptadas.
cliente puede abrir conexiones a srv-hmi solo al puerto 8080/tcp.
cliente puede hacer ping a srv-hmi.
Todo lo demás entre EXT y LAN se descarta.

## B.2 Escribirlas


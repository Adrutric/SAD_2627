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

<img width="564" height="173" alt="image" src="https://github.com/user-attachments/assets/53501220-63ee-403a-b56a-6174116e228d" />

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

| # | Origen | Protocolo / puerto | Acción | Motivo |
| --- | --- | --- | --- | --- |
| 1 | cualquiera (conexiones ya aceptadas) | estado established,related | accept | Que vuelvan las respuestas |
| 2 |	cliente al puerto 8080 | tcp:8080 | accept | Solo el cliente puede acceder al puerto de la web |
| 3 | ping (echo-request) | cliente | accept | Solo el cliente puede hacer ping al servidor hmi  |				
| 4 | descartar el resto | política | drop | todo lo demás se descarta  |	

## B.2 Escribirlas

sudo nft add chain inet practica forward '{ type filter hook forward priority 0 ; policy accept ; }'

sudo nft add rule inet practica forward ct state established,related accept

sudo nft add rule inet practica forward ip saddr 203.0.113.50 tcp dport 8080 accept

sudo nft add rule inet practica forward ip saddr 203.0.113.50 icmp type echo-request accept

sudo nft add chain inet practica forward '{ policy drop ; }'

sudo nft -a list ruleset

Añade tus reglas (de nuevo la política va al final: sudo nft add chain inet practica forward '{ policy drop ; }'). Después, desde cliente:

curl -m 5 http://10.0.20.20:8080/

<img width="606" height="202" alt="image" src="https://github.com/user-attachments/assets/7df2162a-6a18-4769-a5b5-7863af39f7ed" />

ping -c 2 10.0.20.20

<img width="642" height="179" alt="image" src="https://github.com/user-attachments/assets/906f44c7-1c75-4f11-a3aa-6ec2605a9f2a" />

nmap -Pn -p 22,8080 10.0.20.20

<img width="633" height="225" alt="image" src="https://github.com/user-attachments/assets/a6259f2f-e72e-41ad-b8f6-f44d25b187b9" />

Todo debe comportarse según el listado. Pega la salida de nft -a list chain inet practica forward.

<img width="651" height="164" alt="image" src="https://github.com/user-attachments/assets/c697c73d-c850-4711-9a04-8878aade00ef" />

## B.3 Qué pasa si falta la regla de estado

En srv-hmi, deja tcpdump escuchando:
sudo tcpdump -ni any tcp port 8080

<img width="788" height="63" alt="image" src="https://github.com/user-attachments/assets/d39456b1-f9cd-428f-b81a-b106b27211b9" />

En dmz-vpn, borra solo la regla 1 (las respuestas). Para ello necesitas su handle:

sudo nft -a list chain inet practica forward

sudo nft delete rule inet practica forward handle <número>

<img width="651" height="179" alt="image" src="https://github.com/user-attachments/assets/ce9a9b3f-7d65-481a-94d0-477181a6384d" />

En cliente: curl -m 5 http://10.0.20.20:8080/

<img width="611" height="78" alt="image" src="https://github.com/user-attachments/assets/126a9df9-5651-485e-a952-e991b3258c8e" />

Responde: 
¿qué ve el cliente?
Que se termina el tiempo de espera 

¿Qué ves en tcpdump?
que si que llega la petición y intenta contestar

¿Llega el SYN a srv-hmi?
Sí

¿Qué hace srv-hmi y por qué no llega la respuesta? Pega la captura.

Por que al eliminar la regla que permite que hayan renvíos al llegar la respuesta al firewal y no cumplir ninguna norma se descarta la respuesta del servidor al cliente

<img width="948" height="315" alt="image" src="https://github.com/user-attachments/assets/c2558310-028c-4060-8d00-8b1d82a90a91" />

Vuelve a insertar la regla al principio de la cadena (nft insert rule ...) y comprueba que vuelve a funcionar.

<img width="873" height="169" alt="image" src="https://github.com/user-attachments/assets/dae3f625-f19f-4488-994d-2d042af20087" />

<img width="666" height="182" alt="image" src="https://github.com/user-attachments/assets/b7d90933-4b28-4b47-b7d0-b6efabbfee1a" />

## B.4 DROP frente a REJECT

Añade al final de forward una regla de prueba para el puerto 22 de srv-hmi y comprueba desde cliente. Hazlo tres veces, cambiando la acción (drop, reject, reject with tcp reset). Borra la regla anterior entre prueba y prueba.

sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 drop

sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 reject

sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 reject with tcp reset

Mide el tiempo con time.
| Acción | curl: ¿cuánto tarda? ¿qué error? | nmap: estado del puerto |
| --- | --- | --- |
| drop | curl: (28) Connection timed out after 5003 milliseconds | <img width="631" height="197" alt="image" src="https://github.com/user-attachments/assets/013e9b79-39e9-41c9-991f-7d89b8ac7f60" />  |
| reject | curl: (7) Failed to connect to 10.0.20.20 port 22 after 3 ms: Could not connect to server | <img width="636" height="201" alt="image" src="https://github.com/user-attachments/assets/95481437-f52f-4f6e-9107-d0e9aece215c" /> |
| reject with tcp reset | curl: (7) Failed to connect to 10.0.20.20 port 22 after 1 ms: Could not connect to server | <img width="636" height="205" alt="image" src="https://github.com/user-attachments/assets/14b56194-45ac-4be1-9703-fb900bf47b8a" />  |

Responde: ¿cuál de las tres elegirías hacia Internet? 
Para internete elejiria el drop para que el fallo fuera por Timeout y asi que no se sepa si hay algo escuchando 

¿Y hacia los usuarios de la LAN? Razónalo.
Y en la LAN reject with tcp reset por que el rechazo es al instante 

## B.5 Contadores y registro

Añade al final de forward (antes de que la política descarte) una regla que cuente y registre lo descartado, con límite:

<img width="941" height="197" alt="image" src="https://github.com/user-attachments/assets/926fd613-5edb-4d62-8238-69df1eff0a00" />

Haz un nmap -Pn -p 20-30 10.0.20.20 desde cliente y revisa:

<img width="643" height="385" alt="image" src="https://github.com/user-attachments/assets/dceae872-b8e2-4421-b4f7-5cf977526ac2" />

sudo journalctl -k | grep FW-DROP

<img width="1278" height="202" alt="image" src="https://github.com/user-attachments/assets/bb83d890-4d47-40d2-abd3-4c7d2ed4996f" />

sudo nft list chain inet practica forward

<img width="956" height="181" alt="image" src="https://github.com/user-attachments/assets/e43d28ce-9277-48fc-8380-cdad7d595e26" />

Pega una línea del registro y explica qué es cada campo (IN, OUT, SRC, DST, PROTO, DPT). Indica qué cuenta el counter.

dic 15 00:22:00 dmz-vpn kernel: FW-DROP-FWD: IN=enp0s9 OUT=enp0s8 MAC=08:00:27:c0:11:64:08:00:27:7c:cb:ef:08:00 SRC=203.0.113.50 DST=10.0.20.20 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=20470 DF PROTO=TCP SPT=50346 DPT=23 WINDOW=64240 RES=0x00 SYN URGP=0

in es la interfaz de entrada, este caso la enp0s9

out es la interfaz de salida, en este caso la enp0s8

src es la ip de origen, este caso la 203.0.113.50

dst es la de destino, este caso la 10.0.20.20

proto es el protocolo de transporte que usa este caso tcp

dpt es el puerto de destino al que intenta conectarse este caso el 23

counter cuento los paquetes a los que se les aplicas la regla 

# Parte C · Fichero y persistencia

Todo lo hecho en terminal se pierde al reiniciar. Pásalo a un fichero.

Genera un fichero con tus reglas finales en dmz-vpn, ~/practica4.nft, con esta estructura (completa lo que falta con tu tabla A + B):

<img width="792" height="414" alt="image" src="https://github.com/user-attachments/assets/64dce2e1-bf70-458d-8e0e-e157384e99f3" />


Comprueba la sintaxis sin aplicar: sudo nft -c -f ~/practica4.nft

<img width="388" height="74" alt="image" src="https://github.com/user-attachments/assets/cb4c8b42-7378-43c5-82b2-8f3654a4cddc" />

Introduce un error a propósito (una palabra mal escrita), vuelve a comprobar y pega el mensaje. Corrígelo.

<img width="590" height="114" alt="image" src="https://github.com/user-attachments/assets/25bc0e94-d7a7-4673-a59f-d701bd927608" />

<img width="376" height="64" alt="image" src="https://github.com/user-attachments/assets/8c29545b-dd37-4c07-bb45-4d928f2bd5ec" />

Cárgalo: sudo nft -f ~/practica4.nft y repite una prueba de la parte A y otra de la B.

<img width="393" height="70" alt="image" src="https://github.com/user-attachments/assets/ab6a73ba-fbb8-40fd-9ffd-c34a08445156" />

Parte A

<img width="678" height="533" alt="image" src="https://github.com/user-attachments/assets/1df30314-24b2-45d5-be17-51a836376409" />

----

Parte B

<img width="759" height="501" alt="image" src="https://github.com/user-attachments/assets/8edeb6a4-e8d5-4634-9d56-8d769ed5c7da" />

<img width="660" height="416" alt="image" src="https://github.com/user-attachments/assets/7e4e8811-1ae1-43d1-aa36-7bd725843110" />

----

Responde: ¿qué ventaja tiene cargar el fichero entero frente a ir añadiendo reglas una a una?
Que el fichero hace que se queden guardadas aunque se apague o reinicie el equipo y de una en una se borran al apagar o reiniciar 

# Parte D · Caza de errores

Un compañero ha escrito este fichero para que cliente pueda entrar por SSH a dmz-vpn (22/tcp), hacer ping y abrir la web de srv-hmi (8080/tcp). No funciona. Guárdalo como ~/roto.nft y cárgalo (ajusta los nombres de interfaz):

#!/usr/sbin/nft -f
flush ruleset

define EXT     = "enp0s8"
define LAN     = "enp0s9"
define CLIENTE = 203.0.113.50
define HMI     = 10.0.20.20

table inet practica {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iifname $LAN tcp dport 22 counter accept
    iifname $EXT icmp type echo-request counter accept
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
    ip saddr 203.0.113.0/24 counter drop
    ip saddr $CLIENTE ip daddr $HMI tcp dport 8080 counter accept
  }
}

Carga el fichero y anota los síntomas desde cliente: ping, ssh/nmap al 22 y web al 8080.

<img width="382" height="101" alt="image" src="https://github.com/user-attachments/assets/4f8df235-5858-494a-ab77-9059c613a7c9" />

<img width="691" height="130" alt="image" src="https://github.com/user-attachments/assets/75ea79c7-ed3c-49ef-abb7-6ed2555d6bbe" />

<img width="644" height="207" alt="image" src="https://github.com/user-attachments/assets/7981f7c6-7b24-4b3d-b35f-ed7eadd04ab5" />

<img width="676" height="231" alt="image" src="https://github.com/user-attachments/assets/3729d3a9-2fda-4d56-89cc-147265fce81a" />

Usa sudo nft list ruleset (con los contadores) y tcpdump en srv-hmi para localizar cada error. Hay más de uno, y alguno solo se ve después de arreglar el anterior.

<img width="878" height="268" alt="image" src="https://github.com/user-attachments/assets/0bc1e89f-c257-4c44-b4fe-2a8bd55527ed" />

ping ah dmz falla por que tiene configurado para que escuche solo por la interna y por eso falla con el cliente

<img width="653" height="126" alt="image" src="https://github.com/user-attachments/assets/9340a27f-5f82-44cf-b828-2a819599cc87" />

Pero el ssh funciona por que si que esta escuchando por la interfaz externa que es la que llega del cliente

<img width="683" height="170" alt="image" src="https://github.com/user-attachments/assets/4e27c23a-f72d-4b55-91e0-b08996d20811" />

En srv-hmi

El curl no llega 

<img width="631" height="64" alt="image" src="https://github.com/user-attachments/assets/93f687b2-374d-473f-a2f7-06d94bce1fbc" />

el ping tampoco va 

<img width="702" height="163" alt="image" src="https://github.com/user-attachments/assets/0a912f3b-b94f-4345-b63c-9f717eb5a316" />

ssh tampoco funciona 

<img width="613" height="88" alt="image" src="https://github.com/user-attachments/assets/44643bc9-9345-4773-a698-dbe9bd303c63" />


Corrige uno por uno, probando tras cada cambio.

#!/usr/sbin/nft -f

flush ruleset

define EXT     = "enp0s9"

define LAN     = "enp0s8"

define CLIENTE = 203.0.113.50

define HMI     = 10.0.20.20

table inet practica {

  chain input {
  
    type filter hook input priority 0; policy drop;
    
    ct state established,related accept
    
    iifname $LAN tcp dport 22 counter accept
    
    iifname $EXT tcp dport 22 counter accept
    
    iifname $LAN icmp type echo-request counter accept
    
    iifname $EXT icmp type echo-request counter accept
    
  }

  chain forward {
  
    type filter hook forward priority 0; policy drop;
    
    ct state established,related accept
    
    ip saddr $CLIENTE ip daddr $HMI tcp dport 8080 counter accept
    
    ip saddr 203.0.113.0/24 counter drop
    
  }
}

En tu documento, para cada error: síntoma, cómo lo descubriste (qué comando), causa y arreglo.

define EXT     = "enp0s9"

define LAN     = "enp0s8"

estaban invertidas, al revisar la configuración de las maquinas e di cuenta, esto causa que no se aplique las restricciones a quien toca
----

  iifname $LAN tcp dport 22 counter accept
  
  iifname $EXT tcp dport 22 counter accept
  
  iifname $LAN icmp type echo-request counter accept
  
  iifname $EXT icmp type echo-request counter accept

  no se especifica como que se quiere hacer, si se puede administrar desde fuera y desde dentro y si se quiere que conteste al ping desde fuera y dentro, lo descubri con ping y al conectarme por ssh, esto hacia confuso lo que busca permitir y negar

  ----

  type filter hook forward priority 0; policy drop;
    
  ct state established,related accept
    
  ip saddr $CLIENTE ip daddr $HMI tcp dport 8080 counter accept
    
  ip saddr 203.0.113.0/24 counter drop

  El orden es importante porque estabas negando antes de permitir y por eso el curl no funcionaba 
  

Al terminar, restaura el estado de la Práctica 2: sudo nft -f ~/ruleset-p2.nft y comprueba que la VPN vuelve a funcionar.

<img width="846" height="386" alt="image" src="https://github.com/user-attachments/assets/31f0e84d-561e-41c5-9d42-3c6adc4efeaa" />


# Preguntas de reflexión

- ¿Por qué las reglas que protegen a srv-hmi van en forward y no en input?
por que las del input son las que afectan directamente a la maquina que hace de firewall mientras que las forward son las que afectan a los otros 

- ¿Qué significa que "el primer veredicto gana"? Pon un ejemplo de tu práctica.
Que la primera que se cumpla es la que aplica, por ejemplo en el error de ejercicio anterior se aplicaba antes del drop de el rango de ip donde estaba el cliente que debía poder acceder a la web, y como se aplicaba antes nunca iba a poder llegar a la web

- En B.3 el fallo se ve en el servidor y no en el cliente. ¿Qué herramienta usaste para verlo y por qué es importante saber dónde mirar?
journalctl por que muestra los registros y marca el error

- ¿Qué diferencia hay entre nmap mostrando filtered y closed?
filterd es que el firewall corto la petición mientras que closed es que esta cerrado o no hay nada detrás 
  
- ¿Qué información le das a un atacante en cada caso?
con el filterd que hay algo pero que el cortafuegos lo portege y con close no sabe si es que esta desactivado o que no hay nada ahi

- Si mañana añades un servicio nuevo en srv-hmi, ¿qué tendrías que tocar en el cortafuegos? ¿Y si lo olvidas?
añadir una nueva regla al archivo .nft para que el cortafuego aplique las reglas que se designen a ese servicio, si lo olvidas tienes una posible entrada para un atacante ya que no hay nada que limite ese puerto

- ¿Por qué se comprueba un fichero con nft -c antes de cargarlo?
para comprobar si la sintaxis de las reglas esta bien o falla algo 

# Práctica 2 (v2) · Pasarela de acceso con OpenVPN y Easy-RSA

## Qué vas a construir

```mermaid
flowchart LR
    C["Cliente Torrent-Auditor - 203.0.113.50"]
    G["dmz-vpn - 203.0.113.10 / 10.0.20.1 - tunel 10.8.0.1"]
    H["srv-hmi - 10.0.20.20"]
    A["srv-ca - 10.0.20.30"]

    C -->|net-externa UDP 1194| G
    G -->|net-lan| H
    G -->|net-lan| A
```

| Máquina |	Red net-externa | Red net-lan | Para qué sirve |
| --- | --- | --- | --- |
| srv-ca | 	|	10.0.20.30	| La CA de la VPN (Easy-RSA). Firma certificados y se apaga |
| dmz-vpn	| 203.0.113.10 | 10.0.20.1	| Pasarela OpenVPN y filtro entre las dos redes |
| srv-hmi | | 10.0.20.20	| El servicio que se quiere proteger (el de la Fase 0) |
| Cliente | 203.0.113.50 |	| El equipo del técnico externo | 

Red del túnel VPN: 10.8.0.0/24.

Regla de oro: ca.key no sale nunca de srv-ca, y ninguna clave privada sale de la máquina donde se generó.


### Antes de empezar
[ ] Las máquinas srv-ca, dmz-vpn y el cliente tienen salida a Internet por el adaptador de gestión, para instalar easy-rsa y openvpn (Parte 1).

[ ] Tienes una VM dmz-vpn (Ubuntu Server o Debian mínimo) y una VM cliente (puede ser Torrent-Auditor).

[ ] Todas las VM tienen la hora correcta. Un certificado «todavía no válido» por un reloj desfasado es el fallo más típico de esta práctica. Compruébalo con date en cada una.


Parte 0 · La red del laboratorio
0.1 Adaptadores en VirtualBox

Cada VM conserva el adaptador que ya usabas (NAT o solo anfitrión). Lo llamamos gestión: sirve para instalar paquetes y pasar ficheros. Añade estos adaptadores de tipo Red interna:

| VM	| Adaptador de red interna |
| --- | --- |
| dmz-vpn	| Uno en net-externa y otro en net-lan |
| srv-hmi	| Uno en net-lan |
| srv-ca	| Uno en net-lan |
| Cliente	| Uno en net-externa |

Los nombres de interfaz (enp0s3, enp0s8…) cambian de una máquina a otra. Averigua los tuyos con:

ip -br a

### 0.2 Direcciones IP
En cada máquina, pon la IP de la tabla en el adaptador que corresponda (sustituye IFACE por el nombre de tu interfaz):

sudo ip addr add 203.0.113.10/24 dev IFACE    # dmz-vpn, interfaz de net-externa

sudo ip addr add 10.0.20.1/24 dev IFACE       # dmz-vpn, interfaz de net-lan

sudo ip addr add 10.0.20.20/24 dev IFACE      # srv-hmi

sudo ip addr add 10.0.20.30/24 dev IFACE      # srv-ca

sudo ip addr add 203.0.113.50/24 dev IFACE    # cliente

sudo ip link set IFACE up

Estas direcciones se pierden al reiniciar. Para que persistan, añádelas a la configuración de red de tu distribución (netplan o /etc/network/interfaces).

Comprueba la conectividad dentro de cada red:

ping -c 2 203.0.113.10    # desde el cliente

ping -c 2 10.0.20.20      # desde dmz-vpn

### 0.3 Ruta de retorno en srv-hmi

Para que srv-hmi sepa cómo contestar a los clientes de la VPN, dile que la red 10.8.0.0/24 está detrás de la pasarela:

sudo ip route add 10.8.0.0/24 via 10.0.20.1

### 0.4 Antes de montar nada: sin VPN no se llega

Desconecta los adaptadores de gestión de todas las máquinas (en VirtualBox, desmarca «Cable conectado»). Si no lo haces, el cliente podría llegar al HMI por esa vía y la prueba no valdría.

Volverás a conectarlos solo para instalar paquetes y copiar ficheros (Partes 1, 2, 4 y 6.3). Antes de la Parte 5, déjalos desconectados otra vez.

Desde el cliente:

ping -c 2 10.0.20.20

- Entrega 0. Captura del ping fallando (sin ruta o sin respuesta) y de ip -br a en el cliente.

<img width="681" height="201" alt="image" src="https://github.com/user-attachments/assets/dd458164-2cd6-44a7-bc0e-134b0cf2107f" />

## Parte 1 · Montar la CA con Easy-RSA y emitir los certificados

```mermaid
flowchart LR
    G["dmz-vpn<br/>gen-req<br/>(clave + vpn-gw.req)"] -- "vpn-gw.req" --> CA["srv-ca<br/>import-req<br/>sign-req"]
    T["Cliente<br/>gen-req<br/>(clave + tecnico01.req)"] -- "tecnico01.req" --> CA
    CA -- "vpn-gw.crt<br/>ca.crt<br/>crl.pem" --> G
    CA -- "tecnico01.crt<br/>ca.crt" --> T
```

En la UD3 montaste una CA a mano con openssl. Easy-RSA es un conjunto de scripts del propio proyecto OpenVPN que automatiza esos mismos comandos: tú indicas qué quieres (build-ca, gen-req, sign-req…) y él lanza por debajo los openssl necesarios, en la estructura de carpetas correcta y llevando el registro de todo lo emitido. Es la herramienta habitual para montar la PKI de una VPN.

### Qué hace Easy-RSA por debajo

Nada de lo que hace es nuevo para ti. Esta tabla relaciona cada orden con lo que hacías en la UD3:

(a) Salida de openssl verify y de -ext extendedKeyUsage para los dos certificados;

<img width="721" height="186" alt="image" src="https://github.com/user-attachments/assets/18d9e104-b70b-442d-967b-b08cf310f23a" />

 (b) el contenido de pki/index.txt; 

<img width="833" height="69" alt="image" src="https://github.com/user-attachments/assets/aefe4b1a-543d-4c3c-8ce7-0e7914f1c6d3" />

(c) en dos líneas, qué diferencias hay entre x509-types/server y x509-types/client y por qué importan.
 
### Parte 2 · La pasarela dmz-vpn

 <img width="701" height="448" alt="image" src="https://github.com/user-attachments/assets/7ec280c9-99e9-42bb-bcb8-c1d41491157b" />


### Parte 3 · Cortafuegos mínimo en la pasarela

 <img width="811" height="388" alt="image" src="https://github.com/user-attachments/assets/b94d4b42-7585-4679-85fc-fb93a4a0d36b" />


### Parte 4 · El cliente

Entrega 4. Captura de Initialization Sequence Completed, de ip route (con la ruta a 10.0.20.0/24 por tun0) y del acceso por SSH al HMI.

<img width="696" height="117" alt="image" src="https://github.com/user-attachments/assets/1b0cba7a-c782-4eae-8bb1-76c2d149c422" />

<img width="706" height="201" alt="image" src="https://github.com/user-attachments/assets/0a60d4ec-8c19-4f82-849c-527b299e0d97" />

<img width="688" height="136" alt="image" src="https://github.com/user-attachments/assets/afa16d3c-fd2c-4af9-9d14-7b92b9c092c4" />

Entrega 5. Salida de las pruebas anteriores y una frase que explique por qué el cliente llega al HMI pero no a srv-ca.

<img width="701" height="379" alt="image" src="https://github.com/user-attachments/assets/bc01857c-bac4-4cc1-b94b-e34720c2a9fc" />

Entrega 6. Las dos capturas y una explicación de la diferencia (confidencialidad).

<img width="645" height="149" alt="image" src="https://github.com/user-attachments/assets/3998a719-bcd2-4e08-8911-1a58dab4cd44" />

<img width="690" height="208" alt="image" src="https://github.com/user-attachments/assets/f5e4f121-bc4c-43e7-b916-552b14aad357" />

Entrega 7. Salida de verify, de pki/index.txt, el intento de reconexión fallido y la línea del registro.

<img width="833" height="93" alt="image" src="https://github.com/user-attachments/assets/a0ca0bfb-54a3-4763-b07f-f343a7d0227a" />

<img width="1285" height="119" alt="image" src="https://github.com/user-attachments/assets/704aeebf-5ddc-411d-a0c9-f64b71cd4790" />

<img width="1122" height="392" alt="image" src="https://github.com/user-attachments/assets/d3fe5f7e-23d9-41c9-9d4e-2dc64103f372" />

<img width="1300" height="125" alt="image" src="https://github.com/user-attachments/assets/3fb5f6fb-8196-4e34-91a1-ef28254d5157" />


Un atacante roba tecnico01.key. ¿Qué puede hacer y qué le falta para entrar?

¿Por qué ca.key no sale nunca de srv-ca? ¿Qué podría hacer alguien que la robara?

¿Qué ocurre si la CRL caduca y nadie la renueva?

La ruta del túnel anunciaba toda la LAN. ¿Por qué eso no era un problema? ¿Qué lo habría convertido en uno?

Si cae la propia pasarela, ¿qué consigue el atacante y qué lo frena? Relaciona la respuesta con la DMZ y con los flujos que definiste en la Práctica 1.

Si firmaras el certificado del técnico con sign-req server en lugar de sign-req client, ¿qué podría hacer ese técnico que ahora no puede? ¿Qué mecanismo de OpenVPN lo impediría?




# Práctica 3 · Autenticación centralizada con RADIUS en la pasarela

```mermaid
sequenceDiagram
    participant T as Técnico (cliente VPN)
    participant G as dmz-vpn (OpenVPN + cliente RADIUS)
    participant R as srv-radius (FreeRADIUS)
    T->>G: 1. Handshake TLS con certificado
    G->>G: 2. Comprueba CA, EKU y CRL
    T->>G: 3. Usuario y contraseña (dentro del canal TLS)
    G->>R: 4. Access-Request (UDP 1812)
    R->>R: 5. ¿Existe el usuario? ¿Coincide la contraseña?
    R->>G: 6. Access-Accept o Access-Reject
    G->>T: 7. Túnel establecido, o AUTH_FAILED
    G->>R: 8. Accounting: inicio y fin de sesión (UDP 1813)
```

## Parte 1 · El servidor srv-radius

### 1.1 Direccionamiento

Configura el adaptador de net-lan con 10.0.20.40/24, como hiciste en el apartado 0.2 de la Práctica 2. Comprueba que srv-radius ve a la pasarela:

ip -br a
ping -c2 10.0.20.1

### 1.2 Instalar FreeRADIUS y conocer sus ficheros

sudo apt update
sudo apt install -y freeradius freeradius-utils
sudo systemctl stop freeradius

Trampa clásica. En la carpeta hay también un fichero llamado users. FreeRADIUS 3 no lo lee (queda de versiones antiguas). Los usuarios van en mods-config/files/authorize. Si pones ahí el usuario y no en users, funciona; si lo pones en users, el servidor  esponde Access-Reject y no te dice por qué.

### 1.3 Declarar dmz-vpn como cliente RADIUS

Genera un secreto aleatorio largo. No lo inventes tú: tiene que ser imposible de adivinar.

openssl rand -base64 24
Anótalo en un sitio fuera de tu repositorio: lo necesitarás en srv-radius y en dmz-vpn. Añade al final de /etc/freeradius/3.0/clients.conf:

client dmz-vpn {
    ipaddr    = 10.0.20.1
    secret    = EL_SECRETO_QUE_HAS_GENERADO
    shortname = dmz-vpn
}

| Línea | Qué hace|
| --- | --- |
| client dmz-vpn { … } | Da de alta a un cliente RADIUS. El nombre es solo una etiqueta |
| ipaddr = 10.0.20.1 | Solo acepta peticiones que vengan de esa IP. Cualquier otro origen se ignora aunque conozca el secreto
| secret | La clave compartida entre las dos máquinas. Sirve para comprobar que la petición viene de quien dice y para ocultar la contraseña del usuario dentro del paquete
| shortname | Nombre corto que verás en los registros

Hay otra entrada, client localhost, que usaremos para probar desde la propia máquina. Trae el secreto testing123, que es público (viene en la documentación). Cámbialo por otro secreto aleatorio distinto del anterior:

sudo nano /etc/freeradius/3.0/clients.conf    # busca "client localhost" y edita su secret

### 1.4 Dar de alta usuarios

Edita /etc/freeradius/3.0/mods-config/files/authorize y añade al principio, antes de cualquier otra línea:

tecnico01   Cleartext-Password := "CONTRASEÑA_DE_TECNICO01"
tecnico02   Cleartext-Password := "CONTRASEÑA_DE_TECNICO02"

Cada línea es: nombre de usuario, y a continuación el dato contra el que se comparará lo que envíe el usuario. Cleartext-Password := "…" significa «la contraseña es esta, guardada en texto plano». Elige contraseñas que cumplan la política

### 1.5 Probar el servidor antes de conectar nada

Primero se prueba cada pieza por separado. Abre dos terminales en srv-radius.

Terminal 1: arranca el servidor en primer plano y modo depuración, y espera a ver Ready to process requests.

sudo freeradius -X

Terminal 2: haz una petición como si fueras un NAS. La sintaxis de radtest es radtest USUARIO CONTRASEÑA SERVIDOR PUERTO SECRETO:

radtest tecnico01 'CONTRASEÑA_DE_TECNICO01' 127.0.0.1 0 SECRETO_DE_LOCALHOST
Haz tres pruebas y observa las dos terminales:


- Entrega 1. Captura de radtest con Access-Accept y otra con Access-Reject, y la línea del registro que explica el rechazo. Tapa la contraseña en la salida de depuración.

<img width="740" height="195" alt="image" src="https://github.com/user-attachments/assets/eccc819f-9c43-4ca4-ac60-165033501cfe" />


<img width="791" height="216" alt="image" src="https://github.com/user-attachments/assets/e941c1d4-f34d-48d5-9c86-33cc6aaafb83" />

<img width="759" height="399" alt="image" src="https://github.com/user-attachments/assets/38eff28b-d5a9-443d-ba9a-f234f2779f0a" />


## Parte 2 · Conectar la pasarela con RADIUS

- Entrega 2. server.conf y radiusplugin.cnf de dmz-vpn, con el secreto sustituido por ********, y la captura del journalctl con el plugin cargado.

<img width="649" height="401" alt="image" src="https://github.com/user-attachments/assets/6a348713-38b2-4ef7-9a2f-1d79de1c3d1a" />

<img width="434" height="331" alt="image" src="https://github.com/user-attachments/assets/5bd76f58-bcb6-4669-8a4f-9d534866111a" />

<img width="1265" height="383" alt="image" src="https://github.com/user-attachments/assets/cf6e5a6d-bcc9-4884-853c-5e02b909445b" />


## Parte 3 · Conectar y comprobar

- Entrega 3. Una captura de las tres ventanas que muestre la misma conexión vista desde los tres extremos.

<img width="743" height="186" alt="image" src="https://github.com/user-attachments/assets/ad9c6c74-9134-4d01-bbe4-99ba9e666d07" />

<img width="1231" height="217" alt="image" src="https://github.com/user-attachments/assets/59d28e90-3cb9-4fae-bf76-61e6258595d5" />

<img width="1282" height="791" alt="image" src="https://github.com/user-attachments/assets/07df0af1-d298-4301-beee-0dee8383020d" />

- Entrega 4. La tabla rellenada y una captura de la prueba con RADIUS caído.

| Prueba | Qué cambias | Lo que ves en el cliente | Lo que ves en el servidor |
| --- | --- | --- | --- |
| Contraseña mala | Usuario correcto, contraseña incorrecta	| AUTH: Received control message: AUTH_FAILED | Error: RADIUS-PLUGIN: BACKGROUND AUTH: Auth failed!. |
| Usuario inexistente | Un usuario que no está en authorize	| AUTH_FAILED | TLS Auth Error: Auth Username/Password verification failed for peer SENT CONTROL [tecnico03]: 'AUTH_FAILED' |
| Sin contraseña | Quita auth-user-pass de cliente.conf (y devuélvelo después)	| TLS key negotiation failed to occur within 60 seconds y TLS handshake failed | Auth Username/Password was not provided by peer |
| RADIUS caído | sudo systemctl stop freeradius en srv-radius, y conecta con todo correcto | AUTH_FAILED | Got no response from radius server |

<img width="1021" height="427" alt="image" src="https://github.com/user-attachments/assets/ff7da06f-a4f0-47d3-b42e-0511b0173bef" />

- Entrega 5. Anota qué ocurre y qué nombre aparece en el registro de OpenVPN de dmz-vpn para esa conexión. ¿Es un fallo de la configuración o es el comportamiento esperado? ¿Qué problema de seguridad crea?

TLS: Username/Password authentication succeeded for username 'tecnico02', es el comportamiento esperado porque radius no revisa el certificado, comprueba que el usuario y la contraseña que pones sea la correcta, esto genera un problema de seguridad por que cualquier persona con un certificado valido y que conozca un usuario y contraseña de cualquier otra persona podra pasar la autenticacion de radius aunque no sea el certificado de la persona que dice ser

## Parte 4 · Accounting: el registro de quién entró y cuándo

- Entrega 6. Extracto del fichero detail con un Start y un Stop, y una frase sobre su utilidad en un análisis forense (recuerda las fases de la UD1).

<img width="555" height="511" alt="image" src="https://github.com/user-attachments/assets/04560bfa-6cfb-4011-976e-12c7f2a26513" />

Esto permite ver quien se conecta, a que hora se conecta, a que se conecta y desde donde se conecta

## Parte 5 · La última prueba: certificado revocado

- Entrega 7. Captura de lo que ves en el cliente y en dmz-vpn, e indica si srv-radius llegó a recibir alguna petición (mira su registro). Explica a qué se debe.

<img width="828" height="527" alt="image" src="https://github.com/user-attachments/assets/feaaedfb-fc02-44dd-a7fc-9b797f4fbd1c" />

<img width="1276" height="321" alt="image" src="https://github.com/user-attachments/assets/930cb061-5d57-447b-8d88-2197337f7079" />

El srv-radius no ha recibido ninguna peticion, y eso es por que el srv-vpn al detectar que el certificado ya no es valido no continua con la petición de verificación para no dar pistas de por que ha fallado 

<img width="673" height="196" alt="image" src="https://github.com/user-attachments/assets/77599b22-1af2-44fd-b9f9-b543b5aec549" />

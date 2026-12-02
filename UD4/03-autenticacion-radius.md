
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

- Entrega 1. Captura de radtest con Access-Accept y otra con Access-Reject, y la línea del registro que explica el rechazo. Tapa la contraseña en la salida de depuración.


## Parte 2 · Conectar la pasarela con RADIUS

- Entrega 2. server.conf y radiusplugin.cnf de dmz-vpn, con el secreto sustituido por ********, y la captura del journalctl con el plugin cargado.

## Parte 3 · Conectar y comprobar

- Entrega 4. La tabla rellenada y una captura de la prueba con RADIUS caído.

- Entrega 5. Anota qué ocurre y qué nombre aparece en el registro de OpenVPN de dmz-vpn para esa conexión. ¿Es un fallo de la configuración o es el comportamiento esperado? ¿Qué problema de seguridad crea?


## Parte 4 · Accounting: el registro de quién entró y cuándo

- Entrega 6. Extracto del fichero detail con un Start y un Stop, y una frase sobre su utilidad en un análisis forense (recuerda las fases de la UD1).

## Parte 5 · La última prueba: certificado revocado

- Entrega 7. Captura de lo que ves en el cliente y en dmz-vpn, e indica si srv-radius llegó a recibir alguna petición (mira su registro). Explica a qué se debe.


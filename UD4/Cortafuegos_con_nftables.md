# Parte A · Cortafuegos del propio equipo (cadena input)

A.1 Tabla de reglas (antes de escribir comandos)
Completa la tabla con lo que debe permitirse hacia dmz-vpn. Ya tienes las dos primeras:

| # | Origen | Protocolo / puerto | Acción | Motivo |
| --- | --- | --- | --- | --- |
| 1 | cualquiera (conexiones ya aceptadas) | estado established,related | accept | Que vuelvan las respuestas |
| 2 |	interfaz de gestión enp0s3 | cualquiera | accept | Para no quedarnos sin acceso |
| 3 | --- | --- | --- | --- |			
| 4 | --- | --- | --- | --- |			
| 5 | --- | --- | --- | --- |	
Debe incluir: SSH solo desde el cliente (203.0.113.50), ping (echo-request) y el puerto de OpenVPN (1194/udp) para no romper la Práctica 2. Todo lo demás se descarta (política drop).

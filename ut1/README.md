# UT1
En esta carpeta estarán las actividades de la Unidad 1 que consiste en acceso remoto.
## Actividad 1 SSH
1- El ssh se utiliza para configurar de forma remota un servidor 

2- 
-ping -c 3 192.168.88.132
Este comando dice si la maquina se conecta al servidor
-systemctl status ssh / Get-Service sshd
Estos comando nos dan el estado del servicion ssh
-ssh bosco@192.168.88.132 "hostname; uptime; whoami;"
nos conectamos al servidor para que nos de esas respuestas
-ssh-keygen -t ed25519 -C "bosco
Genera el par de claves en el cliente
-ssh-copy-id bosco@192.168.88.132
mete el par de claves en el servidor
-ssh -o PubkeyAuthentication=no bosco@192.168.88.132
debe rechazar la conexion por la configuracion antes dada
-ssh bosco@192.168.88.132
de entrar sin la contraseña 

3- ![imagen del paso 3](ASO/ut1/imagenes/paso3.png)

4- ![imagen del paso 4](ASO/ut1/imagenes/paso4.png)

5- La autenticación por clave elimina por completo los ataques de fuerza bruta y el riesgo de contraseñas débiles o reutilizadas en infraestructuras masivas. Al apoyarse en criptografía asimétrica, evita que las credenciales viajen por la red y simplifica la revocación de accesos individuales. Así, cada servidor permanece blindado sin la vulnerabilidad humana de recordar o compartir contraseñas.
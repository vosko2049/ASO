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

3- ![imagen del paso 3](imagenes/paso3.png)

4- ![imagen del paso 4](imagenes/paso4.png)

5- La autenticación por clave elimina por completo los ataques de fuerza bruta y el riesgo de contraseñas débiles o reutilizadas en infraestructuras masivas. Al apoyarse en criptografía asimétrica, evita que las credenciales viajen por la red y simplifica la revocación de accesos individuales. Así, cada servidor permanece blindado sin la vulnerabilidad humana de recordar o compartir contraseñas.

## Actividad 2 RDP
 1- El Protocolo de Escritorio Remoto (RDP) permite acceder a entornos gráficos a través del puerto 3389, usando autenticación NLA para validar a los usuarios autorizados. A diferencia de SSH —enfocado en la administración ligera por consola—, RDP prioriza la interacción visual de escritorios.
 
 2-
-sudo apt update && sudo apt install cfce4 xfce4-goodies dbus-x11 -y
actualiza los paquetes y despues de eso instala el xfce4

-sudo usermod -aG ssl-cert xrdp
mete en el grupo al xrdp

-echo "xfce4-session" > ~/.xsession && chmod +x ~/.xsession
crea un fichero en xsession y le da permisos de ejecucucion a esa carpeta

-sudo systemctl restart xrdp
reinicia el servicio

-Test-NetConnection 192.168.88.135 -Port 3389
Comprueba la conectividad de Ubuntu por el puerto designado

-Add-LocalGroupMember -SID S-1-5-32-555 -Member bosco
agrega de forma segura un usuario al grupo de escritorios remotos
 3-
![Aqui va de Windows a Ubuntu](imagenes/W-U.png)
![imagen del paso 3](imagenes/U-W.png)
![Visor de eventos](imagenes/Visor.png)
 4-

 5- Usaría RDP cuando necesito una interfaz gráfica para manejar aplicaciones visuales o administrar escritorios de forma intuitiva. En cambio, elegiría SSH para la gestión rápida, segura y automatizada de servidores por consola, ya que apenas consume recursos y minimiza la exposición en red.

 ## Actividad 3
 debido a la falta de tiempo y que las practicas anteriores no han dado el resultado esperado entrego la actividad 3 vacia con solo la teoria
 
 1-En esta práctica se aplica el principio de mínimo privilegio otorgando a cada cuenta y servicio solo los permisos indispensables para reducir el impacto ante posibles intrusiones. Para ello, se restringe el acceso por SSH tanto en Linux como en Windows mediante la directiva AllowGroups, y se limita el escritorio remoto utilizando el grupo tsusers en xRDP y el SID S-1-5-32-555 en Windows. Finalmente, dado que un panel de administración web como Webmin otorga control total y no debe exponerse directamente a la red para evitar ataques, se bloquea su puerto en el cortafuegos y se accede a él mediante un túnel SSH (-L), que cifra y redirige un puerto local del cliente hacia el servicio interno del servidor.
 2-
 3-
 4-
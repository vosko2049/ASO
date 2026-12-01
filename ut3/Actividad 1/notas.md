# Actividad 3

## Tabla de contenido

| Dato | El tuyo |
| :--- |:--- |
| Iniciales (XXX) | BPS |
| Dominio | bps.internal |
| Subred NAT | 192.168.154.0/24 |
| Puerta de enlace | 192.168.154.2 |
| IP del DC | 192.168.154.10 |
| IP del cliente | 192.168.154.20 |

## Comprobaciones ej 3
```
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainMode
DNSRoot      NetBIOSName        DomainMode
-------      -----------        ----------
bps.internal BPS         Windows2025Domain
```
```
Get-ADForest | Select-Object Name, ForestMode
Name                ForestMode
----                ----------
bps.internal Windows2025Forest
```
```
Get-ADDomainController | Select-Object Name, IPv4Address, IsGlobalCatalog
Name         IPv4Address    IsGlobalCatalog
----         -----------    ---------------
SRV-BPS-DC01 192.168.154.10            True
```
```
nslookup -type=SRV _ldap._tcp.dc._msdcs.bps.internal
Servidor:  UnKnown
Address:  ::1

_ldap._tcp.dc._msdcs.bps.internal       SRV service location:
          priority       = 0
          weight         = 100
          port           = 389
          svr hostname   = srv-bps-dc01.bps.internal
srv-bps-dc01.bps.internal       internet address = 192.168.154.10
```
```
net share
Nombre       Recurso                         Descripción

-------------------------------------------------------------------------------
C$           C:\                             Recurso predeterminado
IPC$                                         IPC remota
ADMIN$       C:\WINDOWS                      Admin remota
NETLOGON     C:\WINDOWS\SYSVOL\sysvol\bps.internal\SCRIPTS
                                             Recurso compartido del servidor...
SYSVOL       C:\WINDOWS\SYSVOL\sysvol        Recurso compartido del servidor...
Se ha completado el comando correctamente.

dcdiag /q
 Existen eventos de advertencia o de error en las últimas 24 horas después de compartir
         SYSVOL. Los problemas de replicación de SYSVOL incorrecta pueden ocasionar problemas de la
         directiva de grupo.
         ......................... SRV-BPS-DC01 no superó la prueba DFSREvent
         Evento de error. Id. de evento: 0xC0001B6F
            Hora de creación: 12/01/2026   11:22:04
            Cadena de eventos: El servicio netprofm se cerró con el siguiente error:
         Evento de error. Id. de evento: 0x0000271A
            Hora de creación: 12/01/2026   11:23:04
            Cadena de eventos:
            El servidor {A47979D2-C419-11D9-A5B4-001185AD2B89} no se registró con DCOM dentro del tiempo de espera requerido.
         Evento de error. Id. de evento: 0xC0001B76
            Hora de creación: 12/01/2026   11:24:13
            Cadena de eventos:
            El servicio Extensiones y notificaciones de impresora ha sido marcado como servicio interactivo. Sin embargo, el sistema está configurado para no permitir servicios interactivos. Este servicio puede tener un funcionamiento incorrecto.
         Evento de error. Id. de evento: 0x0000271A
            Hora de creación: 12/01/2026   11:26:51
            Cadena de eventos:
            El servidor {5F7F3F7B-1177-4D4B-B1DB-BC6F671B8F25} no se registró con DCOM dentro del tiempo de espera requerido.
         Evento de error. Id. de evento: 0x0000271A
            Hora de creación: 12/01/2026   11:26:51
            Cadena de eventos:
            El servidor {5F7F3F7B-1177-4D4B-B1DB-BC6F671B8F25} no se registró con DCOM dentro del tiempo de espera requerido.
         Evento de error. Id. de evento: 0x00000704
            Hora de creación: 12/01/2026   11:34:52
            Cadena de eventos:
            La actualización de arranque seguro no pudo actualizar DBX con el error El arranque seguro no está habilitado en esta máquina.. Para más información, consulta https://go.microsoft.com/fwlink/?linkid=2169931
         Evento de error. Id. de evento: 0x00000704
            Hora de creación: 12/01/2026   11:34:52
            Cadena de eventos:
            La actualización de arranque seguro no pudo actualizar SBAT con el error El arranque seguro no está habilitado en esta máquina.. Para más información, consulta https://go.microsoft.com/fwlink/?linkid=2169931
         Evento de error. Id. de evento: 0x00000704
            Hora de creación: 12/01/2026   11:40:15
            Cadena de eventos:
            La actualización de arranque seguro no pudo actualizar DBX con el error El arranque seguro no está habilitado en esta máquina.. Para más información, consulta https://go.microsoft.com/fwlink/?linkid=2169931
         Evento de error. Id. de evento: 0x00000704
            Hora de creación: 12/01/2026   11:40:15
            Cadena de eventos:
            La actualización de arranque seguro no pudo actualizar SBAT con el error El arranque seguro no está habilitado en esta máquina.. Para más información, consulta https://go.microsoft.com/fwlink/?linkid=2169931
         Evento de error. Id. de evento: 0xC0000007
            Hora de creación: 12/01/2026   11:58:03
            Cadena de eventos:
            Error inesperado del Administrador de cuentas de seguridad en una solicitud del KDC. El error está en el campo de datos. El nombre de cuenta era  y el tipo de búsqueda 0x108.
         Evento de error. Id. de evento: 0x00000704
            Hora de creación: 12/01/2026   12:02:24
            Cadena de eventos:
            La actualización de arranque seguro no pudo actualizar DBX con el error El arranque seguro no está habilitado en esta máquina.. Para más información, consulta https://go.microsoft.com/fwlink/?linkid=2169931
         Evento de error. Id. de evento: 0x00000704
            Hora de creación: 12/01/2026   12:02:24
            Cadena de eventos:
            La actualización de arranque seguro no pudo actualizar SBAT con el error El arranque seguro no está habilitado en esta máquina.. Para más información, consulta https://go.microsoft.com/fwlink/?linkid=2169931
         ......................... SRV-BPS-DC01 no superó la prueba SystemLog
```

## Reenviador DNS
```
Add-DnsServerForwarder -IPAddress 192.168.154.2

Get-DnsServerForwarder
UseRootHint        : True
Timeout(s)         : 3
EnableReordering   : True
IPAddress          : 192.168.154.2
ReorderedIPAddress : 192.168.154.2
```
```
Resolve-DnsName www.microsoft.com

Name                           Type   TTL   Section    NameHost
----                           ----   ---   -------    --------
www.microsoft.com              CNAME  566   Answer     www.microsoft.com-c-3.edgekey.net
www.microsoft.com-c-3.edgekey. CNAME  566   Answer     e13678.dscb.akamaiedge.net
net

Name       : e13678.dscb.akamaiedge.net
QueryType  : AAAA
TTL        : 5
Section    : Answer
IP6Address : 2a02:26f0:2380:b90::356e


Name       : e13678.dscb.akamaiedge.net
QueryType  : AAAA
TTL        : 5
Section    : Answer
IP6Address : 2a02:26f0:2380:b97::356e


Name       : e13678.dscb.akamaiedge.net
QueryType  : A
TTL        : 5
Section    : Answer
IP4Address : 2.19.221.196
```

## Comprobaciones ej 5
```
 New-ADUser -Name "Prueba BPS" -SamAccountName "prueba" -AccountPassword (Read-Host -AsSecureString "Contraseña") -Enabled $true
Contraseña: ********* (usuario@1)
```
```
whoami
bps\prueba
```
```
whoami /groups
INFORMACIÓN DE GRUPO
--------------------

Nombre de grupo                                     Tipo           SID          Atributos            
=================================================== ============== ============ ========================================================================
Todos                                               Grupo conocido S-1-1-0      Grupo obligatorio, Habilitado de manera predeterminada, Grupo habilitado
BUILTIN\Usuarios                                    Alias          S-1-5-32-545 Grupo obligatorio, Habilitado de manera predeterminada, Grupo habilitado
NT AUTHORITY\INTERACTIVE                            Grupo conocido S-1-5-4      Grupo obligatorio, Habilitado de manera predeterminada, Grupo habilitado
INICIO DE SESIÓN EN LA CONSOLA                      Grupo conocido S-1-2-1      Grupo obligatorio, Habilitado de manera predeterminada, Grupo habilitado
NT AUTHORITY\Usuarios autentificados                Grupo conocido S-1-5-11     Grupo obligatorio, Habilitado de manera predeterminada, Grupo habilitado
NT AUTHORITY\Esta compañía                          Grupo conocido S-1-5-15     Grupo obligatorio, Habilitado de manera predeterminada, Grupo habilitado
LOCAL                                               Grupo conocido S-1-2-0      Grupo obligatorio, Habilitado de manera predeterminada, Grupo habilitado
Identidad afirmada de la autoridad de autenticación Grupo conocido S-1-18-1     Grupo obligatorio, Habilitado de manera predeterminada, Grupo habilitado
Etiqueta obligatoria\Nivel obligatorio medio        Etiqueta       S-1-16-8192  
```
```
echo $env:LOGONSERVER
\\SRV-BPS-DC01
```
```
nltest /dsgetdc:bps.internal
 DC: \\SRV-BPS-DC01.bps.internal
      Dirección: \\192.168.154.10
     GUID del DOM: 49e706f1-66e3-4425-ac87-1e77a86699b3
     Nombre del DOM: bps.internal
  Nombre del bosque: bps.internal
 Nombre de sitio DC: Default-First-Site-Name
Nuestro nombre de sitio: Default-First-Site-Name
        Marcas: PDC GC DS LDAP KDC TIMESERV GTIMESERV WRITABLE DNS_DC DNS_DOMAIN DNS_FOREST CLOSE_SITE FULL_SECRET WS DS_8 DS_9 DS_10 LISTA DE CLAVES DS_13
El comando se completó correctamente
```
```
Test-ComputerSecureChannel
True
```
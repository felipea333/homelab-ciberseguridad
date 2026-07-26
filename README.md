# 🛡️ Guía paso a paso — Homelab de Ciberseguridad

### De la instalación de Proxmox al estado actual del laboratorio

---

**Stack:** Proxmox VE · OPNsense · Wazuh (SOC) · Active Directory · Cowrie Honeypot · Docker · DVWA · OWASP Juice Shop

## 📑 Índice

- [Introducción](#introducción)
- [Fase 1 — Instalación de Proxmox VE](#fase-1--instalación-de-proxmox-ve)
- [Fase 2 — VM 100: OPNsense (firewall / gateway)](#fase-2--vm-100-opnsense-firewall--gateway)
- [Fase 3 — VM 101: Ubuntu Server + Wazuh (SOC)](#fase-3--vm-101-ubuntu-server--wazuh-soc)
- [Fase 4 — VM 102: Windows Server 2022 (Active Directory)](#fase-4--vm-102-windows-server-2022-active-directory)
- [Fase 5 — VM 103: Windows 10 cliente](#fase-5--vm-103-windows-10-cliente)
- [Fase 6 — Honeypot Cowrie en DigitalOcean](#fase-6--honeypot-cowrie-en-digitalocean)
- [Fase 7 — Corrección de red en OPNsense](#fase-7--corrección-de-red-en-opnsense)
- [Fase 8 — Investigación con Wazuh (Threat Hunting)](#fase-8--investigación-con-wazuh-threat-hunting)
- [Fase 9 — Despliegue de DVWA y Juice Shop](#fase-9--despliegue-de-dvwa-y-juice-shop)
- [Resumen final](#resumen-final-estado-actual-del-homelab)

---


## Introducción

Este documento recoge, paso a paso, el montaje completo de un homelab de ciberseguridad casero: desde la instalación del hipervisor hasta el estado actual, con un firewall, un SOC con Wazuh, un dominio de Windows, un honeypot expuesto a internet y un entorno de práctica de pentesting web.

Hardware utilizado: Mini PC GMKtec G3 Pro (Intel i3-10110U, 2 núcleos/4 hilos, 16GB RAM), usado como único host físico del laboratorio. Conexión a internet mediante un router con tarjeta SIM (Vodafone), por la naturaleza itinerante de la vivienda del autor.

Las fases 1 a 6 documentan el montaje inicial del laboratorio, reconstruido a partir del estado final de cada componente (sin capturas de pantalla del proceso original). Los comandos incluidos en esas fases son comandos de referencia estándar de cada herramienta —no necesariamente el historial exacto tecleado en su momento— y se marcan como tal. Las fases 7 a 9 corresponden a una sesión de mantenimiento y ampliación posterior, documentada íntegramente con capturas de pantalla y comandos reales.


## Fase 1 — Instalación de Proxmox VE

Proxmox Virtual Environment es el hipervisor elegido para alojar todas las máquinas virtuales del laboratorio sobre el único host físico disponible.


### 1.1 Preparación

- Descarga de la imagen ISO oficial de Proxmox VE desde proxmox.com.

- Creación de un USB de instalación booteable (por ejemplo, con Rufus o balenaEtcher).

- Arranque del Mini PC GMKtec G3 Pro desde el USB, entrando a la BIOS para priorizar el arranque por USB si es necesario.


### 1.2 Instalación

1. Seguir el instalador gráfico de Proxmox: aceptar el EULA, seleccionar el disco de destino y el sistema de archivos (ext4 o ZFS según el disco disponible).

2. Configurar zona horaria, teclado, contraseña de root y correo de administración.

3. Configurar la red de gestión: nombre de host, IP estática de la interfaz de management, puerta de enlace y DNS (en la red doméstica inicial, antes de segmentar con OPNsense).

4. Completar la instalación y reiniciar. Proxmox arranca con su interfaz web de administración disponible en el puerto 8006 (https://IP-del-host:8006).


### 1.3 Configuración de red (bridges)

Sobre la instalación base de Proxmox se configuran dos bridges de red, pieza clave para segmentar el laboratorio:

- vmbr0 — conectado a la interfaz física que da salida al router Vodafone (WAN del laboratorio).

- vmbr1 — bridge interno sin salida directa a internet, usado como LAN aislada del laboratorio (rango 10.0.100.0/24).

Esta separación es la base de todo el diseño posterior: cada VM se conecta a vmbr0 o vmbr1 según necesite salir directamente a internet (solo OPNsense en su interfaz WAN) o vivir dentro de la red interna protegida por el firewall.

*Comandos de referencia (estándar de la herramienta, no el historial exacto):*

```
# /etc/network/interfaces (fragmento típico)
auto vmbr0
iface vmbr0 inet manual
    bridge-ports enp1s0
    bridge-stp off
    bridge-fd 0

auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0

# aplicar cambios de red sin reiniciar
systemctl restart networking
```


## Fase 2 — VM 100: OPNsense (firewall / gateway)

OPNsense se despliega como la primera máquina virtual del laboratorio, actuando como firewall y puerta de enlace entre la red doméstica (WAN) y la red interna aislada del laboratorio (LAN).


### 2.1 Creación de la VM

- VM 100, con dos interfaces de red: una en vmbr0 (WAN) y otra en vmbr1 (LAN).

- ISO de instalación de OPNsense montada en el lector virtual de la VM.


### 2.2 Instalación y configuración inicial

1. Arrancar la VM desde la ISO de OPNsense y seguir el instalador (FreeBSD/OPNsense installer), aceptando el particionado por defecto sobre el disco virtual.

2. Tras el primer arranque, usar el asistente de consola para asignar las interfaces: WAN a la interfaz conectada a vmbr0, LAN a la conectada a vmbr1.

3. Configurar la LAN con IP estática 10.0.100.1/24 y habilitar el servidor DHCP para el resto de VMs del laboratorio.

4. Configurar la WAN para obtener IP por DHCP del router Vodafone, confirmando salida a internet.

5. Acceder a la interfaz web de administración (https://10.0.100.1) desde una máquina en la LAN interna para completar la configuración de reglas de firewall y demás ajustes.

> **Nota:** La configuración de las interfaces LAN/WAN en OPNsense se revisó y corrigió más adelante — ver Fase 7, con capturas reales del proceso de diagnóstico y corrección.


## Fase 3 — VM 101: Ubuntu Server + Wazuh (SOC)

Esta VM actúa como el centro de operaciones de seguridad (SOC) del laboratorio, recibiendo y analizando logs de todo el resto de componentes.


### 3.1 Creación de la VM

- VM 101, Ubuntu Server, conectada a vmbr1 (LAN interna), con IP estática 10.0.100.10.


### 3.2 Instalación de Wazuh

1. Instalación de Ubuntu Server con usuario "felipe", configurando la IP estática 10.0.100.10/24 durante el instalador.

2. Instalación del stack completo de Wazuh (indexer + manager + dashboard) mediante el script de instalación "all-in-one" oficial de Wazuh.

3. Verificación de que los tres servicios (wazuh-indexer, wazuh-manager, wazuh-dashboard) quedan activos y arrancan automáticamente.

4. Activación de SSH en el sistema (systemctl enable --now ssh), ya que venía deshabilitado por defecto.

5. Instalación de Tailscale en la VM para permitir el acceso al dashboard de Wazuh desde fuera de la LAN interna.

*Comandos de referencia (estándar de la herramienta, no el historial exacto):*

```
# Instalación "all-in-one" de Wazuh (indexer + manager + dashboard)
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh
sudo bash ./wazuh-install.sh -a

# Verificar servicios
sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard

# Activar SSH (venía deshabilitado por defecto)
sudo systemctl enable --now ssh

# Instalar Tailscale
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

El dashboard de Wazuh queda accesible vía navegador (HTTPS, puerto 443 por defecto) tanto desde la LAN interna como, gracias a Tailscale, desde cualquier dispositivo autorizado en la red Tailscale del laboratorio.

> **Nota:** Durante las pruebas se detectó que Kali Linux (que corre en el PC personal, fuera del laboratorio) no tiene ruta directa a la LAN interna 10.0.100.0/24 — solo puede llegar a esta VM por Tailscale, no por SSH directo a la IP interna.


## Fase 4 — VM 102: Windows Server 2022 (Active Directory)

Se despliega un controlador de dominio Windows para simular un entorno corporativo dentro del laboratorio, sobre el cual practicar ataques y defensas típicas de Active Directory.


### 4.1 Instalación

1. Creación de la VM 102 (Windows Server 2022), conectada a vmbr1, con IP estática 10.0.100.20/24.

2. Instalación estándar de Windows Server 2022 desde la ISO oficial.

3. Instalación de los drivers de red VirtIO necesarios para que Windows reconozca la interfaz de red virtual de Proxmox.


### 4.2 Promoción a controlador de dominio

1. Instalación del rol Active Directory Domain Services (AD DS) desde el Administrador del servidor.

2. Promoción del servidor a controlador de dominio, creando un nuevo bosque con el dominio homelab.local (nombre NetBIOS: HOMELAB).

3. Configuración de reenviadores DNS (8.8.8.8 y 8.8.4.4) vía PowerShell, para que las máquinas unidas al dominio también puedan resolver nombres de internet además de los internos del dominio.

*Comandos de referencia (estándar de la herramienta, no el historial exacto):*

```
# Instalar el rol AD DS
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Promover el servidor a controlador de dominio (nuevo bosque)
Install-ADDSForest `
  -DomainName "homelab.local" `
  -DomainNetbiosName "HOMELAB" `
  -InstallDns:$true `
  -Force:$true

# Configurar reenviadores DNS tras el reinicio
Set-DnsServerForwarder -IPAddress 8.8.8.8,8.8.4.4
```


## Fase 5 — VM 103: Windows 10 cliente

Se añade una máquina cliente Windows 10 unida al dominio, para simular un puesto de trabajo real dentro de la red corporativa simulada, con monitorización de Sysmon y Wazuh.


### 5.1 Instalación

1. Creación de la VM 103 (Windows 10 Pro), conectada a vmbr1, con IP estática 10.0.100.30/24.

2. Instalación del driver de red VirtIO.


### 5.2 Unión al dominio y monitorización

1. Unión de la máquina al dominio homelab.local, usando las credenciales de administrador del dominio, seguido de un reinicio.

2. Instalación de Sysmon con configuración por defecto, para registrar eventos detallados de creación de procesos, conexiones de red y cambios de registro.

3. Instalación del agente de Wazuh (wazuh-agent-4.9.0-1.msi), registrado con el manager en 10.0.100.10.

4. Verificación en el dashboard de Wazuh de que el agente WIN10-CLIENT aparece como "Active", confirmando que los logs de Windows y Sysmon llegan correctamente al SOC.

*Comandos de referencia (estándar de la herramienta, no el historial exacto):*

```
# Unir la máquina al dominio (PowerShell, como administrador)
Add-Computer -DomainName "homelab.local" -Credential HOMELAB\Administrator -Restart

# Instalar Sysmon con configuración por defecto
.\Sysmon64.exe -accepteula -i

# Instalar el agente de Wazuh apuntando al manager
msiexec.exe /i wazuh-agent-4.9.0-1.msi /q WAZUH_MANAGER="10.0.100.10"
NET START WazuhSvc
```


## Fase 6 — Honeypot Cowrie en DigitalOcean

Para exponer el laboratorio a ataques reales de internet de forma segura, se despliega un honeypot SSH (Cowrie) en una VPS externa, separada físicamente del mini PC del laboratorio — necesario además porque el router con SIM usa CGNAT y no permite exponer puertos directamente.


### 6.1 Aprovisionamiento de la VPS

1. Creación de una cuenta en DigitalOcean (equipo "Laboratorio Felipe"), con tarjeta de pago asociada.

2. Creación de un droplet llamado "cowrie-honeypot" en la región de Frankfurt (FRA1), plan Basic Regular (1 vCPU, 512MB RAM, 10GB SSD), imagen Ubuntu 24.04.

3. Acceso inicial por SSH como root, reseteando la contraseña vía la Web Console de DigitalOcean.


### 6.2 Instalación de Cowrie

1. Creación de un usuario dedicado "cowrie" (sin privilegios de root) para ejecutar el honeypot.

2. Clonación e instalación de Cowrie (pip install --editable .) dentro del entorno del usuario dedicado.

3. Redirección del puerto 22 (SSH real) al puerto 2222 (donde escucha Cowrie) mediante una regla NAT de iptables, persistida con iptables-persistent.

4. Movimiento del SSH real de administración a un puerto no estándar distinto del 22 (override de ssh.socket), para no perder el acceso administrativo tras redirigir el puerto 22 al honeypot. El puerto exacto se mantiene privado por seguridad.

5. Configuración de Cowrie como servicio systemd (enabled + running), para que arranque automáticamente tras cualquier reinicio del droplet.

6. Prueba end-to-end: conexión SSH de prueba contra el puerto público, confirmando el login falso (root/toor), el hostname simulado ("svr04") y el sistema Debian falso con usuario "phil".

*Comandos de referencia (estándar de la herramienta, no el historial exacto):*

```
# Crear usuario dedicado sin privilegios
sudo adduser --disabled-password cowrie
sudo su - cowrie

# Clonar e instalar Cowrie en un entorno virtual
git clone http://github.com/cowrie/cowrie
cd cowrie
python3 -m venv cowrie-env
source cowrie-env/bin/activate
pip install --upgrade pip
pip install --editable .
cp etc/cowrie.cfg.dist etc/cowrie.cfg

# Redirigir el puerto 22 público al puerto de Cowrie (2222)
sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
sudo apt-get install -y iptables-persistent
sudo netfilter-persistent save
```

*Comandos de referencia (estándar de la herramienta, no el historial exacto):*

```
# /etc/systemd/system/cowrie.service (unidad típica)
[Unit]
Description=Cowrie SSH/Telnet Honeypot
After=network.target

[Service]
Type=forking
User=cowrie
WorkingDirectory=/home/cowrie/cowrie
ExecStart=/home/cowrie/cowrie/bin/cowrie start
ExecStop=/home/cowrie/cowrie/bin/cowrie stop
Restart=on-failure

[Install]
WantedBy=multi-user.target

# Habilitar y arrancar el servicio
sudo systemctl daemon-reload
sudo systemctl enable --now cowrie
```


### 6.3 Integración con Wazuh

1. Instalación de Tailscale en el droplet, uniéndolo a la misma red Tailscale privada que el resto del laboratorio.

2. Instalación del agente de Wazuh en el droplet, apuntando al manager a través de su IP privada de Tailscale.

3. Configuración de un bloque <localfile> en el ossec.conf del agente para leer el log JSON de Cowrie (/home/cowrie/cowrie/var/log/cowrie/cowrie.json).

4. Verificación de que wazuh-logcollector analiza el archivo activamente, y de que llegan eventos de ataques reales (por ejemplo, un login exitoso con usuario "gigachad" desde una IP externa real).

*Comandos de referencia (estándar de la herramienta, no el historial exacto):*

```
# Instalar Tailscale en el droplet
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

# Instalar el agente de Wazuh, apuntando al manager por su IP de Tailscale
curl -o wazuh-agent.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.9.0-1_amd64.deb
sudo WAZUH_MANAGER='<ip-tailscale-del-manager>' dpkg -i ./wazuh-agent.deb
sudo systemctl enable --now wazuh-agent

# Añadir el log de Cowrie en /var/ossec/etc/ossec.conf
# <localfile>
#   <log_format>json</log_format>
#   <location>/home/cowrie/cowrie/var/log/cowrie/cowrie.json</location>
# </localfile>
sudo systemctl restart wazuh-agent
```


### 6.4 Reglas de alerta personalizadas

Inicialmente los eventos de Cowrie llegaban al manager pero no generaban alertas visibles, por falta de reglas personalizadas. Se diagnosticó y resolvió creando un grupo de reglas propio:

- Grupo de reglas "cowrie,honeypot" en /var/ossec/etc/rules/local_rules.xml del manager.

- Regla 100100 — cowrie.login.failed (intento de login fallido).

- Regla 100101 — cowrie.login.success (login exitoso, nivel 10).

- Regla 100102 — cowrie.command.input (comando ejecutado por el atacante).

- Regla 100103 — cowrie.session.connect (nueva sesión conectada).

Las reglas usan decoded_as json junto con el campo eventid del log de Cowrie. Se verificó su funcionamiento con un login de prueba, generando correctamente una alerta de nivel 10 con descripción legible en el dashboard.

*Comandos de referencia (estándar de la herramienta, no el historial exacto):*

```
<!-- /var/ossec/etc/rules/local_rules.xml (fragmento típico) -->
<group name="cowrie,honeypot,">

  <rule id="100100" level="5">
    <decoded_as>json</decoded_as>
    <field name="eventid">cowrie.login.failed</field>
    <description>Cowrie: intento de login fallido en el honeypot</description>
  </rule>

  <rule id="100101" level="10">
    <decoded_as>json</decoded_as>
    <field name="eventid">cowrie.login.success</field>
    <description>Cowrie: login exitoso en el honeypot</description>
  </rule>

  <rule id="100102" level="8">
    <decoded_as>json</decoded_as>
    <field name="eventid">cowrie.command.input</field>
    <description>Cowrie: comando ejecutado por el atacante</description>
  </rule>

  <rule id="100103" level="3">
    <decoded_as>json</decoded_as>
    <field name="eventid">cowrie.session.connect</field>
    <description>Cowrie: nueva sesión conectada al honeypot</description>
  </rule>

</group>

# Tras editar, reiniciar el manager para aplicar las reglas
sudo systemctl restart wazuh-manager
```


## Fase 7 — Corrección de red en OPNsense

Al revisar el homelab quedaba pendiente un problema conocido: el rango DHCP de la LAN en OPNsense (VM 100) no estaba bien configurado. Al investigarlo se descubrió que el problema real era más profundo: las interfaces LAN y WAN estaban invertidas respecto a los bridges de red de Proxmox.


### 1.1 Intento inicial de configuración

Se accede a la consola de OPNsense (VM 100) desde Proxmox y se entra al asistente de configuración de IP de interfaz (opción 2).

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_101600.png" width="700" alt="Consola de OPNsense: asistente para configurar la IP de la interfaz LAN.">
</p>

*Consola de OPNsense: asistente para configurar la IP de la interfaz LAN.*

> **Nota:** En este primer intento se introdujo por error "n" en el campo de dirección IP en vez de responder a la pregunta anterior. Se decide reiniciar el proceso desde cero.


### 1.2 Diagnóstico: LAN recibiendo IP del router

Al revisar el estado de las interfaces en el menú principal de OPNsense, se observa que la LAN (vtnet0) está configurada como cliente DHCP y ha recibido una IP de la red doméstica (192.168.1.103/24) en vez de tener la IP estática esperada (10.0.100.1/24). La WAN (vtnet1), por su parte, no muestra ninguna IP.

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_101912.png" width="700" alt="Menú principal de OPNsense: LAN (vtnet0) con IP 192.168.1.103/24 por DHCP — señal de que las interfaces están cruzadas.">
</p>

*Menú principal de OPNsense: LAN (vtnet0) con IP 192.168.1.103/24 por DHCP — señal de que las interfaces están cruzadas.*


### 1.3 Verificación de los bridges en Proxmox

Antes de tocar nada en OPNsense, se verifica en Proxmox a qué bridge de red está conectada cada interfaz virtual de la VM 100 (Datacenter → nodo → 100 → Hardware).

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_102018.png" width="700" alt="Hardware de la VM 100 en Proxmox: net0 → vmbr0 (WAN/router), net1 → vmbr1 (LAN interna).">
</p>

*Hardware de la VM 100 en Proxmox: net0 → vmbr0 (WAN/router), net1 → vmbr1 (LAN interna).*

Esto confirma la causa raíz: net0 (vtnet0 dentro de la VM) está en vmbr0 (la red del router Vodafone), y net1 (vtnet1) está en vmbr1 (la LAN interna aislada). Pero dentro de OPNsense, la asignación de interfaces estaba justo al revés (LAN → vtnet0, WAN → vtnet1). La corrección no requiere tocar Proxmox, sino reasignar las interfaces dentro de OPNsense.


### 1.4 Reasignación de interfaces (Assign interfaces)

Desde el menú principal de OPNsense se entra a la opción 1) Assign interfaces, y se asigna:

- WAN → vtnet0

- LAN → vtnet1

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_102205.png" width="700" alt="Confirmación de la nueva asignación de interfaces: WAN → vtnet0, LAN → vtnet1.">
</p>

*Confirmación de la nueva asignación de interfaces: WAN → vtnet0, LAN → vtnet1.*


### 1.5 Configuración de IP estática en la LAN

Con las interfaces ya bien asignadas, se entra a la opción 2) Set interface IP address para configurar la LAN (ahora vtnet1) de forma estática.

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_102312.png" width="700" alt="Configurando la LAN (vtnet1) sin DHCP, con dirección IP 10.0.100.1.">
</p>

*Configurando la LAN (vtnet1) sin DHCP, con dirección IP 10.0.100.1.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_102404.png" width="700" alt="Subred /24, sin gateway (no aplica a LAN) y sin IPv6 vía WAN tracking.">
</p>

*Subred /24, sin gateway (no aplica a LAN) y sin IPv6 vía WAN tracking.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_102506.png" width="700" alt="Habilitando el servidor DHCP en la LAN con rango 10.0.100.100 – 10.0.100.200.">
</p>

*Habilitando el servidor DHCP en la LAN con rango 10.0.100.100 – 10.0.100.200.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_102526.png" width="700" alt="Se mantiene HTTPS para la interfaz web (sin generar nuevo certificado ni restaurar accesos por defecto).">
</p>

*Se mantiene HTTPS para la interfaz web (sin generar nuevo certificado ni restaurar accesos por defecto).*


### 1.6 Resultado final

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_102548.png" width="700" alt="Menú principal de OPNsense tras la corrección: LAN (vtnet1) → 10.0.100.1/24 estático; WAN (vtnet0) → IP por DHCP del router Vodafone (192.168.1.x).">
</p>

*Menú principal de OPNsense tras la corrección: LAN (vtnet1) → 10.0.100.1/24 estático; WAN (vtnet0) → IP por DHCP del router Vodafone (192.168.1.x).*

La corrección queda validada: la LAN interna ya no depende del router doméstico y el DHCP para el resto de VMs del lab funciona en el rango correcto.


### 1.7 Verificación de acceso a la interfaz web

Se intenta acceder a la interfaz web de OPNsense desde el PC personal, primero a la antigua IP de la WAN y luego a la nueva IP de la LAN. Ambos intentos fallan por timeout, lo cual es esperado:

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_102724.png" width="700" alt="Acceso a 192.168.1.103 (ahora la WAN) bloqueado — por diseño, OPNsense no permite el acceso a la interfaz web desde la WAN.">
</p>

*Acceso a 192.168.1.103 (ahora la WAN) bloqueado — por diseño, OPNsense no permite el acceso a la interfaz web desde la WAN.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_102744.png" width="700" alt="Acceso a 10.0.100.1 (LAN interna) desde el PC personal también falla — el PC no tiene ruta a la red interna aislada (vmbr1), solo la alcanzan las VMs del propio lab.">
</p>

*Acceso a 10.0.100.1 (LAN interna) desde el PC personal también falla — el PC no tiene ruta a la red interna aislada (vmbr1), solo la alcanzan las VMs del propio lab.*

> **Nota:** Este comportamiento confirma el aislamiento buscado al separar WAN y LAN: la interfaz de administración de OPNsense solo es accesible desde dentro de la LAN interna del lab (por ejemplo, desde la VM Windows 10) o vía Tailscale si se añadiera OPNsense a esa red.

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_103015.png" width="700" alt="Acceso exitoso a https://10.0.100.1 desde la VM Windows 10 (dentro de la LAN interna): la interfaz de login de OPNsense carga correctamente.">
</p>

*Acceso exitoso a https://10.0.100.1 desde la VM Windows 10 (dentro de la LAN interna): la interfaz de login de OPNsense carga correctamente.*

Con esta prueba queda confirmado que la LAN quedó correctamente configurada tras el fix del cruce de interfaces.


## Fase 8 — Investigación con Wazuh (Threat Hunting)

Durante el arranque de la VM Windows 10 tras la reconfiguración de red, aparecieron brevemente varias ventanas de cmd.exe además de una ventana de rgnupdt.exe (proceso legítimo de Windows relacionado con la configuración regional). Al tratarse de un comportamiento inesperado, se aprovechó Wazuh —ya desplegado como SOC del lab— para investigar el evento con datos reales en vez de asumir que era benigno.


### 2.1 Primer acercamiento: dashboard general

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_103613.png" width="700" alt="Dashboard de Threat Hunting de Wazuh (todos los agentes): 469 eventos en 24h, 0 alertas de nivel 12 o superior, 0 fallos de autenticación.">
</p>

*Dashboard de Threat Hunting de Wazuh (todos los agentes): 469 eventos en 24h, 0 alertas de nivel 12 o superior, 0 fallos de autenticación.*

Se filtra el dashboard por el agente de la VM Windows 10 (WIN10-CLIENT) para acotar la investigación.

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_103655.png" width="700" alt="Dashboard filtrado por agent.name: WIN10-CLIENT — 140 eventos en 24h, ninguna alerta crítica.">
</p>

*Dashboard filtrado por agent.name: WIN10-CLIENT — 140 eventos en 24h, ninguna alerta crítica.*


### 2.2 Intentos de filtrar por proceso cmd.exe

Se intenta añadir un filtro específico para localizar los eventos de creación de proceso de cmd.exe (Sysmon Event ID 1), explorando distintos nombres de campo hasta dar con el correcto.

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_103746.png" width="700" alt="Autocompletado de campos: solo existe data.win.eventdata.imagePath, no data.win.eventdata.image.">
</p>

*Autocompletado de campos: solo existe data.win.eventdata.imagePath, no data.win.eventdata.image.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_103909.png" width="700" alt="Primer intento con valor exacto 'cmd.exe' — sin resultados, porque el campo almacena la ruta completa.">
</p>

*Primer intento con valor exacto "cmd.exe" — sin resultados, porque el campo almacena la ruta completa.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_104020.png" width="700" alt="El editor de filtro mezcla el texto anterior con el nuevo campo — hay que limpiar el campo antes de continuar.">
</p>

*El editor de filtro mezcla el texto anterior con el nuevo campo — hay que limpiar el campo antes de continuar.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_104125.png" width="700" alt="Filtro corregido con el operador 'is' y la ruta completa C:\Windows\System32\cmd.exe.">
</p>

*Filtro corregido con el operador "is" y la ruta completa C:\Windows\System32\cmd.exe.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_104136.png" width="700" alt="Aun con la ruta completa, el filtro exacto no devuelve resultados en la pestaña Events.">
</p>

*Aun con la ruta completa, el filtro exacto no devuelve resultados en la pestaña Events.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_104233.png" width="700" alt="Se prueba una búsqueda de texto libre combinada con AND 'cmd.exe' — persiste el aviso de sintaxis Lucene/DQL y tampoco arroja resultados.">
</p>

*Se prueba una búsqueda de texto libre combinada con AND "cmd.exe" — persiste el aviso de sintaxis Lucene/DQL y tampoco arroja resultados.*

> **Nota:** Ante la dificultad para dar con el nombre de campo exacto, se opta por un enfoque más simple y efectivo: revisar manualmente la lista completa de eventos del agente, ordenados por fecha, en vez de depender de un filtro específico.


### 2.3 Revisión manual de eventos

Quitando el filtro de imagePath y dejando solo el filtro por agente, se revisa la lista de eventos alrededor de la hora del arranque de la VM.

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_104347.png" width="700" alt="Listado de eventos recientes de WIN10-CLIENT: inicios de sesión ('Windows Logon Success') y tareas de 'Software protection service scheduled scan' — todos de nivel 3, sin gravedad.">
</p>

*Listado de eventos recientes de WIN10-CLIENT: inicios de sesión ("Windows Logon Success") y tareas de "Software protection service scheduled scan" — todos de nivel 3, sin gravedad.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_104519.png" width="700" alt="Eventos adicionales: 'Registry Key/Value Integrity Checksum Changed' (nivel 5, monitorización FIM de Wazuh) y más inicios/cierres de sesión rutinarios — nada por encima de nivel 5.">
</p>

*Eventos adicionales: "Registry Key/Value Integrity Checksum Changed" (nivel 5, monitorización FIM de Wazuh) y más inicios/cierres de sesión rutinarios — nada por encima de nivel 5.*


### 2.4 Conclusión del análisis

El patrón de eventos observado (Software Protection Service, cambios de registro de bajo nivel, inicios de sesión normales) coincide con las tareas automáticas de activación y licenciamiento de Windows que se ejecutan tras un arranque, lo cual explica también las ventanas breves de cmd.exe y la aparición de rgnupdt.exe. Ninguna alerta alcanzó el nivel 12 (umbral de gravedad alta) durante todo el periodo revisado.

Conclusión: no se detectó actividad maliciosa. El ejercicio sirvió además como práctica real de Threat Hunting usando el propio SOC del homelab.


## Fase 9 — Despliegue de DVWA y Juice Shop

Como siguiente fase del homelab, se despliega un entorno de práctica de pentesting web mediante dos aplicaciones deliberadamente vulnerables: DVWA (Damn Vulnerable Web Application) y OWASP Juice Shop. Se decide alojarlas como contenedores Docker dentro de una nueva máquina virtual ligera, en vez de crear una VM por cada aplicación, para optimizar los recursos limitados del mini PC.


### 3.1 Acceso remoto vía Tailscale tras cambio de red

Al cambiar de red WiFi, la IP local de Proxmox (192.168.1.50) deja de ser accesible. Se recurre a Tailscale, ya instalado en el Proxmox, para retomar el acceso desde cualquier red.

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_112457.png" width="700" alt="Intento fallido de acceder a Proxmox por su IP local (192.168.1.50) tras cambiar de red WiFi.">
</p>

*Intento fallido de acceder a Proxmox por su IP local (192.168.1.50) tras cambiar de red WiFi.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_112813_redacted.png" width="700" alt="Cliente de Tailscale conectado en el PC personal (dispositivo 'fag'). Email de la cuenta e IP de Tailscale ocultados por privacidad.">
</p>

*Cliente de Tailscale conectado en el PC personal (dispositivo "fag"). Email de la cuenta e IP de Tailscale ocultados por privacidad.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_112913_redacted.png" width="700" alt="Lista de dispositivos de la red Tailscale: cowrie-honeypot, ipad157, kali, pve (Proxmox) y wazuh-server. Email e IP ocultados por privacidad.">
</p>

*Lista de dispositivos de la red Tailscale: cowrie-honeypot, ipad157, kali, pve (Proxmox) y wazuh-server. Email e IP ocultados por privacidad.*

Usando la IP de Tailscale del dispositivo "pve", se recupera el acceso a Proxmox y se continúa con la creación de la nueva VM.


### 3.2 Creación de la VM 104 "dockerlab"

Se crea una nueva máquina virtual en Proxmox con recursos ajustados (1-2 vCPU, 2GB RAM, 20GB disco), conectada a la LAN interna (vmbr1), para alojar Docker.

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113049.png" width="700" alt="Pestaña General del asistente de creación de VM: ID 104, nombre 'dockerlab'.">
</p>

*Pestaña General del asistente de creación de VM: ID 104, nombre "dockerlab".*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113115.png" width="700" alt="Pestaña OS: selección de la imagen ISO de Ubuntu Server 26.04 LTS.">
</p>

*Pestaña OS: selección de la imagen ISO de Ubuntu Server 26.04 LTS.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113159.png" width="700" alt="Pestaña System: se activa el Qemu Agent para una mejor gestión desde Proxmox.">
</p>

*Pestaña System: se activa el Qemu Agent para una mejor gestión desde Proxmox.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113253.png" width="700" alt="Pestaña Disks: tamaño de disco ajustado a 20GB.">
</p>

*Pestaña Disks: tamaño de disco ajustado a 20GB.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113338.png" width="700" alt="Pestaña CPU: 2 núcleos asignados.">
</p>

*Pestaña CPU: 2 núcleos asignados.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113436.png" width="700" alt="Pestaña Network: bridge cambiado de vmbr0 a vmbr1 (LAN interna), para mantener la VM dentro de la red aislada del lab.">
</p>

*Pestaña Network: bridge cambiado de vmbr0 a vmbr1 (LAN interna), para mantener la VM dentro de la red aislada del lab.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113508.png" width="700" alt="Pestaña Confirm: resumen final de la configuración antes de crear la VM.">
</p>

*Pestaña Confirm: resumen final de la configuración antes de crear la VM.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113641.png" width="700" alt="Vista general de Proxmox: la VM 104 (dockerlab) aparece creada y en ejecución junto al resto de VMs del lab.">
</p>

*Vista general de Proxmox: la VM 104 (dockerlab) aparece creada y en ejecución junto al resto de VMs del lab.*


### 3.3 Instalación de Ubuntu Server 26.04 LTS

Se procede con la instalación estándar de Ubuntu Server desde la consola de la VM.

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113728.png" width="700" alt="Selección del tipo de instalación: 'Ubuntu Server' (versión completa, no minimizada).">
</p>

*Selección del tipo de instalación: "Ubuntu Server" (versión completa, no minimizada).*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113752.png" width="700" alt="Configuración de red detectada automáticamente por DHCP (IP temporal 10.0.100.179/24).">
</p>

*Configuración de red detectada automáticamente por DHCP (IP temporal 10.0.100.179/24).*

Se cambia la configuración de red de DHCP a manual, para asignar una IP estática predecible dentro del rango reservado del lab (10.0.100.40), siguiendo el mismo patrón que el resto de VMs (Wazuh en .10, Controlador de dominio en .20, Windows 10 en .30).

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_113938.png" width="700" alt="Configuración manual de IPv4: subred 10.0.100.0/24, dirección 10.0.100.40, puerta de enlace 10.0.100.1.">
</p>

*Configuración manual de IPv4: subred 10.0.100.0/24, dirección 10.0.100.40, puerta de enlace 10.0.100.1.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_114046.png" width="700" alt="Confirmación de la interfaz con IP estática: static 10.0.100.40/24.">
</p>

*Confirmación de la interfaz con IP estática: static 10.0.100.40/24.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_114104.png" width="700" alt="Pantalla de configuración de proxy — se deja en blanco, no es necesario.">
</p>

*Pantalla de configuración de proxy — se deja en blanco, no es necesario.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_114122.png" width="700" alt="Aviso de verificación del mirror de paquetes en curso — se continúa sin esperar.">
</p>

*Aviso de verificación del mirror de paquetes en curso — se continúa sin esperar.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_114146.png" width="700" alt="Configuración de almacenamiento: 'Use an entire disk' con LVM, sin cifrado LUKS (no necesario para un entorno de laboratorio).">
</p>

*Configuración de almacenamiento: "Use an entire disk" con LVM, sin cifrado LUKS (no necesario para un entorno de laboratorio).*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_114221.png" width="700" alt="Resumen del sistema de archivos antes de escribir los cambios en el disco.">
</p>

*Resumen del sistema de archivos antes de escribir los cambios en el disco.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_114252.png" width="700" alt="Creación del usuario del sistema, nombre del servidor ('dockerlab') y credenciales de acceso.">
</p>

*Creación del usuario del sistema, nombre del servidor ("dockerlab") y credenciales de acceso.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_114411.png" width="700" alt="Ubuntu Pro: se omite ('Skip for now'), no es necesario para este entorno.">
</p>

*Ubuntu Pro: se omite ("Skip for now"), no es necesario para este entorno.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_114444.png" width="700" alt="Se activa la instalación del servidor OpenSSH para poder administrar la VM remotamente por SSH.">
</p>

*Se activa la instalación del servidor OpenSSH para poder administrar la VM remotamente por SSH.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_114534.png" width="700" alt="Selección de snaps populares: no se instala ninguno — Docker se instalará manualmente después, con más control.">
</p>

*Selección de snaps populares: no se instala ninguno — Docker se instalará manualmente después, con más control.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_114615.png" width="700" alt="Progreso de la instalación: particionado del disco, extracción del sistema y configuración de paquetes.">
</p>

*Progreso de la instalación: particionado del disco, extracción del sistema y configuración de paquetes.*


### 3.4 Primer arranque y acceso

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_124546_redacted.png" width="700" alt="Aviso para retirar el medio de instalación (ISO) antes de reiniciar — se resuelve quitando el CD/DVD virtual desde el Hardware de la VM en Proxmox. IP de Tailscale de la barra de dirección ocultada.">
</p>

*Aviso para retirar el medio de instalación (ISO) antes de reiniciar — se resuelve quitando el CD/DVD virtual desde el Hardware de la VM en Proxmox. IP de Tailscale de la barra de dirección ocultada.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_124737.png" width="700" alt="Primer arranque exitoso de Ubuntu 26.04 LTS 'dockerlab': login con el usuario creado y confirmación de la IP asignada, 10.0.100.40, tal como se planeó.">
</p>

*Primer arranque exitoso de Ubuntu 26.04 LTS "dockerlab": login con el usuario creado y confirmación de la IP asignada, 10.0.100.40, tal como se planeó.*

Se actualiza el sistema con:

```
sudo apt update && sudo apt upgrade -y
```


### 3.5 Instalación y configuración de Tailscale

Para poder gestionar la VM cómodamente desde cualquier red (no solo desde dentro de la LAN interna del lab), se instala Tailscale, igual que en el resto de componentes del homelab.

```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_131638_redacted.png" width="700" alt="El comando tailscale up genera un enlace único de autenticación para vincular el dispositivo a la cuenta de Tailscale (enlace ocultado por seguridad, es de un solo uso).">
</p>

*El comando tailscale up genera un enlace único de autenticación para vincular el dispositivo a la cuenta de Tailscale (enlace ocultado por seguridad, es de un solo uso).*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_131735_redacted.png" width="700" alt="Panel de administración de Tailscale: 'dockerlab' aparece conectado junto al resto de dispositivos del homelab (cowrie-honeypot, pve, wazuh-server, kali, etc.). Emails e IPs ocultados por privacidad.">
</p>

*Panel de administración de Tailscale: "dockerlab" aparece conectado junto al resto de dispositivos del homelab (cowrie-honeypot, pve, wazuh-server, kali, etc.). Emails e IPs ocultados por privacidad.*

A partir de este punto, la VM es accesible por SSH desde cualquier red usando su IP de Tailscale:

```
ssh felipe@<IP-tailscale-dockerlab>
```


### 3.6 Instalación de Docker

Se instala Docker Engine y Docker Compose siguiendo el método oficial de Docker (repositorio APT + clave GPG):

```
sudo apt install -y ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_132149.png" width="700" alt="Instalación de Docker completada sin errores: docker-ce, containerd.io, docker-compose-plugin y dependencias configuradas.">
</p>

*Instalación de Docker completada sin errores: docker-ce, containerd.io, docker-compose-plugin y dependencias configuradas.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_132223.png" width="700" alt="Verificación de versiones: Docker 29.6.2, Docker Compose v5.3.1.">
</p>

*Verificación de versiones: Docker 29.6.2, Docker Compose v5.3.1.*

Para poder ejecutar comandos Docker sin sudo, se añade el usuario al grupo docker:

```
sudo usermod -aG docker felipe
```

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_132338_redacted.png" width="700" alt="Añadiendo el usuario al grupo docker; es necesario reconectar la sesión SSH para que el cambio tenga efecto. IP de origen de la conexión ocultada.">
</p>

*Añadiendo el usuario al grupo docker; es necesario reconectar la sesión SSH para que el cambio tenga efecto. IP de origen de la conexión ocultada.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_132411.png" width="700" alt="Tras reconectar, docker ps funciona sin sudo y sin errores de permisos — Docker queda listo para usarse.">
</p>

*Tras reconectar, docker ps funciona sin sudo y sin errores de permisos — Docker queda listo para usarse.*


### 3.7 Despliegue de DVWA y Juice Shop

Se levantan ambas aplicaciones como contenedores independientes, cada una en su propio puerto, con reinicio automático:

```
docker run -d \
  --name dvwa \
  -p 8081:80 \
  --restart unless-stopped \
  vulnerables/web-dvwa
```

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_133036_redacted.png" width="700" alt="Descarga y arranque del contenedor DVWA (imagen vulnerables/web-dvwa) en el puerto 8081. IP de origen de la conexión ocultada.">
</p>

*Descarga y arranque del contenedor DVWA (imagen vulnerables/web-dvwa) en el puerto 8081. IP de origen de la conexión ocultada.*

```
docker run -d \
  --name juiceshop \
  -p 8082:3000 \
  --restart unless-stopped \
  bkimminich/juice-shop
```

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_133943.png" width="700" alt="Descarga y arranque del contenedor Juice Shop (imagen bkimminich/juice-shop) en el puerto 8082.">
</p>

*Descarga y arranque del contenedor Juice Shop (imagen bkimminich/juice-shop) en el puerto 8082.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_134012.png" width="700" alt="Verificación con docker ps: ambos contenedores (dvwa y juiceshop) activos y en estado 'Up'.">
</p>

*Verificación con docker ps: ambos contenedores (dvwa y juiceshop) activos y en estado "Up".*


### 3.8 Verificación de acceso

Se intenta acceder primero por la IP de la LAN interna desde el PC personal, lo que falla por el mismo motivo de aislamiento de red visto en la Parte 1:

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_134124.png" width="700" alt="Fallo de conexión a 10.0.100.40:8081 desde el PC personal — la LAN interna no es accesible directamente desde fuera del lab.">
</p>

*Fallo de conexión a 10.0.100.40:8081 desde el PC personal — la LAN interna no es accesible directamente desde fuera del lab.*

Usando en cambio la IP privada de Tailscale de la VM, el acceso funciona correctamente desde cualquier red:

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_134212_redacted.png" width="700" alt="Pantalla de login de DVWA cargando correctamente vía Tailscale, puerto 8081. IP ocultada por privacidad.">
</p>

*Pantalla de login de DVWA cargando correctamente vía Tailscale, puerto 8081. IP ocultada por privacidad.*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_134303.png" width="700" alt="Pantalla de configuración inicial de DVWA (setup.php) — inicialización de la base de datos con 'Create / Reset Database'.">
</p>

*Pantalla de configuración inicial de DVWA (setup.php) — inicialización de la base de datos con "Create / Reset Database".*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_134408.png" width="700" alt="Página de bienvenida de DVWA tras el login con admin/password, mostrando el menú completo de módulos de práctica (Brute Force, SQL Injection, XSS, CSRF, File Upload, etc.).">
</p>

*Página de bienvenida de DVWA tras el login con admin/password, mostrando el menú completo de módulos de práctica (Brute Force, SQL Injection, XSS, CSRF, File Upload, etc.).*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_134416.png" width="700" alt="Confirmación de sesión iniciada como 'admin', nivel de seguridad 'low'.">
</p>

*Confirmación de sesión iniciada como "admin", nivel de seguridad "low".*

<p align="center">
  <img src="images/Captura_de_pantalla_2026-07-26_134641.png" width="700" alt="OWASP Juice Shop cargando correctamente vía Tailscale, puerto 8082, con su catálogo de productos y retos ocultos de seguridad.">
</p>

*OWASP Juice Shop cargando correctamente vía Tailscale, puerto 8082, con su catálogo de productos y retos ocultos de seguridad.*


## Resumen final: estado actual del homelab

Tras las nueve fases documentadas, el laboratorio queda compuesto por:

- Host físico: Mini PC GMKtec G3 Pro con Proxmox VE, dos bridges de red (vmbr0 = WAN, vmbr1 = LAN interna 10.0.100.0/24).

- VM 100 — OPNsense: firewall/gateway del laboratorio, LAN estática en 10.0.100.1/24 con DHCP en el rango .100–.200, WAN por DHCP del router Vodafone.

- VM 101 — Ubuntu Server + Wazuh (10.0.100.10): SOC del laboratorio, con indexer, manager y dashboard funcionando, accesible vía Tailscale.

- VM 102 — Windows Server 2022 (10.0.100.20): controlador de dominio del bosque homelab.local.

- VM 103 — Windows 10 cliente (10.0.100.30): unida al dominio, con Sysmon y agente de Wazuh activos y reportando.

- Droplet externo en DigitalOcean — honeypot Cowrie: expuesto a ataques SSH reales de internet, con reglas de detección propias en Wazuh y ya recibiendo ataques reales.

- VM 104 — dockerlab (10.0.100.40): Docker con DVWA (puerto 8081) y OWASP Juice Shop (puerto 8082), como entorno de práctica de pentesting web, accesible también por Tailscale.

- Toda la infraestructura interconectada vía Tailscale, permitiendo administración remota desde cualquier red sin depender de la IP local del router doméstico.

Próximo paso en el roadmap del homelab: explorar certificaciones prácticas (TryHackMe, HackTheBox, Security+/eJPT) para reforzar el aprendizaje con una ruta más estructurada.

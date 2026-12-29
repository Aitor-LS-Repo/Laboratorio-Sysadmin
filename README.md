# Laboratorio de infraestructura corporativa

Entorno propio que simula la infraestructura de una pyme: dominio Active Directory, red segmentada con firewall, acceso remoto por VPN con autenticación contra el directorio, almacenamiento en red, cifrado de equipos y servicios en contenedores.

Este proyecto documenta el diseño, implementación y evolución de una infraestructura corporativa virtualizada orientada a administración de sistemas, seguridad y automatización.

La plataforma integra servicios Microsoft y Linux en un entorno unificado con control de identidades, segmentación de red, acceso remoto seguro, almacenamiento centralizado y monitorización.

![Diagrama de red](img/diagrama-red.png)

## Competencias demostradas
- Virtualización con Proxmox VE
- Administración de Active Directory
- DNS y DHCP corporativos
- Diseño de VLANs
- Administración de pfSense
- Integración LDAP y LDAPS
- Gestión de certificados mediante CA interna
- Protección de endpoints con BitLocker y LAPS
- Gestión de almacenamiento con TrueNAS
- Despliegue de servicios con Docker y Portainer
- Monitorización con Uptime Kuma
- Resolución de incidencias de infraestructura
- Identidad híbrida: sincronización de Active Directory con Entra ID
- Gestión de dispositivos con Intune y despliegue con Autopilot (cloud e híbrido)
- Integración de aplicaciones con Entra ID mediante OAuth
- Gestor de contraseñas corporativo con Vaultwarden
- Monitorización con Uptime Kuma y Grafana (sustituye a "Monitorización con Uptime Kuma")


## Hardware y virtualización

| Elemento | Detalle |
|---|---|
| Servidor | HP ProLiant DL380p Gen8, 2x Xeon E5-2630 (12 núcleos / 24 hilos) |
| Memoria | 48 GB DDR3 ECC |
| Almacenamiento | Controladora RAID P420 |
| Hipervisor | Proxmox VE |

El servidor solo se enciende durante las sesiones de práctica para controlar ruido y consumo.

## Redes y VLANs

| VLAN | Nombre | Rango | Contenido |
|---|---|---|---|
| 10 | Servidores | `192.168.10.0/24` | Controlador de dominio, TrueNAS, docker01 |
| 20 | Clientes | `192.168.20.0/24` | Equipos de usuario Windows 11 |
| 1 | Gestión | `192.168.2.0/24` | Administración de infraestructura |
| VPN | OpenVPN | `10.10.8.0/24` | Túnel de administradores |
| VPN | OpenVPN | `10.10.9.0/24` | Túnel de usuarios |

Todo el enrutamiento y el filtrado entre zonas lo hace pfSense con política de mínimo privilegio: cada zona solo puede hablar con lo estrictamente necesario.

## Servicios

| Área | Servicio | Documento |
|---|---|---|
| Red | pfSense, VLANs y reglas de firewall | [01-red-pfsense](docs/01-red-pfsense.md) |
| Identidad | Active Directory, DNS, DHCP, GPO | [02-active-directory](docs/02-active-directory.md) |
| GPO | Políticas aplicadas | [08-GPO](docs/08-GPOS.md) |
| Almacenamiento | TrueNAS integrado en el dominio, permisos por grupo | [03-truenas-permisos](docs/03-truenas-permisos.md) |
| Acceso remoto | OpenVPN con LDAPS y filtrado por grupo | [04-vpn-ldaps](docs/04-vpn-ldaps.md) |
| Seguridad | LAPS, BitLocker + TPM, CA interna | [05-laps-bitlocker](docs/05-laps-bitlocker.md) |
| Contenedores | Docker, Portainer, Uptime Kuma | [06-docker-portainer](docs/06-docker-portainer.md) |
| Proxy inverso | Nginx Proxy Manager, certificados internos y HTTPS | [07-proxy-inverso-certificados.md](docs/07-proxy-inverso-certificados.md) |
| Gestor contraseñas | VaultWarden, Gestor de contraseñas | [09-VaultWarden.md](docs/09-VaultWarden.md) |
| Sincronizar con Azure | Sincronizar AD con Azure | [10-Sincronizacion-AD-Azure.md](docs/10-Sincronizacion-AD-Azure.md) |
| Registrar Grafana | Registrar la aplicación Grafana en Entra ID | [11-Crear-grafana-entra-id.md](docs/11-Crear-grafana-entra-id.md) |
| Instalar y configurar Grafana | Instalar y configurar OAuth grafana | [12-Instalar-configurar-grafana.md](docs/12-Instalar-configurar-grafana.md) |
| Configurar paneles | Configurar datos en Grafana | [13-obtener-datos-grafana.md](docs/13-obtener-datos-grafana.md) |
| Intune inicio | Configurar Intune | [14-inicio-intune.md](docs/14-inicio-intune.md) |
| Despliegue a través del cloud | Autopilot Cloud | [15-Autopilot-cloud.md](docs/15-Autopilot-cloud.md) |
| Despliegue Híbrido | Despliegue Automático | [16-autopilot-hibrido.md](docs/16-autopilot-hibrido.md) |

## Incidencias resueltas

Registro de problemas reales con su diagnóstico y solución: [incidencias](docs/incidencias.md).

## Hoja de ruta

- [x] Red segmentada, VPN y CA interna
- [x] Dominio, LAPS, BitLocker y permisos
- [x] Docker, Portainer y monitorización con alertas
- [x] Reverse proxy con certificados de la CA interna
- [x] Gestor contraseñas VaultWarden
- [x] Sincronización con Entra ID
- [x] Intune. Configuración inicial y enrolar equipos
- [x] Intune. Autopilot.
- [x] Intune. Autopilot. Despliegue automático.
- [ ] Automatización con Ansible


## Aviso

Este repositorio no incluye contraseñas, claves privadas, certificados ni perfiles de VPN. Los datos sensibles están sustituidos por marcadores como `<contraseña>`.

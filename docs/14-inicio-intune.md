# Infraestructura de administración híbrida con Microsoft Intune

**Estado:** `operativo` | **Última revisión:** `15/12/2026`

## Objetivo

Administrar desde Microsoft Intune un equipo Windows del dominio local `lechus.priv`, conservando Active Directory y las GPO existentes. Se ha validado la unión híbrida con Microsoft Entra ID, la inscripción automática MDM, una directiva de cumplimiento y el despliegue de OpenVPN Connect.

## Arquitectura general

**Active Directory local (`lechus.priv`) → Microsoft Entra Connect → Microsoft Entra ID → Microsoft Intune → E003**

El equipo mantiene la unión al dominio local y recibe administración MDM desde la nube. La GPO activa la inscripción y los grupos de seguridad delimitan los dispositivos piloto.

## Tecnologías utilizadas

- Active Directory Domain Services
- Microsoft Entra Connect Sync
- Microsoft Entra ID
- Microsoft Intune
- Directivas de grupo (GPO)
- Windows 11 y Proxmox
- pfSense
- Microsoft Store, WinGet e Intune Management Extension

## Componentes y configuración

| Dato | Valor |
|---|---|
| Máquina / contenedor | E003, Windows en Proxmox (equipo piloto) |
| VLAN | Red de clientes; VLAN 20 según la segmentación del laboratorio |
| IP | Asignación de la red de clientes; dirección concreta no documentada |
| Nombre DNS | `E003.lechus.priv` |
| Puertos | HTTPS/TCP 443 hacia servicios Microsoft; otros destinos según requisitos oficiales de Intune y Entra |
| Servicios relacionados | AD DS, Entra Connect Sync, Entra ID, Intune, pfSense |
| Grupos | `GS_Intune_Auto` (usuarios), `GS_Intune_Equipos_Roll` (equipos piloto) |

## Requisitos previos

- Active Directory local `lechus.priv` y sincronización mediante Microsoft Entra Connect.
- SCP y unión híbrida de Microsoft Entra configurados.
- Cuenta `IT` sincronizada, con UPN válido en Entra ID.
- Inscripción automática MDM habilitada para `GS_Intune_Auto`.
- Conectividad HTTPS del cliente hacia los servicios de Microsoft.
- Licencias: durante la prueba se utilizaron evaluaciones de Entra ID P2 e Intune Plan 1 Device. **Revisar el derecho de uso para inscripción por credenciales de usuario antes de reproducir el escenario en producción**.

## Integración con Active Directory y Microsoft Entra ID

#### 1. Configuración de la unión híbrida

En Microsoft Entra Connect, se utiliza la **Configurar opciones de dispositivo → Configurar unión híbrida de Microsoft Entra ID**, seleccionar el bosque `lechus.priv` y configurar el SCP. La autenticación del entorno utiliza sincronización de hash de contraseñas (PHS).
##### 1.1 Configuración de la unión híbrida

![Conf-hibr-1](../img/intune/03.png)
---
![Conf-hibr-2](../img/intune/04.png)
---
![Conf-hibr-3](../img/intune/05.png)
---
![Conf-hibr-4](../img/intune/06.png)
---
En E003 se comprueba:

```cmd
dsregcmd /status
```

Resultado final: `DomainJoined: YES`, `AzureAdJoined: YES` y autenticación del dispositivo correcta.

![Conf-hibr-5](../img/intune/07.png)

#### 2. Sincronización del objeto E003

El objeto E003 se encuentra en `OU=Equipo lugar 1`, incluida en la sincronización de Entra Connect. Para actualizar los objetos del directorio se utilizó:

```powershell
Import-Module ADSync
Get-ADSyncScheduler
Start-ADSyncSyncCycle -PolicyType Initial
```

Esperar a que `SyncCycleInProgress` pasase a `False` y comprobé de nuevo el registro híbrido.

![Conf-hibr-5](../img/intune/08.png)

#### 3. Corrección del UPN y obtención del PRT

Para mantener una identidad coherente entre AD y Entra ID, se configura un sufijo UPN verificado para la cuenta piloto IT.

Se añade el sufijo UPN alternativo en **Dominios y confianzas de Active Directory**, cambiar únicamente el UPN del usuario piloto IT y ejecuté:

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```
![Conf-hibr-4](../img/intune/01.png)
---
![Conf-hibr-4](../img/intune/02.png)

Tras cerrar sesión y volver a iniciar sesión como IT, comprobé desde CMD sin elevar:

```cmd
whoami /upn
dsregcmd /status
```

Resultado: UPN coincidente y `AzureAdPrt: YES`.

![Conf-hibr-4](../img/intune/08.png)


## Inscripción automática mediante GPO

#### 4. Inscripción automática MDM

En Intune configuré **Dispositivos → Inscripción → Windows → Inscripción automática**:

- `MDM user scope`: **Algunos**, grupo `GS_Intune_Auto`.
- `WIP user scope`: **Ninguno**.

![Conf-hibr-4](../img/intune/10.png)


En Active Directory se crea la GPO `GPO_Intune_AutoRoll`, vinculada a `OU=Equipo lugar 1`:

**Configuración del equipo → Directivas → Plantillas administrativas → Componentes de Windows → MDM → Habilitar la inscripción automática de MDM mediante las credenciales predeterminadas de Microsoft Entra**.

Se habilita con **Credencial de usuario**. Para limitar la prueba, el grupo `GS_Intune_Equipos_Roll` contiene `E003$` y dispone de **Leer** y **Aplicar directiva de grupo**; **Usuarios autenticados** conserva únicamente **Leer**.

```cmd
gpupdate /force
gpresult /r /scope computer
```

![Conf-hibr-4](../img/intune/09.png)

Validación del filtrado de seguridad y la pertenencia del equipo al grupo piloto. Después de comprobar la tarea de inscripción en `Microsoft\Windows\EnterpriseMgmt` y el dispositivo aparece administrado en Intune.

## Cumplimiento de dispositivos

#### 5. Directiva de cumplimiento

crear `COMP_Windows11_LECHUS` para Windows 10 y posteriores, asignada a `GS_Intune_Equipos_Roll`, sin filtros ni exclusiones, con versión mínima `10.0.22000.0`. E003 mostró compilación 22621.

La directiva se asigna al equipo y se validó como **Conforme**. También quedó conforme la directiva predeterminada de cumplimiento.

![Conf-hibr-4](../img/intune/11.png)

## Despliegue de aplicaciones

#### 6. Despliegue de aplicaciones

**OpenVPN Connect:** se añadeí desde **Microsoft Store (nueva)** y se asigna como **Requerido** al grupo piloto. Intune informa **Instalado** para E003.


## Comunicaciones y firewall

| Origen | Destino | Puerto | Motivo |
|---|---|---|---|
| E003 / red de clientes | Servicios Microsoft Entra e Intune | TCP 443 | Registro, autenticación, sincronización y políticas |
| E003 / red de clientes | Microsoft Store y distribución de contenido | Según endpoints oficiales | Instalación de aplicaciones del catálogo |
| E003 / red de clientes | Controladores de dominio y DNS internos | Según reglas existentes de AD | Inicio de sesión, DNS y aplicación de GPO |

No se crea una apertura indiscriminada de la VLAN de clientes hacia la de servidores. Los endpoints y puertos exactos de Microsoft deben validarse según el servicio y las reglas de pfSense existentes.

## Validación

- En E003, `dsregcmd /status` muestra `AzureAdJoined: YES`, `DomainJoined: YES` y, en la sesión IT, `AzureAdPrt: YES`.
- `gpresult /r /scope computer` incluye `GPO_Intune_AutoRoll` entre las directivas aplicadas.
- En Intune, E003 aparece como dispositivo **corporativo** y **administrado por Intune**.
- `COMP_Windows11_LECHUS` y la directiva predeterminada aparecen **Conforme**.
- OpenVPN Connect aparece **Instalado** para E003.

![Conf-hibr-4](../img/intune/13.png)

---

![Conf-hibr-4](../img/intune/14.png)
  
## Problemas encontrados

Sección reservada para documentar incidencias relevantes en futuras revisiones.

## Seguridad y mantenimiento

- **Copias de seguridad:** mantener copias de las GPO, configuración de Entra Connect y documentación de las políticas. Frecuencia pendiente de definir.
- **Actualizaciones:** revisar cambios en licencias, conectores, versiones de Windows, políticas y aplicaciones distribuidas.
- **Monitorización:** revisar en Intune la última sincronización, cumplimiento y estados de instalación; integración con Uptime Kuma no configurada para este servicio.
- **Seguridad:** no publicar tokens, contraseñas ni certificados privados. Revisar la fecha de fin de evaluación de Entra ID P2 indicada en el portal: **15 de enero de 2027**.

## Referencias

- [Inscripción automática mediante GPO](https://learn.microsoft.com/es-es/windows/client-management/enroll-a-windows-10-device-automatically-using-group-policy)
- [Diagnóstico de inscripción MDM](https://learn.microsoft.com/en-us/windows/client-management/mdm-diagnose-enrollment)
- [Dominios no enrutables y sufijos UPN](https://learn.microsoft.com/es-es/microsoft-365/enterprise/prepare-a-non-routable-domain-for-directory-synchronization?view=o365-worldwide)
- [Directivas de cumplimiento de Intune](https://learn.microsoft.com/es-es/intune/device-security/compliance/create-policy)
- [Aplicaciones Microsoft Store en Intune](https://learn.microsoft.com/es-es/intune/app-management/deployment/add-microsoft-store)
- [Aplicaciones Win32 en Intune](https://learn.microsoft.com/es-es/intune/app-management/deployment/add-win32)

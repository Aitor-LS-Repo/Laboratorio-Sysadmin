## Microsoft Intune: inscripción y administración híbrida de equipos

Estado: operativo en laboratorio (E003); ampliación en pruebas  
Última revisión: 2026-12-15

### Objetivo

Administrar desde Microsoft Intune un equipo Windows del dominio local `lechus.priv`, conservando Active Directory y las GPO existentes. Se ha validado la unión híbrida con Microsoft Entra ID, la inscripción automática MDM, una directiva de cumplimiento y el despliegue de OpenVPN Connect.

### Dónde vive

| Dato | Valor |
|---|---|
| Máquina / contenedor | E003, Windows en Proxmox (equipo piloto) |
| VLAN | Red de clientes; VLAN 20 según la segmentación del laboratorio |
| IP | Asignación de la red de clientes; dirección concreta no documentada |
| Nombre DNS | `E003.lechus.priv` |
| Puertos | HTTPS/TCP 443 hacia servicios Microsoft; otros destinos según requisitos oficiales de Intune y Entra |
| Servicios relacionados | AD DS, Entra Connect Sync, Entra ID, Intune, pfSense |
| Grupos | `GS_Intune_Auto` (usuarios), `GS_Intune_Equipos_Roll` (equipos piloto) |

### Requisitos previos

- Active Directory local `lechus.priv` y sincronización mediante Microsoft Entra Connect.
- SCP y unión híbrida de Microsoft Entra configurados.
- Cuenta `IT` sincronizada, con UPN válido en Entra ID.
- Inscripción automática MDM habilitada para `GS_Intune_Auto`.
- Conectividad HTTPS del cliente hacia los servicios de Microsoft.
- Licencias: durante la prueba se utilizaron evaluaciones de Entra ID P2 e Intune Plan 1 Device. **Revisar el derecho de uso para inscripción por credenciales de usuario antes de reproducir el escenario en producción**.

### Instalación y configuración

#### 1. Configuración de la unión híbrida

En Microsoft Entra Connect, utilicé **Configurar opciones de dispositivo → Configurar unión híbrida de Microsoft Entra ID**, seleccioné el bosque `lechus.priv` y configuré el SCP. La autenticación del entorno utiliza sincronización de hash de contraseñas (PHS).

En E003 comprobé:

```cmd
dsregcmd /status
```

Resultado final: `DomainJoined: YES`, `AzureAdJoined: YES` y autenticación del dispositivo correcta.

#### 2. Sincronización del objeto E003

Inicialmente el registro híbrido devolvía `0x801c03f3` (`error_missing_device`). Verifiqué que E003 existía en `OU=Equipo lugar 1` y que la sincronización no excluía esa OU. En el servidor Entra Connect ejecuté:

```powershell
Import-Module ADSync
Get-ADSyncScheduler
Start-ADSyncSyncCycle -PolicyType Initial
```

Esperé a que `SyncCycleInProgress` pasase a `False` y comprobé de nuevo el registro híbrido.

#### 3. Corrección del UPN y obtención del PRT

El usuario local utilizaba `it@lechus.priv`, mientras que Entra ID utilizaba `it@aitorls86hotmail.onmicrosoft.com`. Los eventos de autenticación mostraban `AADSTS90002: Tenant 'lechus.priv' not found`.

Añadí el sufijo UPN alternativo en **Dominios y confianzas de Active Directory**, cambié únicamente el UPN del usuario piloto IT y ejecuté:

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

Tras cerrar sesión y volver a iniciar sesión como IT, comprobé desde CMD sin elevar:

```cmd
whoami /upn
dsregcmd /status
```

Resultado: UPN coincidente y `AzureAdPrt: YES`.

#### 4. Inscripción automática MDM

En Intune configuré **Dispositivos → Inscripción → Windows → Inscripción automática**:

- `MDM user scope`: **Algunos**, grupo `GS_Intune_Auto`.
- `WIP user scope`: **Ninguno**.

En Active Directory creé la GPO `GPO_Intune_AutoRoll`, vinculada a `OU=Equipo lugar 1`:

**Configuración del equipo → Directivas → Plantillas administrativas → Componentes de Windows → MDM → Habilitar la inscripción automática de MDM mediante las credenciales predeterminadas de Microsoft Entra**.

La habilité con **Credencial de usuario**. Para limitar la prueba, el grupo `GS_Intune_Equipos_Roll` contiene `E003$` y dispone de **Leer** y **Aplicar directiva de grupo**; **Usuarios autenticados** conserva únicamente **Leer**.

```cmd
gpupdate /force
gpresult /r /scope computer
```

La GPO inicialmente figuraba como **Denegado (Seguridad)**. Revisé el filtrado y reinicié E003 para actualizar la pertenencia a grupos. Después comprobé la tarea de inscripción en `Microsoft\Windows\EnterpriseMgmt` y el dispositivo apareció administrado en Intune.

#### 5. Directiva de cumplimiento

Creé `COMP_Windows11_LECHUS` para Windows 10 y posteriores, asignada a `GS_Intune_Equipos_Roll`, sin filtros ni exclusiones, con versión mínima `10.0.22000.0`. E003 mostró compilación 22621.

La directiva pasó de **No aplicable** a **Conforme** tras comprobar la asignación y sincronizar. También quedó conforme la directiva predeterminada de cumplimiento.

#### 6. Despliegue de aplicaciones

**OpenVPN Connect:** lo añadí desde **Microsoft Store (nueva)** y lo asigné como **Requerido** al grupo piloto. Intune informó **Instalado** para E003. No se ha desplegado todavía el perfil VPN de pfSense.

**VLC:** la aplicación de Store con identificador `XPDM1ZW6815MQM` no pudo resolverse desde `msstore`; `AppWorkload.log` mostró `Found 0 app packages`. El catálogo `winget` sí localizó `VideoLAN.VLC`. Preparé `vlc-3.0.24-win64.intunewin` a partir del MSI, pero su instalación final como Win32 aún no está validada.

### Reglas de firewall necesarias

| Origen | Destino | Puerto | Motivo |
|---|---|---|---|
| E003 / red de clientes | Servicios Microsoft Entra e Intune | TCP 443 | Registro, autenticación, sincronización y políticas |
| E003 / red de clientes | Microsoft Store y distribución de contenido | Según endpoints oficiales | Instalación de aplicaciones del catálogo |
| E003 / red de clientes | Controladores de dominio y DNS internos | Según reglas existentes de AD | Inicio de sesión, DNS y aplicación de GPO |

No se creó una apertura indiscriminada de la VLAN de clientes hacia la de servidores. Los endpoints y puertos exactos de Microsoft deben validarse según el servicio y las reglas de pfSense existentes.

### Cómo compruebo que funciona

- En E003, `dsregcmd /status` muestra `AzureAdJoined: YES`, `DomainJoined: YES` y, en la sesión IT, `AzureAdPrt: YES`.
- `gpresult /r /scope computer` incluye `GPO_Intune_AutoRoll` entre las directivas aplicadas.
- En Intune, E003 aparece como dispositivo **corporativo** y **administrado por Intune**.
- `COMP_Windows11_LECHUS` y la directiva predeterminada aparecen **Conforme**.
- OpenVPN Connect aparece **Instalado** para E003.
- **Prueba negativa pendiente:** validar el comportamiento de una asignación dirigida a un grupo sin E003, sin alterar las directivas operativas.

### Problemas encontrados

- **`0x801c03f3 / error_missing_device`:** faltaba completar la sincronización del objeto de dispositivo.
- **`AzureAdPrt: NO` y `AADSTS90002`:** discrepancia entre sufijo UPN local no enrutable y UPN de Entra; corregida en el usuario piloto.
- **GPO denegada por seguridad:** revisión de permisos del grupo de equipos y actualización del contexto de seguridad tras reinicio.
- **Cumplimiento «No aplicable»:** se revisaron asignación, grupo, requisito de versión y sincronización; estado final conforme.
- **VLC desde Store:** paquete no encontrado en `msstore`; se preparó alternativa Win32, aún pendiente de validar.

Los diagnósticos se consultaron en `Microsoft-Windows-AAD/Operational`, `User Device Registration/Admin`, `DeviceManagement-Enterprise-Diagnostics-Provider/Admin` y `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs`.

### Mantenimiento

- **Copias de seguridad:** mantener copias de las GPO, configuración de Entra Connect y documentación de las políticas. Frecuencia pendiente de definir.
- **Actualizaciones:** revisar cambios en licencias, conectores, versiones de Windows, políticas y aplicaciones distribuidas.
- **Monitorización:** revisar en Intune la última sincronización, cumplimiento y estados de instalación; integración con Uptime Kuma no configurada para este servicio.
- **Seguridad:** no publicar tokens, contraseñas ni certificados privados. Revisar la fecha de fin de evaluación de Entra ID P2 indicada en el portal: **15 de enero de 2027**.
- **Pendientes:** validar VLC Win32, distribución del perfil OpenVPN y posible ampliación del piloto. Autopilot Self-Deploying no forma parte de la implementación terminada.

### Referencias

- [Inscripción automática mediante GPO](https://learn.microsoft.com/es-es/windows/client-management/enroll-a-windows-10-device-automatically-using-group-policy)
- [Diagnóstico de inscripción MDM](https://learn.microsoft.com/en-us/windows/client-management/mdm-diagnose-enrollment)
- [Dominios no enrutables y sufijos UPN](https://learn.microsoft.com/es-es/microsoft-365/enterprise/prepare-a-non-routable-domain-for-directory-synchronization?view=o365-worldwide)
- [Directivas de cumplimiento de Intune](https://learn.microsoft.com/es-es/intune/device-security/compliance/create-policy)
- [Aplicaciones Microsoft Store en Intune](https://learn.microsoft.com/es-es/intune/app-management/deployment/add-microsoft-store)
- [Aplicaciones Win32 en Intune](https://learn.microsoft.com/es-es/intune/app-management/deployment/add-win32)

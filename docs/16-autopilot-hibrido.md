# Windows Autopilot: despliegue automatizado híbrido de equipos

**Estado:** `Operativo | Despliegue híbrido validado`  
**Última revisión:** 22/12/2026

## Objetivo

Automatizar el aprovisionamiento de Windows 11 en el laboratorio LECHUS mediante Windows Autopilot y Microsoft Intune, manteniendo la unión al dominio local `lechus.priv` y el registro híbrido en Microsoft Entra ID.

El objetivo es registrar previamente la identidad del dispositivo y dejar que el proceso **User-Driven** realice la configuración inicial, la unión al dominio, la inscripción MDM y la aplicación de directivas y aplicaciones, con intervención mínima del usuario.

## Arquitectura general

### Autopilot híbrido automatizado

1. Se prepara una VM Windows 11 en Proxmox con identidad SMBIOS única.
2. Se obtiene su hardware hash y se importa en Windows Autopilot.
3. El objeto de Autopilot se incorpora a `GS_Autopilot_Hybrid`.
4. Intune le asigna `Autopilot_Hybrid_LECHUS` y `ESP_AUTOPILOT_HYBRID_LECHUS`.
5. Durante OOBE, el usuario inicia sesión con su identidad corporativa.
6. Intune envía la solicitud Offline Domain Join (ODJ) al conector de DC01.
7. El conector crea la cuenta de equipo en `OU=Equipos_Nuevos,DC=lechus,DC=priv`.
8. Windows se incorpora a `lechus.priv`, completa el registro híbrido en Entra y se inscribe en Intune.
9. Se aplican las directivas, las evaluaciones de cumplimiento y las aplicaciones asignadas.
10. Finalizado el aprovisionamiento, el usuario accede al equipo.

```text
Windows 11 / Proxmox (VLAN 20)
         |
         | OOBE + hardware registrado
         v
Windows Autopilot ----> Microsoft Entra ID
         |                   |
         v                   |
Microsoft Intune <-----------+
         |
         | Perfil híbrido + ESP + directiva de dominio
         v
Intune Connector ODJ (DC01, VLAN 10)
         |
         v
Active Directory: lechus.priv
         |
         v
OU=Equipos_Nuevos -> Unión híbrida -> Administración Intune
```

## Tecnologías utilizadas

- Proxmox VE, QEMU y Windows 11 Pro.
- UEFI/OVMF, TPM 2.0 y controladores VirtIO.
- Active Directory Domain Services y DNS en DC01.
- Microsoft Entra ID y Microsoft Entra Connect Sync.
- Microsoft Intune y Windows Autopilot User-Driven.
- Intune Connector for Active Directory (ODJ).
- Enrollment Status Page (ESP).
- Directivas de configuración, cumplimiento y aplicaciones administradas.

## Dónde vive

| Dato | Valor |
|---|---|
| Hipervisor | Proxmox VE |
| Cliente | VM Windows 11 Pro, VLAN 20 (`192.168.20.0/24`) |
| Servidores | VLAN 10 (`192.168.10.0/24`) |
| Dominio | `lechus.priv` |
| Controlador de dominio y DNS | `DC01`, `192.168.10.2` |
| OU de destino | `OU=Equipos_Nuevos,DC=lechus,DC=priv` |
| Conector | Intune Connector for Active Directory en DC01 |
| Cuenta administrada | `msaODJkAUKQ$` |
| Grupo | `GS_Autopilot_Hybrid` |
| Perfil | `Autopilot_Hybrid_LECHUS` |
| ESP | `ESP_AUTOPILOT_HYBRID_LECHUS` |
| Directiva de cumplimiento | `COMP_Windows11_LECHUS` |
| Equipo de validación final | `LECHUS-xUyja07p` |
| Número de serie de la prueba final | `LECHUS-AP-H011` |

## Requisitos previos

- Active Directory y sincronización de identidades con Microsoft Entra operativos.
- Licencias y permisos adecuados de Intune y Microsoft Entra para los usuarios que realizan la inscripción.
- Inscripción automática MDM habilitada para el usuario o grupo piloto.
- Conector ODJ instalado, registrado y activo.
- Cuenta del conector con permisos para crear equipos en la OU de destino.
- Conectividad a Internet y al controlador de dominio desde VLAN 20.
- Dispositivo registrado en Autopilot y perfil híbrido asignado antes de iniciar OOBE.
- OU de equipos incluida en el ámbito de sincronización de Entra Connect cuando se utiliza filtrado por OU.

## Instalación y configuración

Se documentan los pasos de configuración y validación, sin detallar las incidencias de las pruebas.

### 1. Preparar licencias e inscripción automática

1. En **Microsoft 365 Admin Center → Usuarios activos**, comprobar las licencias del usuario de prueba.
2. En **Intune → Dispositivos → Inscripción → Windows → Inscripción automática**, establecer el ámbito MDM en **Todos** o **Algunos** con un grupo que contenga al usuario de inscripción.
3. Comprobar que el usuario puede autenticarse en Microsoft Entra y que Entra Connect sincroniza correctamente las identidades.
4. Para las pruebas User-Driven, utilizar un usuario autorizado y con licencia adecuada; no necesita ser administrador de Intune.

### 2. Instalar y registrar el conector ODJ

1. En **Intune → Dispositivos → Inscripción → Windows → Conector de Intune para Active Directory**, descargar el conector.
2. Instalarlo en `DC01` y completar su registro en Intune.
3. Comprobar que aparece como **Activo**.
4. Verificar la cuenta administrada `msaODJkAUKQ$` y sus permisos de creación de objetos de equipo en `Equipos_Nuevos`.
5. Mantener una versión admitida del conector. Las versiones anteriores a `6.2501.2000.5` están retiradas según la documentación de Microsoft; verificar la versión real del componente antes de actualizarlo.

### 3. Preparar la máquina virtual

| Parámetro | Configuración de prueba |
|---|---|
| Sistema | Windows 11 Pro |
| Firmware | OVMF / UEFI |
| TPM | 2.0 |
| CPU | 4 núcleos |
| RAM inicial | 4 GB |
| Disco | 50 GB |
| Red | VirtIO, VLAN 20 |

En **Proxmox → VM → Opciones → SMBIOS settings (type 1)**, establecer un UUID y número de serie únicos para cada VM. Mantener estable la identidad hardware después del registro.

### 4. Obtener e importar el hardware hash

En PowerShell con permisos de administrador:

```powershell
Set-ExecutionPolicy -Scope Process RemoteSigned
Install-Script -Name Get-WindowsAutopilotInfo -Force
Get-WindowsAutopilotInfo -OutputFile C:\AutopilotHWID.csv
```

En **Intune → Dispositivos → Inscripción → Windows → Dispositivos Windows Autopilot → Importar**, cargar `AutopilotHWID.csv` y esperar a que el dispositivo aparezca registrado.

### 5. Crear el grupo híbrido

1. En **Microsoft Entra → Grupos → Nuevo grupo**, crear un grupo de seguridad `GS_Autopilot_Hybrid`.
2. Utilizar pertenencia **Asignada** para el piloto.
3. Incorporar el dispositivo Autopilot importado.
4. Comprobar la pertenencia antes de comenzar OOBE.

### 6. Crear y asignar el perfil Autopilot

En **Intune → Dispositivos → Inscripción → Windows → Perfiles de implementación de Windows Autopilot**:

| Parámetro | Valor |
|---|---|
| Nombre | `Autopilot_Hybrid_LECHUS` |
| Modo | Controlado por el usuario (User-Driven) |
| Tipo de unión | Microsoft Entra híbrido |
| Grupo incluido | `GS_Autopilot_Hybrid` |

Guardar y comprobar que el dispositivo aparece con **Estado del perfil: Asignado**.

### 7. Crear la directiva de unión al dominio

En **Intune → Dispositivos → Configuración → Crear directiva**, seleccionar Windows 10 y posteriores y la plantilla **Unión al dominio**.

| Parámetro | Valor |
|---|---|
| Dominio | `lechus.priv` |
| OU | `OU=Equipos_Nuevos,DC=lechus,DC=priv` |
| Grupo incluido | `GS_Autopilot_Hybrid` |

La directiva permite a Intune preparar la unión mediante el conector ODJ.

### 8. Configurar la página de estado de inscripción

Se utiliza `ESP_AUTOPILOT_HYBRID_LECHUS`, asignada al grupo híbrido.

| Parámetro observado | Valor |
|---|---|
| Mostrar progreso de aplicaciones y perfiles | Sí |
| Tiempo máximo | 60 minutos |
| Mensaje personalizado | Sí |
| Recopilación de registros | Sí |
| Mostrar durante OOBE | Sí |
| Bloquear hasta completar perfiles y aplicaciones | Sí |
| Permitir restablecimiento ante errores | Sí |
| Permitir continuar ante errores | Sí |

**Nota:** las aplicaciones obligatorias y las actualizaciones pueden aumentar la duración de la ESP. Se recomienda probar las aplicaciones y revisar los elementos que bloquean el acceso antes de ampliar el despliegue.

### 9. Directivas de cumplimiento

La directiva `COMP_Windows11_LECHUS` se creó para Windows 10 y posteriores.

- Grupo existente: `GS_Intune_Equipos_Roll`.
- Para evaluar también los dispositivos del despliegue híbrido, incluir `GS_Autopilot_Hybrid` en las asignaciones y comprobar la recepción de la directiva.
- Los requisitos concretos (TPM, BitLocker, Secure Boot, etc.) dependen de los ajustes realmente habilitados en la directiva; no se dan por configurados sin comprobarlos.

La evaluación predeterminada de Intune puede mostrar `65001 (No aplicable)` en «Tiene una directiva de cumplimiento asignada», aunque el estado general del dispositivo aparezca como **Compatible**. Son indicadores diferentes y deben revisarse por separado.

### 10. Aplicaciones

Desde **Intune → Aplicaciones → Todas las aplicaciones → Propiedades → Asignaciones**:

1. Asignar las aplicaciones al grupo correspondiente.
2. Seleccionar **Requerido** cuando deban instalarse automáticamente.
3. Comprobar el contexto de instalación, comando silencioso, requisitos y regla de detección.
4. Verificar el estado de instalación en el dispositivo.

En las pruebas se trabajó con 7-Zip y OpenVPN. La instalación efectiva de cada aplicación debe comprobarse en el inventario de Intune; no se considera validada únicamente por estar asignada.

### 11. Desplegar Windows 11 desde OOBE

1. Instalar o restablecer Windows 11 hasta la experiencia de configuración inicial (OOBE).
2. Confirmar la conectividad de red y que el perfil de Autopilot ya figura como **Asignado**.
3. En Proxmox, si falta el controlador de red VirtIO, abrir CMD con `Shift + F10` y ejecutar (ajustando la letra de la ISO):

   ```cmd
   pnputil /add-driver "D:\NetKVM\w11\amd64\*.inf" /install
   ipconfig
   ```

4. Iniciar sesión con las credenciales corporativas autorizadas.
5. Esperar las fases de configuración del dispositivo y de la cuenta en la ESP.
6. Permitir que Intune aplique la unión al dominio, las directivas y las aplicaciones.
7. Acceder al escritorio al terminar el proceso.

## Reglas de firewall necesarias

| Origen | Destino | Servicios | Finalidad |
|---|---|---|---|
| VLAN 20 | Microsoft Autopilot, Entra e Intune | HTTPS y endpoints oficiales | Perfil, autenticación e inscripción |
| DC01 / conector | Servicios Intune | HTTPS y endpoints oficiales | Solicitudes ODJ |
| VLAN 20 | DC01 | DNS, Kerberos, LDAP, RPC y otros servicios AD necesarios | Unión al dominio y autenticación |
| Conector en DC01 | Active Directory | Servicios AD necesarios | Creación de objetos de equipo |

Las aperturas concretas deben ajustarse a los requisitos oficiales y a las reglas existentes de pfSense; no se presuponen cambios de firewall no verificados.

## Cómo compruebo que funciona

### Validación del despliegue híbrido

| Comprobación | Resultado |
|---|---|
| Dispositivo registrado en Autopilot | Confirmado |
| Grupo `GS_Autopilot_Hybrid` | Confirmado |
| Perfil `Autopilot_Hybrid_LECHUS` asignado | Confirmado |
| Conector ODJ activo | Confirmado |
| Solicitud ODJ descargada | Confirmado en los registros del conector |
| Cuenta de equipo creada en Active Directory | Confirmado durante las pruebas |
| Tipo de unión en Microsoft Entra | `Microsoft Entra hybrid joined` |
| Administración MDM | Microsoft Intune |
| Estado general de cumplimiento | Compatible en la última captura |
| Despliegue completo | Validado definitivamente por el responsable del laboratorio |

### Equipo utilizado en la validación final

| Propiedad | Valor |
|---|---|
| Nombre | `LECHUS-xUyja07p` |
| Fabricante | `LECHUS` |
| Modelo | `Autopilot-VM` |
| Número de serie | `LECHUS-AP-H011` |
| Grupo | `GS_Autopilot_Hybrid` |
| Tipo de combinación | `Microsoft Entra hybrid joined` |
| MDM | Microsoft Intune |
| Compatible | Sí |

### Active Directory

Desde DC01:

```powershell
Get-ADComputer -Identity "NOMBRE-EQUIPO" |
    Select-Object Name, DistinguishedName
```

Comprobar que el objeto existe en el dominio y que su ubicación es la esperada.

### Microsoft Entra ID

En **Entra → Dispositivos → Todos los dispositivos**, comprobar que el dispositivo aparece habilitado y con **Tipo de combinación: Microsoft Entra hybrid joined**.

### Windows

En el equipo cliente:

```cmd
dsregcmd /status
```

Valores esperados:

```text
AzureAdJoined : YES
DomainJoined  : YES
DomainName    : lechus.priv
```

### Microsoft Intune

En **Intune → Dispositivos → Windows**, comprobar la administración MDM, sincronización, directivas, cumplimiento y aplicaciones instaladas.

## Seguridad

- Gestión de usuarios y equipos desde Active Directory y Microsoft Entra.
- Cuenta administrada del conector con permisos limitados sobre la OU de destino.
- Segmentación de clientes y servidores mediante VLAN.
- Asignación de perfiles, directivas y aplicaciones por grupos.
- Supervisión del cumplimiento de los dispositivos desde Intune.
- Uso de identidades SMBIOS únicas para cada VM de pruebas.
- Comprobación de licencias, permisos y ámbito MDM de los usuarios que realizan el aprovisionamiento.

## Resultado

Se ha validado el despliegue automatizado híbrido de Windows 11 en el laboratorio .

El proceso integra Windows Autopilot, Microsoft Intune, Microsoft Entra ID y Active Directory para preparar nuevos equipos con una intervención manual mínima. El dispositivo de prueba aparece como **Microsoft Entra hybrid joined**, administrado por Intune y con estado general **Compatible**.

La prueba final de funcionamiento ha sido confirmada por el responsable del laboratorio. Las comprobaciones específicas de cada aplicación y de cada ajuste de cumplimiento se mantienen como validaciones independientes.

## Referencias

- [Windows Autopilot híbrido: flujo User-Driven](https://learn.microsoft.com/es-es/autopilot/tutorial/user-driven/hybrid-azure-ad-join-workflow)
- [Conector de Intune para Active Directory](https://learn.microsoft.com/es-es/autopilot/tutorial/user-driven/hybrid-azure-ad-join-intune-connector)
- [Permisos de la cuenta administrada y OU](https://learn.microsoft.com/es-es/autopilot/tutorial/user-driven/hybrid-azure-ad-join-computer-account-limit)
- [Perfil Autopilot híbrido](https://learn.microsoft.com/es-es/autopilot/tutorial/user-driven/hybrid-azure-ad-join-autopilot-profile)
- [Página de estado de inscripción](https://learn.microsoft.com/es-es/intune/device-enrollment/windows/setup-status-page)
- [Directivas de cumplimiento de Intune](https://learn.microsoft.com/es-es/intune/device-security/compliance/overview)
- [Solución de problemas de unión híbrida](https://learn.microsoft.com/es-es/entra/identity/devices/troubleshoot-hybrid-join-windows-current)

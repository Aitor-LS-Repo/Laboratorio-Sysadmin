# Windows Autopilot: despliegue de equipos
 
**Estado:** `Autopilot Cloud operativo` | **Última revisión:** `29/12/2026`
 
El escenario híbrido está documentado en [16-autopilot-hibrido](16-autopilot-hibrido.md).
 
## Objetivo
 
Incorporar Windows Autopilot al laboratorio LECHUS para preparar equipos Windows 11 mediante perfiles de implementación, identidad de Microsoft Entra ID y administración centralizada desde Microsoft Intune. Este documento cubre el despliegue nativo en la nube.
 
La finalidad es demostrar la automatización del aprovisionamiento de equipos y su integración con los servicios de identidad, políticas y distribución de aplicaciones del laboratorio.
 
## Arquitectura general
 
### Autopilot Cloud
 
1. Equipo Windows 11 registrado en Windows Autopilot mediante su identificador de hardware.
2. Perfil `AUTOPILOT_CLOUD_LECHUS` asignado al grupo `GS_Autopilot_Cloud`.
3. Durante la configuración inicial (OOBE), el equipo contacta con Microsoft y el usuario `IT` inicia sesión con su identidad de Entra ID.
4. El equipo se une directamente a Microsoft Entra ID y comienza su administración mediante Intune.
5. La página de estado de inscripción (ESP) procesa directivas y aplicaciones asignadas.
 
## Tecnologías utilizadas
 
- Proxmox VE y QEMU.
- Windows 11 Pro.
- Microsoft Entra ID y Microsoft Entra Connect Sync.
- Microsoft Intune Plan 1 (evaluación por usuario) y Microsoft Entra ID P2 (evaluación).
- Windows Autopilot, modalidad **User-Driven**.
- Página de estado de inscripción (Enrollment Status Page, ESP).
- Controladores VirtIO para almacenamiento y red de las máquinas virtuales.
 
## Dónde vive
 
| Dato | Valor |
|---|---|
| Hipervisor | Proxmox VE |
| Equipo de prueba Cloud | VM Windows 11, nombre observado `DESKTOP-VCEFU6Q` |
| Identificador Autopilot | Número de serie QEMU `SMBIOS_STRING_INDEX_0` |
| VLAN de clientes | VLAN 20, `192.168.20.0/24` |
| Grupo Cloud | `GS_Autopilot_Cloud` |
| Perfil Cloud | `AUTOPILOT_CLOUD_LECHUS` |
| ESP Cloud | `ESP_AUTOPILOT_CLOUD_LECHUS` |
 
## Requisitos previos
 
- Suscripción de Microsoft Intune y licencia por usuario asignada a `IT` para las pruebas User-Driven.
- Licenciamiento de Microsoft Entra ID Premium y permisos de administración correspondientes.
- Red con acceso a Internet para OOBE y servicios de Microsoft.
- Máquina Windows 11 compatible y registrada en Autopilot.
 
## Instalación y configuración
 
A continuación se recogen **los pasos necesarios para reproducir el despliegue**. La documentación se centra en la configuración y en las comprobaciones principales.
 
### Despliegue Autopilot Cloud
 
#### 1. Preparar licencias y la inscripción automática
 
1. En **Microsoft 365 Admin Center → Usuarios → Usuarios activos → IT → Licencias y aplicaciones**, asignar la licencia **Intune por usuario** y comprobar el licenciamiento de Entra ID Premium. No confundirla con **Intune Plan 1 Device**, destinada a escenarios de dispositivo.
2. En **Intune → Dispositivos → Inscripción → Windows → Inscripción automática**, habilitar el ámbito MDM para el usuario piloto `IT` mediante `GS_Intune_Auto` o el grupo de usuarios elegido.
3. En **Microsoft Entra → Dispositivos → Configuración de dispositivos**, comprobar que la cuenta piloto tiene permitido unir dispositivos a Microsoft Entra ID.
4. Preparar una VM Windows 11 Pro en Proxmox, con red de clientes **VLAN 20**, acceso a Internet y sin unión previa al dominio local. Mantener estable el hardware virtual tras registrar el identificador Autopilot.
 
#### 2. Obtener e importar el identificador de hardware
 
En la VM Windows, abrir **PowerShell como administrador** y ejecutar:
 
```powershell
Set-ExecutionPolicy -Scope Process RemoteSigned
Install-Script -Name Get-WindowsAutopilotInfo -Force
Get-WindowsAutopilotInfo -OutputFile C:\AutopilotHWID.csv
```
 
En **Intune → Dispositivos → Inscripción → Windows → Windows Autopilot → Dispositivos → Importar**, cargar `AutopilotHWID.csv` y esperar a que termine el registro. En LECHUS se registró una VM QEMU con el número de serie `SMBIOS_STRING_INDEX_0`.
 
> Para próximas máquinas virtuales conviene definir identificadores SMBIOS únicos y evitar duplicidades.
 

# Windows Autopilot: despliegue de equipos

**Estado:** `Autopilot Cloud validado parcialmente | Autopilot híbrido en configuración`  
**Última revisión:** `17/12/2026`

## Objetivo

Incorporar Windows Autopilot al laboratorio LECHUS para preparar equipos Windows 11 mediante perfiles de implementación, identidad de Microsoft Entra ID y administración centralizada desde Microsoft Intune. El proyecto contempla dos escenarios: despliegue nativo en la nube y despliegue híbrido con el dominio local `lechus.priv`.

La finalidad es demostrar la automatización del aprovisionamiento de equipos y su integración con los servicios de identidad, políticas y distribución de aplicaciones del laboratorio.

## Arquitectura general

### Autopilot Cloud

1. Equipo Windows 11 registrado en Windows Autopilot mediante su identificador de hardware.
2. Perfil `AUTOPILOT_CLOUD_LECHUS` asignado al grupo `GS_Autopilot_Cloud`.
3. Durante la configuración inicial (OOBE), el equipo contacta con Microsoft y el usuario `IT` inicia sesión con su identidad de Entra ID.
4. El equipo se une directamente a Microsoft Entra ID y comienza su administración mediante Intune.
5. La página de estado de inscripción (ESP) procesa directivas y aplicaciones asignadas.

### Autopilot híbrido (en configuración)

1. Perfil de Autopilot para unión híbrida, pendiente de crear.
2. Intune Connector for Active Directory instalado en `DC01`; registro y estado operativo pendientes de confirmar.
3. Creación automática de la cuenta del equipo en una OU del dominio `lechus.priv`, pendiente de configurar y validar.
4. Registro híbrido en Entra ID y administración desde Intune, pendientes de prueba de extremo a extremo.

## Tecnologías utilizadas

- Proxmox VE y QEMU.
- Windows 11 Pro.
- Microsoft Entra ID y Microsoft Entra Connect Sync.
- Microsoft Intune Plan 1 (evaluación por usuario) y Microsoft Entra ID P2 (evaluación).
- Windows Autopilot, modalidad **User-Driven**.
- Página de estado de inscripción (Enrollment Status Page, ESP).
- Active Directory Domain Services y directivas de grupo.
- Intune Connector for Active Directory (Offline Domain Join, ODJ).
- Controladores VirtIO para almacenamiento y red de las máquinas virtuales.

## Dónde vive

| Dato | Valor |
|---|---|
| Hipervisor | Proxmox VE |
| Equipo de prueba Cloud | VM Windows 11, nombre observado `DESKTOP-VCEFU6Q` |
| Identificador Autopilot | Número de serie QEMU `SMBIOS_STRING_INDEX_0` |
| VLAN de clientes | VLAN 20, `192.168.20.0/24` |
| VLAN de servidores | VLAN 10, `192.168.10.0/24` |
| Dominio local | `lechus.priv` |
| Controlador de dominio | `DC01` |
| Grupo Cloud | `GS_Autopilot_Cloud` |
| Perfil Cloud | `AUTOPILOT_CLOUD_LECHUS` |
| ESP Cloud | `ESP_AUTOPILOT_CLOUD_LECHUS` |
| Grupo híbrido previsto | `GS_Autopilot_Hybrid` |
| Conector híbrido | `ODJConnectorBootstrapper.exe`, instalado en DC01; inscripción pendiente de confirmar |

## Requisitos previos

- Dominio Active Directory `lechus.priv` y sincronización con Microsoft Entra ID operativos.
- Suscripción de Microsoft Intune y licencia por usuario asignada a `IT` para las pruebas User-Driven.
- Licenciamiento de Microsoft Entra ID Premium y permisos de administración correspondientes.
- Red con acceso a Internet para OOBE y servicios de Microsoft.
- Máquina Windows 11 compatible y registrada en Autopilot.
- Para el escenario híbrido: acceso a un controlador de dominio desde el dispositivo durante la unión, conector ODJ registrado y permisos delimitados sobre la OU de destino.

## Instalación y configuración

A continuación se recogen **los pasos necesarios para reproducir el despliegue**, diferenciando lo ya realizado en LECHUS de la parte híbrida aún pendiente. La documentación se centra en la configuración y en las comprobaciones principales, sin desarrollar incidencias.

### A. Despliegue Autopilot Cloud (realizado y probado)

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

#### 3. Crear el grupo de dispositivos

1. En **Microsoft Entra → Grupos → Todos los grupos → Nuevo grupo**, crear un grupo de **Seguridad** llamado `GS_Autopilot_Cloud`.
2. Seleccionar pertenencia **Asignada** para este piloto.
3. Abrir **Miembros → Agregar miembros** e incorporar el objeto del dispositivo Autopilot importado.
4. Verificar que el grupo contiene el equipo QEMU.

#### 4. Crear el perfil de implementación

En **Intune → Dispositivos → Inscripción → Windows → Windows Autopilot → Perfiles de implementación → Crear perfil → PC Windows**:

| Parámetro | Valor en LECHUS |
|---|---|
| Nombre | `AUTOPILOT_CLOUD_LECHUS` |
| Convertir todos los dispositivos de destino a Autopilot | No |
| Modo de implementación | Controlado por el usuario (User-Driven) |
| Tipo de unión | Microsoft Entra ID |
| Tipo de cuenta | Estándar |
| Términos y privacidad | Ocultar |
| Aprovisionamiento previo | No |
| Grupo incluido | `GS_Autopilot_Cloud` |

Guardar el perfil y comprobar en **Windows Autopilot → Dispositivos** que el estado pasa a **Asignado**. No iniciar OOBE antes de confirmar esta asignación.

#### 5. Crear la página de estado de inscripción (ESP)

En **Intune → Dispositivos → Inscripción → Windows → Página de estado de inscripción → Crear**:

1. Nombre: `ESP_AUTOPILOT_CLOUD_LECHUS`.
2. Activar **Mostrar el progreso de la configuración de aplicaciones y perfiles**.
3. Configurar un tiempo de espera de **60 minutos**, mensajes y recopilación de registros.
4. Activar el bloqueo de uso hasta completar las aplicaciones y políticas obligatorias; seleccionar **Todas** las aplicaciones requeridas para el piloto.
5. Asignar la ESP a `GS_Autopilot_Cloud` y crearla.

La ESP debe configurarse con aplicaciones ya probadas, porque una aplicación requerida que no finalice correctamente puede impedir que el usuario llegue al escritorio.

#### 6. Asignar las aplicaciones

En **Intune → Aplicaciones → Todas las aplicaciones → Aplicación → Propiedades → Asignaciones**:

1. Añadir `GS_Autopilot_Cloud` en **Requerido**.
2. Revisar el contexto de instalación, el comando silencioso, los requisitos y la regla de detección.
3. Guardar la asignación.
4. En la prueba se asignó inicialmente VLC como Win32. Posteriormente se sustituyó por 7-Zip; **el estado de instalación final de 7-Zip aún no está confirmado**.

#### 7. Iniciar OOBE y comprobar el despliegue

1. Con el perfil **Asignado**, arrancar Windows 11 desde una instalación nueva o restablecida hasta la configuración inicial (OOBE).
2. Seleccionar región y teclado si Windows los solicita.
3. Comprobar conexión a Internet. En la VM de Proxmox fue necesario cargar controladores VirtIO desde la ISO de controladores: almacenamiento `vioscsi\w11\amd64` y red `NetKVM\w11\amd64`.
4. Iniciar sesión con la cuenta `IT` de Microsoft Entra ID.
5. Esperar a la ESP y revisar las fases de preparación del dispositivo, configuración del dispositivo y configuración de la cuenta.
6. Tras acceder al escritorio, ejecutar en CMD **sin elevar**:

```cmd
dsregcmd /status
```

En LECHUS se obtuvo:

```text
AzureAdJoined    : YES
EnterpriseJoined : NO
DomainJoined     : NO
Device Name      : DESKTOP-VCEFU6Q
```

7. Verificar en **Intune → Dispositivos → Windows** que el equipo aparece administrado y revisar las instalaciones en **Aplicaciones → Estado de instalación del dispositivo**. **Esta comprobación final y la instalación de 7-Zip siguen pendientes de confirmar**.

### B. Despliegue Autopilot híbrido (en configuración)

La segunda modalidad busca unir un nuevo equipo tanto al dominio `lechus.priv` como a Microsoft Entra ID. Es una prueba adicional de laboratorio; Microsoft recomienda priorizar la unión directa a Entra ID para dispositivos nuevos.

#### 1. Preparar el conector de Active Directory

1. En **Intune → Dispositivos → Inscripción → Windows → Conector de Intune para Active Directory**, descargar `ODJConnectorBootstrapper.exe`.
2. En LECHUS se ejecutó el instalador en `DC01`, controlador de dominio. Para entornos estables se recomienda evaluar un servidor miembro independiente.
3. Abrir el asistente de **Inscripción** e iniciar sesión con una cuenta autorizada (administrador global o de Intune, según indique el asistente).
4. Confirmar en el portal que el conector figura **Activo** y comprobar su versión actualizada (6.2501.2000.5 o posterior).
5. Configurar la identidad de servicio administrada y permisos mínimos para crear cuentas de equipo únicamente en la OU autorizada.

**Estado real:** instalador ejecutado y pantalla de inscripción alcanzada; **registro correcto, identidad de servicio y permisos todavía no confirmados**.

#### 2. Preparar la OU y la sincronización

1. Definir una OU de destino para los equipos Autopilot híbridos dentro de `lechus.priv`.
2. Comprobar que está incluida en el ámbito de sincronización de Microsoft Entra Connect.
3. Delegar en la identidad del conector los permisos necesarios de creación y administración de objetos de equipo en esa OU.
4. Comprobar que los equipos de la VLAN 20 pueden acceder a DNS y a los servicios de dominio necesarios en DC01 (VLAN 10).

#### 3. Registrar el equipo y crear el grupo híbrido

1. Registrar el hardware de un **equipo de prueba distinto** mediante CSV en Windows Autopilot.
2. Crear `GS_Autopilot_Hybrid` como grupo de seguridad en Entra ID.
3. Añadir el dispositivo de prueba al grupo.
4. Mantener grupos separados para evitar asignar simultáneamente perfiles Cloud e híbridos al mismo dispositivo.

#### 4. Crear el perfil Autopilot híbrido

En **Intune → Dispositivos → Inscripción → Windows → Windows Autopilot → Perfiles de implementación → Crear perfil → PC Windows**:

1. Crear un perfil `AUTOPILOT_HYBRID_LECHUS`.
2. Elegir **Controlado por el usuario**.
3. En el tipo de unión, seleccionar **Microsoft Entra híbrido**.
4. Asignarlo exclusivamente a `GS_Autopilot_Hybrid`.
5. Confirmar que el dispositivo muestra el perfil como **Asignado**.

#### 5. Crear el perfil de unión al dominio

En **Intune → Dispositivos → Configuración → Crear → Nueva directiva**:

1. Plataforma: **Windows 10 y posteriores**.
2. Tipo: **Plantillas → Unión a dominio**.
3. Nombre sugerido: `DOMAIN_JOIN_LECHUS`.
4. Dominio: `lechus.priv`.
5. Indicar la OU de destino mediante su nombre distinguido (DN) real y configurar el prefijo del equipo.
6. Asignar a `GS_Autopilot_Hybrid`.

#### 6. Configurar ESP y aplicaciones híbridas

1. Crear una ESP específica o reutilizar una compatible, asignada al grupo híbrido.
2. Asignar únicamente aplicaciones y directivas que estén probadas para esta modalidad.
3. Confirmar que el conector ODJ está activo antes de iniciar OOBE.

#### 7. Validar el equipo híbrido

1. Arrancar el equipo nuevo en OOBE, con Internet y acceso al controlador de dominio.
2. Completar el proceso User-Driven con la cuenta autorizada.
3. Comprobar la creación del objeto en la OU de Active Directory y su sincronización con Entra ID.
4. En el equipo, ejecutar:

```cmd
dsregcmd /status
gpresult /r /scope computer
```

Los valores esperados para la unión híbrida son:

```text
AzureAdJoined : YES
DomainJoined  : YES
```

5. Confirmar que el equipo aparece administrado en Intune y que recibe las directivas y aplicaciones previstas.

**Estado real:** todos los puntos de esta modalidad posteriores a la pantalla de inscripción del conector están **pendientes de implementación o validación**.


## Reglas de firewall necesarias

| Origen | Destino | Servicio | Motivo |
|---|---|---|---|
| VM de clientes, VLAN 20 | Servicios de Microsoft Autopilot, Entra ID e Intune | HTTPS y endpoints oficiales requeridos | Perfil, autenticación, inscripción y aplicaciones |
| DC01 / conector ODJ | Servicios Microsoft Intune | HTTPS y endpoints oficiales requeridos | Registro y solicitudes del conector |
| Equipo híbrido, VLAN 20 | DC01, VLAN 10 | DNS, Kerberos, LDAP, RPC y servicios de dominio necesarios | Unión al dominio e inicio de sesión |
| DC01 / conector | Active Directory local | Servicios AD necesarios | Creación de objetos de equipo en la OU autorizada |

Los destinos y reglas definitivos deben ajustarse a los requisitos oficiales de Microsoft y a las reglas existentes de pfSense. No se documentan aquí aperturas adicionales como ya realizadas.

## Cómo compruebo que funciona

### Validación de Autopilot Cloud

| Comprobación | Resultado |
|---|---|
| Dispositivo QEMU importado en Autopilot | Confirmado |
| Grupo `GS_Autopilot_Cloud` con el dispositivo | Confirmado |
| Perfil `AUTOPILOT_CLOUD_LECHUS` asignado | Confirmado |
| ESP presentada durante OOBE | Confirmado |
| Inicio de sesión de `IT` y acceso al escritorio | Confirmado |
| `AzureAdJoined: YES` | Confirmado |
| `DomainJoined: NO` | Confirmado, esperado para Cloud |
| ESP sin errores | No confirmado: hubo un fallo de aplicación |
| 7-Zip instalado y reportado por Intune | Pendiente de confirmar |

### Validación de Autopilot híbrido

Pendiente. El objetivo será comprobar que un nuevo equipo queda unido a `lechus.priv` y a Microsoft Entra ID, y que aparece administrado en Intune, sin repetir manualmente la unión al dominio.

## Problemas encontrados

Sección conservada para el seguimiento de incidencias. No se desarrolla aquí el diagnóstico, ya que este documento está orientado a presentar la arquitectura, las configuraciones y los resultados del laboratorio.

## Mantenimiento

- **Licencias:** revisar la vigencia de las evaluaciones de Intune y Entra ID Premium.
- **Identidad:** mantener la sincronización entre Active Directory y Microsoft Entra ID.
- **Conector ODJ:** comprobar su estado y versión desde Intune cuando finalice el registro; revisar periódicamente los permisos sobre la OU.
- **Aplicaciones:** validar las instalaciones requeridas y sus reglas de detección antes de bloquear el acceso al escritorio con ESP.
- **Equipos:** mantener identificadores de hardware únicos para futuras VM de Proxmox.
- **Documentación:** registrar por separado los resultados definitivos de las pruebas Cloud e híbrida.

## Referencias

- [Documentación de Windows Autopilot](https://learn.microsoft.com/es-es/autopilot/)
- [Autopilot User-Driven con Microsoft Entra ID](https://learn.microsoft.com/es-es/autopilot/tutorial/user-driven/azure-ad-join-workflow)
- [Registro manual de dispositivos Autopilot](https://learn.microsoft.com/es-es/autopilot/add-devices)
- [Página de estado de inscripción](https://learn.microsoft.com/es-es/autopilot/tutorial/user-driven/azure-ad-join-esp)
- [Autopilot híbrido con Microsoft Entra ID](https://learn.microsoft.com/es-es/autopilot/tutorial/user-driven/hybrid-azure-ad-join-workflow)
- [Instalación del conector Intune para Active Directory](https://learn.microsoft.com/es-es/autopilot/tutorial/user-driven/hybrid-azure-ad-join-intune-connector)
- [Diagnóstico de la ESP](https://learn.microsoft.com/es-es/troubleshoot/mem/intune/device-enrollment/understand-troubleshoot-esp)


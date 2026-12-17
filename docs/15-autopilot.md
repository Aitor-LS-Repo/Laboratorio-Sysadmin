# Sincronización de Active Directory con Microsoft Entra ID

Estado: `operativo` | Última revisión: `18/12/2026`

## Objetivo

Integrar el directorio local de la infraestructura LECHUS con Microsoft Entra ID para disponer de identidades híbridas. La solución permite administrar usuarios y grupos desde Active Directory y utilizarlos en servicios que delegan la autenticación en Microsoft Entra ID.

La implantación amplía el laboratorio local hacia un escenario híbrido sin sustituir los servicios de directorio existentes.

## Dónde vive

| Dato | Valor |
|---|---|
| Infraestructura local | Proxmox VE |
| Controlador de dominio | `DC01` |
| Dominio local | `lechus.priv` |
| Servicio de directorio | Active Directory Domain Services |
| DNS local | Active Directory DNS |
| Directorio en la nube | Microsoft Entra ID |
| Dominio inicial del tenant | `aitorls86hotmail.onmicrosoft.com` |
| Componente local de sincronización | Agente de aprovisionamiento de Microsoft Entra (según la configuración mostrada durante el despliegue) |
| Administración | Centro de administración de Microsoft Entra |

## Objetivos de diseño

### Identidad híbrida

- Mantener Active Directory como directorio local de usuarios y grupos.
- Sincronizar las identidades necesarias con Microsoft Entra ID.
- Permitir el acceso a aplicaciones compatibles con la autenticación de Entra ID.
- Evitar la creación manual de identidades duplicadas para cada aplicación.

### Seguridad

- Utilizar las credenciales del directorio local en las identidades sincronizadas, según el método de autenticación configurado.
- Aprovechar la autenticación multifactor habilitada en el entorno de Entra ID.
- Aplicar posteriormente permisos diferenciados a aplicaciones empresariales.
- Limitar el ámbito de sincronización y excluir cuentas sensibles cuando corresponda.

## Arquitectura

```text
                 Infraestructura local

                 Active Directory
                    lechus.priv
                         |
                  DC01 / DNS interno
                         |
                         v
             Agente de sincronización
                         |
               Conexión saliente
                         |
                         v
                 Microsoft Entra ID
       aitorls86hotmail.onmicrosoft.com
                         |
              Usuarios y grupos
                         |
                         v
             Aplicaciones empresariales
                         |
                  Grafana (OAuth)
```

La autenticación de las aplicaciones se realiza mediante Entra ID. La sincronización de identidades y la asignación de permisos en cada aplicación son funciones distintas.

## Solución de sincronización

Durante la configuración se utilizó el asistente del agente de aprovisionamiento y se trabajó desde el apartado de sincronización en la nube de Microsoft Entra. Este diseño corresponde a **Microsoft Entra Cloud Sync**.

Cloud Sync utiliza un agente local y un servicio de aprovisionamiento administrado desde la nube. No debe confundirse con Microsoft Entra Connect Sync, que utiliza un motor de sincronización instalado localmente. Antes de publicar la versión definitiva de esta página, conviene confirmar en el portal qué configuración está activa y registrar su nombre exacto.

## Componentes

| Componente | Función |
|---|---|
| Active Directory | Origen de las identidades locales |
| DC01 | Controlador de dominio y servicios de directorio |
| Agente de aprovisionamiento | Comunicación entre el dominio y Entra ID |
| Microsoft Entra ID | Directorio de identidades en la nube |
| MFA | Segundo factor en los accesos donde se requiere |
| Aplicaciones empresariales | Servicios que utilizan las identidades sincronizadas |

## Configuración aplicada

### Directorio local

El dominio `lechus.priv` ya disponía de usuarios, grupos de seguridad, unidades organizativas y políticas de grupo. La integración se ha realizado sobre esta infraestructura existente.

### Directorio en la nube

Se creó un tenant de Microsoft Entra ID con el dominio inicial `aitorls86hotmail.onmicrosoft.com`.

### Agente de sincronización

Se completó el asistente de configuración del agente en Windows Server, con credenciales autorizadas del dominio para preparar su acceso a Active Directory.

En el portal de Entra ID se configuró el aprovisionamiento desde el directorio local hacia la nube. El alcance exacto de las unidades organizativas y los filtros utilizados queda pendiente de inventariar en la documentación.

### Sincronización de credenciales

Se ha comprobado que una identidad sincronizada puede iniciar sesión en Entra ID utilizando la contraseña de su cuenta de Active Directory.

Este resultado es compatible con la sincronización de hash de contraseña. No obstante, el método exacto habilitado debe comprobarse en la configuración de sincronización antes de documentarlo como parámetro definitivo.

### Autenticación multifactor

Durante las pruebas de inicio de sesión, Microsoft Entra ID solicitó MFA. La política concreta que provoca esa solicitud debe identificarse por separado; no se presupone que se trate de una política de acceso condicional personalizada.

## Validación funcional

### Sincronización de usuarios

Se comprobó que los usuarios del directorio local aparecen en Microsoft Entra ID.

Resultado: `correcto`.

### Sincronización de grupos

Se comprobó que los grupos de Active Directory aparecen en Microsoft Entra ID.

Resultado: `correcto`.

### Inicio de sesión

Se probó el acceso a Microsoft Entra ID con una cuenta sincronizada utilizando la contraseña del directorio local.

Resultado: `correcto`.

### Autenticación multifactor

Se observó la solicitud de un segundo factor durante el acceso al entorno de Entra ID.

Resultado: `solicitud de MFA observada`.

### Integración con aplicaciones

Se registró Grafana como aplicación en Microsoft Entra ID y se configuró OAuth. Se ha comprobado el inicio de sesión en Grafana con una identidad sincronizada.

Resultado: `correcto`.

La autorización por roles dentro de Grafana se documentará de forma independiente, ya que la autenticación correcta no implica permisos administrativos.

## Comprobaciones recomendadas

- Verificar en Entra ID que los usuarios muestran su origen como directorio local.
- Comprobar los grupos sincronizados y sus miembros.
- Confirmar el método de sincronización de contraseñas configurado.
- Revisar el estado del agente y los errores de aprovisionamiento.
- Probar la modificación de un usuario de laboratorio y comprobar su reflejo en Entra ID.
- Revisar las asignaciones de aplicaciones y las políticas que exigen MFA.

## Medidas de seguridad

- Separación entre cuentas administrativas locales y cuentas de usuario habituales.
- Uso de MFA en los accesos donde se exige.
- Revisión del ámbito de sincronización para evitar publicar identidades innecesarias.
- Protección de las credenciales utilizadas durante la configuración.
- Control de acceso a aplicaciones mediante asignaciones y roles.
- Revisión periódica de registros de inicio de sesión y aprovisionamiento.

## Beneficios obtenidos

- Integración de Active Directory local con un directorio de identidades en la nube.
- Disponibilidad de usuarios y grupos sincronizados en Microsoft Entra ID.
- Acceso a servicios compatibles con Entra ID utilizando identidades corporativas.
- Aplicación de MFA en los accesos donde corresponde.
- Base para practicar inicio de sesión único y autorización en aplicaciones empresariales.

## Evidencias para GitHub

Se recomienda incorporar capturas de:

1. Configuración de sincronización activa en Entra ID, ocultando identificadores sensibles.
2. Usuarios sincronizados y su origen.
3. Grupos sincronizados.
4. Estado de aprovisionamiento sin errores.
5. Inicio de sesión de una cuenta de pruebas.
6. Aplicación Grafana registrada e inicio de sesión con Entra ID.

No publicar contraseñas, secretos de cliente, tokens, códigos MFA ni información personal innecesaria.

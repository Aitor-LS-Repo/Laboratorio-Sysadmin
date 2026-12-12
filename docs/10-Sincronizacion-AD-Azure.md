# Sincronización de Active Directory con Microsoft Entra ID

Estado: `operativo` | Revisión: `12/12/2026`

## Objetivo

Integrar las identidades del dominio local `lechus.priv` con Microsoft Entra ID para disponer de usuarios y grupos en un entorno híbrido, sin sustituir Active Directory como directorio local.

## Dónde vive

| Elemento | Configuración |
|---|---|
| Controlador de dominio | DC01 |
| Dominio local | `lechus.priv` |
| Directorio en la nube | Microsoft Entra ID |
| Dominio inicial del tenant | `midominio.onmicrosoft.com` |
| Sincronización | Agente de aprovisionamiento de Entra; configuración exacta por confirmar |

## Objetivos de diseño

- Mantener la administración de usuarios y grupos en Active Directory.
- Sincronizar únicamente las identidades necesarias.
- Facilitar la autenticación en aplicaciones compatibles con Entra ID.
- Aplicar MFA cuando lo requiera la configuración del tenant.
- Mantener separadas las cuentas privilegiadas y las cuentas ordinarias.

## Arquitectura

```text
Active Directory local: lechus.priv
              |
              v
         DC01 / DNS
              |
              v
  Agente de aprovisionamiento
              |
              v
      Microsoft Entra ID
              |
       Usuarios y grupos
              |
              v
    Aplicaciones empresariales
```

## Configuración

### Directorio local

Se aprovecha el dominio existente con sus unidades organizativas, cuentas y grupos. No se crea un segundo directorio de usuarios para el laboratorio.

### Directorio en la nube

Se crea un tenant de Microsoft Entra ID y se configura la sincronización desde el dominio local.

### Agente de sincronización

Durante el despliegue, se utiliza un asistente para crear una cuenta administrada de servicio (gMSA) y se trabajó en el apartado de sincronización en la nube. Debe comprobarse en el portal la configuración activa antes de dar por confirmado el producto exacto.

Cloud Sync utiliza un agente local y un servicio de aprovisionamiento administrado desde la nube; no es lo mismo que Entra Connect Sync con el servicio `ADSync`.
![ad_connect](../img/ad-connect/01.png)

### Contraseñas y MFA

Se verifica el acceso a Entra ID utilizando la contraseña de una identidad local sincronizada. Es compatible con la sincronización de hash de contraseña.

Se configura MFA y se prueba. Cada vez que un usuario entra, exige la autenticación con doble factor.

## Validación funcional

| Prueba | Resultado observado |
|---|---|
| Usuarios de AD visibles en Entra ID ![usuarios-connect](../img/ad-connect/02.png)| Correcto |
| Grupos de AD visibles en Entra ID  ![grupos_ad_connect](../img/ad-connect/03.png)| Correcto |
| Inicio de sesión con contraseña del dominio | Correcto |
| Solicitud de MFA ![ad_connect](../img/ad-connect/04.png)| Correcto |
| Inicio de sesión con usuario ![ad_connect](../img/ad-connect/05.png)| Correcto |

## Pruebas adicionales 

1. Crear un usuario de laboratorio dentro del ámbito de sincronización.
2. Verificar su aparición en Entra ID y el origen de sincronización.
3. Cambiar un atributo no sensible y comprobar su actualización.
4. Revisar la pertenencia a grupos.
5. Deshabilitar el usuario de prueba y verificar el comportamiento de acceso después de la sincronización.
6. Revisar los registros de aprovisionamiento y de inicio de sesión.

## Beneficios obtenidos

- Identidad híbrida entre el directorio local y la nube.
- Usuarios y grupos disponibles para aplicaciones empresariales.
- Base para SSO, MFA y autorización por roles.

## Evidencias para GitHub

- Configuración de sincronización activa y estado del agente.
- Lista de usuarios sincronizados con su origen.
- Grupos sincronizados.
- Prueba de inicio de sesión con una cuenta de laboratorio.

Ocultar contraseñas, tokens, identificadores sensibles y datos personales.

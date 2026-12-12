# Registro de Grafana como aplicación en Microsoft Entra ID

Estado: `operativo` | Revisión: 12/12/2026`

## Objetivo

Registrar Grafana en Microsoft Entra ID para que los usuarios puedan autenticarse mediante OAuth 2.0 y OpenID Connect. Esta página documenta la configuración de la identidad de la aplicación, no el despliegue del contenedor.

## Dónde vive

| Elemento | Configuración |
|---|---|
| Plataforma | Microsoft Entra ID |
| Nombre del registro | Grafana |
| Tipo de cuentas | Solo el directorio organizativo |
| Plataforma de redirección | Web |
| Aplicación interna | `grafana.lechus.priv` |
| Protocolo | OAuth 2.0 / OpenID Connect |

## Objetivos de diseño

- Reutilizar las identidades sincronizadas desde Active Directory.
- Disponer de un registro independiente para Grafana.
- Evitar la autenticación con cuentas locales duplicadas.
- Proteger las credenciales de aplicación y preparar la asignación de roles.

## Arquitectura

```text
Usuario sincronizado
        |
        v
Microsoft Entra ID
        |
        v
Registro de aplicación Grafana
        |
   OAuth / OIDC
        |
        v
Grafana en docker01
```

## Configuración realizada

### Creación del registro

En el centro de administración de Entra se accedió a `Registros de aplicaciones` y se crea la aplicación `Grafana`, seleccionando cuentas del propio directorio.

### Redirección

Se registra la plataforma `Web` con la URI:

```text
https://grafana.lechus.priv/
```

El nombre debe resolverse mediante DNS interno y ser accesible por HTTPS desde el navegador del usuario.

### Identificadores

El registro proporciona el Client ID y el Tenant ID. Se utilizan para dirigir la autenticación al directorio y a la aplicación correctos. Sus valores concretos no se publican en GitHub.

### Secreto de cliente

Se creó un secreto de cliente en `Certificados y secretos`. Debe copiarse el campo `Valor`, no el identificador del secreto. Se almacena de forma segura y se sustituye antes de su caducidad.

Un secreto mostrado en capturas debe considerarse expuesto, sustituirse y revocarse.

### Endpoints

Los endpoints OAuth utilizados por Grafana corresponden al tenant registrado:

- Autorización: ruta terminada en `/oauth2/v2.0/authorize`.
- Obtención de token: ruta terminada en `/oauth2/v2.0/token`.

## Validación

| Comprobación | Resultado observado |
|---|---|
| Registro de aplicación creado | Correcto |
| Redirección HTTPS configurada | Correcto |
| Secreto y endpoints utilizados por Grafana | Correcto tras ajustes |
| Inicio de sesión mediante Entra ID | Correcto |

## Seguridad y control de acceso

El registro de aplicación permite preparar roles, pero el inicio de sesión correcto no demuestra por sí solo la asignación de permisos administrativos.

La asignación definitiva del rol `Admin` al usuario `IT` y las pruebas de denegación de acceso quedan pendientes de validación.

## Evidencias para GitHub

- Información general del registro, ocultando identificadores que no se deseen publicar.
- Plataforma Web y URI de redirección.
- Existencia del secreto, sin mostrar su valor.
- Inicio de sesión correcto en la aplicación.

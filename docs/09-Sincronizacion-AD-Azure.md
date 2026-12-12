# Sincronización de Active Directory con Microsoft Entra ID

Estado: `operativo` | Revisión: `pendiente de fechar`

## Objetivo

Integrar las identidades del dominio local `lechus.priv` con Microsoft Entra ID para disponer de usuarios y grupos en un entorno híbrido, sin sustituir Active Directory como directorio local.

## Dónde vive

| Elemento | Configuración |
|---|---|
| Controlador de dominio | DC01 |
| Dominio local | `lechus.priv` |
| Directorio en la nube | Microsoft Entra ID |
| Dominio inicial del tenant | `aitorls86hotmail.onmicrosoft.com` |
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

Se aprovechó el dominio existente con sus unidades organizativas, cuentas y grupos. No se creó un segundo directorio de usuarios para el laboratorio.

### Directorio en la nube

Se creó un tenant de Microsoft Entra ID y se configuró la sincronización desde el dominio local.

### Agente de sincronización

Durante el despliegue se utilizó un asistente para crear una cuenta administrada de servicio (gMSA) y se trabajó en el apartado de sincronización en la nube. Estos elementos apuntan a Microsoft Entra Cloud Sync. Debe comprobarse en el portal la configuración activa antes de dar por confirmado el producto exacto.

Cloud Sync utiliza un agente local y un servicio de aprovisionamiento administrado desde la nube; no es lo mismo que Entra Connect Sync con el servicio `ADSync`.

### Ámbito de sincronización

El alcance exacto de las OU y filtros no se ha documentado todavía. Conviene inventariar los objetos incluidos y excluir cuentas de servicio o administración que no necesiten sincronizarse.

### Contraseñas y MFA

Se verificó el acceso a Entra ID utilizando la contraseña de una identidad local sincronizada. Es compatible con la sincronización de hash de contraseña, pero debe confirmarse el método configurado antes de afirmarlo como ajuste definitivo.

Durante las pruebas Entra solicitó MFA. La política concreta que lo exige está pendiente de identificar.

## Validación funcional

| Prueba | Resultado observado |
|---|---|
| Usuarios de AD visibles en Entra ID | Correcto |
| Grupos de AD visibles en Entra ID | Correcto |
| Inicio de sesión con contraseña del dominio | Correcto |
| Solicitud de MFA | Observada |
| Uso posterior de una identidad sincronizada en Grafana | Correcto |

## Pruebas adicionales recomendadas

1. Crear un usuario de laboratorio dentro del ámbito de sincronización.
2. Verificar su aparición en Entra ID y el origen de sincronización.
3. Cambiar un atributo no sensible y comprobar su actualización.
4. Revisar la pertenencia a grupos.
5. Deshabilitar el usuario de prueba y verificar el comportamiento de acceso después de la sincronización.
6. Revisar los registros de aprovisionamiento y de inicio de sesión.

No realizar estas pruebas con cuentas administrativas de producción.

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

## Mejoras pendientes

- Confirmar el tipo exacto de sincronización y el nombre del agente.
- Registrar OU, filtros y exclusiones.
- Verificar expresamente la configuración de contraseñas.
- Documentar pruebas de altas, cambios y bajas.

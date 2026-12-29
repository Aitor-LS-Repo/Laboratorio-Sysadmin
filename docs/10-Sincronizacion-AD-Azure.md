# Sincronización de Active Directory con Microsoft Entra ID
 
Estado: `operativo` | Revisión: `29/12/2026`
 
## Objetivo
 
Integrar las identidades del dominio local `lechus.priv` con Microsoft Entra ID para disponer de usuarios y grupos en un entorno híbrido, sin sustituir Active Directory como directorio local.
 
## Dónde vive
 
| Elemento | Configuración |
|---|---|
| Controlador de dominio | DC01 |
| Dominio local | `lechus.priv` |
| Directorio en la nube | Microsoft Entra ID |
| Dominio inicial del tenant | `midominio.onmicrosoft.com` |
| Sincronización | Microsoft Entra Connect Sync con sincronización de hash de contraseñas |
 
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
  Microsoft Entra Connect Sync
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
 
### Sincronización
 
La sincronización se realiza con **Microsoft Entra Connect Sync**, con la sincronización de hash de contraseñas (PHS) habilitada.
 
![Estado de Entra Connect Sync](../img/ad-connect/01.png)
 
### MFA
 
Se configura MFA y se comprueba que se solicita al iniciar sesión.
 
## Validación
 
### Usuarios de AD visibles en Entra ID
![Usuarios sincronizados](../img/ad-connect/02.png)
 
### Grupos de AD visibles en Entra ID
![Grupos en Entra ID](../img/ad-connect/03.png)
 
### Solicitud de MFA
![Registro de Microsoft Authenticator](../img/ad-connect/04.png)
 
### Acceso con un usuario sincronizado
Inicio de sesión correcto con la contraseña del dominio.
 
![Acceso al centro de administración de Entra](../img/ad-connect/05.png)
 
## Beneficios obtenidos
 
- Identidad híbrida entre el directorio local y la nube.
- Usuarios y grupos disponibles para aplicaciones empresariales.
- Base para SSO, MFA y autorización por roles.
 

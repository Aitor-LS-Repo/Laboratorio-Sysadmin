# Instalación de Grafana y configuración de OAuth

Estado: `operativo` | Revisión: `12/12/2026`

## Objetivo

Desplegar Grafana mediante Docker y Portainer, publicarlo a través del proxy inverso corporativo e integrar el inicio de sesión con Microsoft Entra ID.

## Dónde vive

| Elemento | Valor |
|---|---|
| Servidor | docker01 |
| Sistema operativo | Ubuntu Server |
| Dirección IP | `192.168.10.102` |
| VLAN | 10 (Servidores) |
| Gestión | Docker / Portainer |
| Servicio | Grafana |
| Puerto interno | 3000 |
| Puerto publicado | 3002 |
| DNS | `grafana.lechus.priv` |
| Proxy inverso | Nginx Proxy Manager |
| Certificados | CA interna |
| Autenticación | Microsoft Entra ID mediante OAuth |

## Objetivos de diseño

- Reutilizar el servidor Docker existente.
- Mantener datos y configuración en un volumen persistente.
- Publicar el servicio por nombre DNS y HTTPS.
- Delegar la autenticación en Entra ID.
- Conservar acceso local de recuperación durante la puesta en marcha.

## Arquitectura

```text
Cliente autorizado
       |
       v
DNS: grafana.lechus.priv
       |
       v
Nginx Proxy Manager :443
       |
       v
Docker01 :3002
       |
       v
Grafana :3000
       |
       v
Microsoft Entra ID (OAuth)
```

## Despliegue en Portainer

Se creó el stack `grafana` con la imagen oficial, reinicio automático y almacenamiento persistente en `/var/lib/grafana`.

El puerto 3000 del servidor ya estaba ocupado. Se modificó el mapeo a `3002:3000` sin alterar el puerto interno de Grafana.

### Compose de referencia, sin secretos

```yaml
services:
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3002:3000"
    environment:
      GF_SERVER_ROOT_URL: "https://grafana.lechus.priv/"
    volumes:
      - grafana_data:/var/lib/grafana
volumes:
  grafana_data:
```

El ejemplo representa la configuración base; no contiene las variables OAuth con credenciales reales.

## DNS y proxy inverso

Se creó un registro A para `grafana.lechus.priv` con destino `192.168.10.102`.

Nginx Proxy Manager publica la aplicación mediante HTTPS y reenvía el tráfico por HTTP a `192.168.10.102:3002`, utilizando un certificado emitido por la CA interna.

## Configuración OAuth

En el stack se añadieron variables de entorno para habilitar el proveedor Entra ID:

```text
GF_AUTH_AZUREAD_ENABLED
GF_AUTH_AZUREAD_NAME
GF_AUTH_AZUREAD_CLIENT_ID
GF_AUTH_AZUREAD_CLIENT_SECRET
GF_AUTH_AZUREAD_AUTH_URL
GF_AUTH_AZUREAD_TOKEN_URL
GF_AUTH_AZUREAD_SCOPES
GF_AUTH_AZUREAD_CLIENT_AUTHENTICATION
```

Los ámbitos utilizados han sido `openid email profile`. La URL raíz se configura con el nombre HTTPS publicado.

Se corrigen las direcciones de autorización y token y se revisa el intercambio de tokens hasta que el inicio de sesión funciona.

Los cambios deben conservarse en `Stacks → grafana → Editor` y aplicarse mediante `Update the stack`; modificar únicamente el contenedor puede provocar que se pierdan al recrearlo.

## Validación

| Prueba | Resultado |
|---|---|
| Contenedor Grafana en ejecución | Correcto |
| Acceso mediante DNS y HTTPS | Correcto |
| Botón de inicio de sesión de Entra ID | Correcto |
| Autenticación OAuth | Correcto |
| Usuario autenticado desde Entra ID | Correcto |

## Mejoras pendientes

- Verificar el rol `Admin` del usuario IT y las restricciones de otros usuarios.
- Fijar una versión de imagen para cambios controlados.
- Realizar copias de seguridad del volumen de Grafana.

## Evidencias para GitHub

- Stack de Grafana en Portainer, ocultando variables sensibles.
- Proxy Host de Grafana y certificado.
- Pantalla de inicio de sesión con Entra ID.
- Perfil de usuario autenticado.

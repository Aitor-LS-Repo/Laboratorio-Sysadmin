# Vaultwarden

Estado: `operativo`

Última revisión: `2026-10-11`

---

# Objetivo

Implementar un gestor de contraseñas centralizado para almacenar de forma segura las credenciales utilizadas en la infraestructura del laboratorio.

Vaultwarden proporciona una alternativa autoalojada compatible con Bitwarden, permitiendo gestionar usuarios, contraseñas, notas seguras y otra información sensible desde una única plataforma.

---

# Dónde vive

| Dato | Valor |
|--------|--------|
| Servidor | docker01 |
| Sistema operativo | Ubuntu Server |
| Plataforma | Docker |
| Gestión | Portainer |
| Publicación | Nginx Proxy Manager |
| DNS | Active Directory |
| Certificados | CA interna |

---

# Objetivos de diseño

## Centralización de credenciales

Disponer de una ubicación única para almacenar:

- Credenciales administrativas.
- Cuentas de servicio.
- Accesos VPN.
- Accesos a aplicaciones.
- Claves y credenciales internas.

---

## Acceso seguro

Todo el acceso al servicio se realiza mediante HTTPS utilizando certificados emitidos por la Autoridad de Certificación interna.

---

## Alta disponibilidad de acceso

Las credenciales pueden consultarse desde:

- Navegador web.
- Aplicación de escritorio.
- Aplicación móvil.
- Extensión del navegador.

---

# Arquitectura

```text
           Active Directory
                    │
                    ▼

          vaultwarden.lechus.priv

                    │

                    ▼

        Nginx Proxy Manager

                    │

                    ▼

             Vaultwarden

                    │

                    ▼

               Docker
```

---

# Despliegue

Vaultwarden se ejecuta como contenedor Docker dentro del servidor:

```text
docker01
```

La gestión del contenedor se realiza mediante:

```text
Portainer
```

---

# Resolución DNS

Se creó el siguiente registro DNS:

```text
vaultwarden.lechus.priv
```

Dirección:

```text
192.168.10.102
```

---

# Publicación

El servicio se publica mediante Nginx Proxy Manager.

## Nombre DNS

```text
vaultwarden.lechus.priv
```

## Destino

```text
192.168.10.102
```

## Puerto

```text
8080
```

## Protocolo de origen

```text
HTTP
```

## Protocolo de acceso

```text
HTTPS
```

---

# Certificados

El acceso se protege mediante un certificado emitido por la Autoridad de Certificación interna del dominio.

Beneficios:

- Comunicación cifrada.
- Eliminación de advertencias de seguridad.
- Integración con la infraestructura PKI existente.

---

# Uso previsto

## Infraestructura

Se almacenan credenciales relacionadas con:

```text
Proxmox
pfSense
Active Directory
TrueNAS
Portainer
Nginx Proxy Manager
Uptime Kuma
```

---

## Redes

```text
VPN
Credenciales administrativas
Equipamiento de red
```

---

## Servicios

```text
Docker
Aplicaciones web
Servicios internos
```

---

# Validación

## Acceso web

Comprobación:

```text
https://vaultwarden.lechus.priv
```

Resultado esperado:

- Acceso correcto a la interfaz.
- Certificado válido.
- Comunicación cifrada.

---

## Resolución DNS

Comprobación:

```powershell
nslookup vaultwarden.lechus.priv
```

Resultado esperado:

```text
192.168.10.102
```

---

## Certificados

Comprobaciones realizadas:

- Certificado válido.
- Certificado emitido por la CA interna.
- Navegador sin advertencias de seguridad.

---

# Beneficios obtenidos

- Centralización de credenciales.
- Reducción del uso de contraseñas almacenadas localmente.
- Acceso seguro mediante HTTPS.
- Integración con la infraestructura existente.
- Compatibilidad con aplicaciones Bitwarden.

---

# Tecnologías utilizadas

- Docker
- Portainer
- Vaultwarden
- Nginx Proxy Manager
- Active Directory DNS
- Active Directory Certificate Services
- HTTPS
- TLS

---

# Mejoras futuras

- Organización de credenciales por categorías.
- Creación de colecciones compartidas.
- Integración con sistemas de autenticación centralizada.
- Aplicación de políticas de seguridad adicionales.
- Implementación de autenticación multifactor.

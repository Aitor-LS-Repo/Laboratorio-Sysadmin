# Recopilación de métricas con Grafana, Prometheus y Node Exporter

Estado: `operativo en docker01` | Revisión: `12/12/2026`

## Objetivo

Recopilar métricas reales del servidor Ubuntu `docker01`, almacenarlas en Prometheus y consultarlas desde Grafana para construir paneles de monitorización.

## Dónde vive

| Elemento | Valor |
|---|---|
| Servidor | docker01 |
| IP | `192.168.10.102` |
| Plataforma | Docker y Portainer |
| Exportador | Node Exporter |
| Recopilación | Prometheus |
| Visualización | Grafana |
| Red Docker compartida | `prometheus_monitorizacion` |
| Fuente de datos | Prometheus |

## Objetivos de diseño

- Obtener métricas del servidor Linux sin crear una nueva VM.
- Conservar los datos de Prometheus en un volumen persistente.
- Comunicar los servicios mediante una red Docker interna.
- Evitar publicar innecesariamente el puerto de Prometheus en la red de clientes.
- Ampliar posteriormente la monitorización a otros servidores.

## Arquitectura

```text
Ubuntu docker01
      |
      v
Node Exporter :9100
      |
      v
Prometheus :9090
      |
      v
Red Docker compartida
      |
      v
Grafana (consultas PromQL)
      |
      v
Dashboard Infraestructura LECHUS
```

## Configuración de Prometheus

Se desplegaron Prometheus y Node Exporter mediante un stack de Portainer. El archivo `prometheus.yml` utiliza un intervalo de consulta de 15 segundos:

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']
  - job_name: docker01
    static_configs:
      - targets: ['node-exporter:9100']
```

Node Exporter tiene acceso de lectura a las rutas del anfitrión necesarias para obtener métricas de Ubuntu.

## Comunicación entre contenedores

Grafana esta conectado a `grafana_default`. Se añade la red `prometheus_monitorizacion`, compartida con Prometheus.

La URL de datos es:

```text
http://prometheus:9090
```

La conexión manual a la red debe incorporarse al Compose de Grafana para que sea persistente después de las actualizaciones.

![Grafana](../img/grafana/05.png)

## Validaciones realizadas

### Disponibilidad del exportador

```promql
up{job="docker01"}
```

Resultado observado: `1`, instancia `node-exporter:9100`.

### Memoria total

```promql
node_memory_MemTotal_bytes{job="docker01"}
```

Resultado observado: serie temporal con memoria total del sistema.

### Memoria utilizada

```promql
100 * (1 - node_memory_MemAvailable_bytes{job="docker01"} / node_memory_MemTotal_bytes{job="docker01"})
```

Resultado observado: aproximadamente entre el 36 % y el 38 % durante la prueba. Es una observación puntual, no un valor fijo.

## Consultas para nuevos paneles

### CPU utilizada

```promql
100 * (1 - avg(rate(node_cpu_seconds_total{job="docker01",mode="idle"}[5m])))
```

### Porcentaje de disco raíz utilizado

```promql
100 * (1 - (
  node_filesystem_avail_bytes{job="docker01",mountpoint="/",fstype!="tmpfs"}
  /
  node_filesystem_size_bytes{job="docker01",mountpoint="/",fstype!="tmpfs"}
))
```

Las consultas de CPU y disco se proponen para el dashboard; todavía no se han validado sus paneles finales.

## Estado de los paneles

| Panel | Estado |
|---|---|
| Disponibilidad de docker01 | Consulta validada |
| Memoria total | Consulta validada |
| Porcentaje de RAM | Consulta validada |
| CPU | Pendiente de validar |
| Disco | Pendiente de validar |
| Tráfico de red | Pendiente |
| Dashboard final guardado | Pendiente de confirmar |

## Beneficios obtenidos

- Grafana conectado a Prometheus.
- Prometheus recopilando métricas reales de Node Exporter.
- Consultas PromQL de disponibilidad y memoria verificadas.
- Base para monitorizar otros componentes del laboratorio.

## Documentación gráfica

### Configuración de OAuth
![Grafana](../img/grafana/02.png)

### Entrar con usuario de Entra

![Grafana](../img/grafana/01.png)
![Grafana](../img/grafana/03.png)
![Grafana](../img/grafana/04.png)

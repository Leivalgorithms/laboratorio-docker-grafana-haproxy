# Laboratorio Docker — Arquitectura Web con Balanceo de Carga (HAProxy)

**Universidad Latina de Costa Rica**
**Curso:** BISOF 18 — Sistemas Operativos II
**Taller Grupal de laboratorio #1 — Contenedores**

## 📋 Descripción

Este proyecto implementa una arquitectura web con **balanceo de carga**, utilizando Docker y Docker Compose. El entorno está compuesto por:

- **MariaDB**: motor de base de datos relacional.
- **web1 y web2**: dos servidores Apache + PHP idénticos, que sirven la misma aplicación.
- **HAProxy**: balanceador de carga HTTP que distribuye las solicitudes entre `web1` y `web2`.
- **Red Docker privada (`proyecto_webnet`)**: permite la comunicación interna entre todos los servicios mediante resolución DNS automática.

## 🏗️ Arquitectura

```
                    ┌─────────────┐
   Usuario  ──────► │   HAProxy   │  (puerto 80)
                    └──────┬──────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
        ┌───────────┐             ┌───────────┐
        │   web1    │             │   web2    │
        │ Apache+PHP│             │ Apache+PHP│
        └─────┬─────┘             └─────┬─────┘
              │                         │
              └────────────┬────────────┘
                            ▼
                     ┌─────────────┐
                     │   MariaDB   │
                     └─────────────┘
```

Todos los servicios se comunican dentro de la red privada `proyecto_webnet` (tipo `bridge`), que provee resolución DNS interna (por ejemplo, `web1` puede resolver el hostname `mariadb` directamente).

## 📁 Estructura del proyecto

```
proyecto/
├── docker-compose.yml      # Orquestación de los 4 servicios
├── init-db.sql             # Script de inicialización de la base de datos
├── haproxy/
│   └── haproxy.cfg         # Configuración del balanceador
├── web1/
│   ├── Dockerfile
│   └── index.php
└── web2/
    ├── Dockerfile
    └── index.php
```

---

## 🚀 1. Instalación de Docker en WSL (Ubuntu)

Se siguió la guía oficial: https://docs.docker.com/engine/install/ubuntu/

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

![Instalación de Docker - apt update y repositorio](screenshots/01-instalacion-docker.png)

### Verificación del servicio

```bash
sudo systemctl status docker
```

![Estado del servicio Docker activo](screenshots/02-systemctl-status-docker.png)

### Prueba con hello-world

```bash
sudo docker run hello-world
```

![Docker run hello-world exitoso](screenshots/03-docker-hello-world.png)

> **Nota:** para evitar usar `sudo` en cada comando, se agregó el usuario al grupo `docker`:
> ```bash
> sudo usermod -aG docker $USER
> newgrp docker
> ```

---

## 🔨 2. Construcción y despliegue de contenedores

```bash
cd /mnt/c/Users/decro/Downloads/grafana/proyecto
docker compose up --build -d
```

![docker compose up --build -d ejecutándose](screenshots/04-docker-compose-build.png)

![Build finalizado - 4 contenedores creados](screenshots/05-docker-compose-build-finished.png)

---

## 🔍 3. Verificación de contenedores desplegados

### Inspección detallada de HAProxy

```bash
docker inspect haproxy
```

![docker inspect haproxy](screenshots/06-docker-inspect-haproxy.png)

### Puertos publicados

```bash
docker port haproxy
```

![docker port haproxy](screenshots/07-docker-port-haproxy.png)

### Estado de los servicios (Docker Compose)

```bash
docker compose ps
```

![docker compose ps](screenshots/08-docker-compose-ps.png)

### Redes disponibles

```bash
docker network ls
```

![docker network ls](screenshots/09-docker-network-ls.png)

### Contenedores activos

```bash
docker ps
```

![docker ps - 4 contenedores activos](screenshots/10-docker-ps.png)

---

## 🌐 4. Pruebas de funcionamiento

### Conexión vía curl

```bash
curl http://localhost
```

![curl http://localhost - balanceo de carga](screenshots/11-curl-localhost-balanceo.png)

> **Resultado:** la conexión a la base de datos es exitosa. El error de la tabla `usuarios` es esperado, ya que el script `init-db.sql` no creó dicha tabla (no afecta la validación de la arquitectura). Lo importante es observar el campo `SERVER_ADDR`, que **alterna entre distintas IPs** (`172.18.0.4` y `172.18.0.3`), confirmando que **HAProxy está distribuyendo las peticiones entre `web1` y `web2`**.

### Verificación desde el navegador

`http://localhost`

![Vista desde el navegador](screenshots/12-navegador-localhost.png)

---

## ⚙️ 5. Administración y diagnóstico

### Configuración activa de HAProxy (bind mount)

```bash
docker exec haproxy sh -c 'cat /usr/local/etc/haproxy/haproxy.cfg'
```

![Configuración de haproxy.cfg montada en el contenedor](screenshots/13-haproxy-cfg.png)

Esto confirma el algoritmo de balanceo (`roundrobin`) y los backends definidos (`web1:80`, `web2:80`).

### Logs de HAProxy

```bash
docker logs haproxy
```

![docker logs haproxy](screenshots/14-docker-logs-haproxy.png)

### Resolución DNS interna (web1 → mariadb)

```bash
docker exec web1 getent hosts mariadb
```

![Resolución DNS interna desde web1 hacia mariadb](screenshots/15-getent-hosts-mariadb.png)

Esto demuestra que la red `webnet` resuelve correctamente los nombres de servicio dentro del entorno Docker.

### Inspección de la red privada

```bash
docker network inspect proyecto_webnet
```

![docker network inspect proyecto_webnet](screenshots/16-network-inspect.png)

Se observan los 4 contenedores conectados a la red `proyecto_webnet`, cada uno con su IP interna asignada dentro del rango `172.18.0.0/16`.

### Uso de recursos

```bash
docker stats --no-stream
```

![docker stats --no-stream](screenshots/17-docker-stats.png)

### Procesos dentro de un contenedor

```bash
docker top web1
```

![docker top web1 - procesos Apache activos](screenshots/18-docker-top-web1.png)

---

## ✅ Conclusiones

- Se logró desplegar exitosamente una arquitectura de **balanceo de carga HTTP** utilizando Docker Compose, con HAProxy distribuyendo el tráfico entre dos servidores web idénticos (`web1`, `web2`).
- Se comprobó la **comunicación interna entre contenedores** mediante resolución DNS automática provista por la red `bridge` privada de Docker (`proyecto_webnet`).
- Se validó la **persistencia de configuración** mediante bind mounts (`haproxy.cfg`).
- Se documentaron y ejecutaron los principales comandos de administración de contenedores: inspección, logs, ejecución de comandos internos (`exec`), estadísticas de recursos y diagnóstico de red.

## 👤 Autor

Josué Leiva Mora — Universidad Latina de Costa Rica
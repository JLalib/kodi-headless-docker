# 🎬 Kodi Headless Docker

[![GitHub](https://img.shields.io/badge/GitHub-Repo-blue?logo=github)](https://github.com/linuxserver-archive/docker-kodi-headless)
[![Docker](https://img.shields.io/badge/Docker-linuxserver%2Fkodi--headless-blue?logo=docker)](https://hub.docker.com/r/linuxserver/kodi-headless)
[![License](https://img.shields.io/badge/License-GPL--3.0-green)](https://github.com/linuxserver-archive/docker-kodi-headless/blob/master/LICENSE)

> ⚠️ **DEPRECADO**: Esta imagen está archivada y ya no recibe mantenimiento ni soporte por parte de LinuxServer.io. Úsala solo para mantener configuraciones existentes basadas en Kodi Leia 18.5.

## 📋 Descripción general

**Kodi Headless** es una imagen de Docker archivada que proporciona una instalación de Kodi sin interfaz gráfica (headless) dentro de un contenedor. Su propósito principal es permitir actualizaciones de biblioteca en configuraciones MySQL/MariaDB compartidas sin necesidad de mantener un sistema reproductor encendido permanentemente.

La imagen está basada en Ubuntu 18.04 Bionic con s6 overlay para gestión de procesos, y compila Kodi 18.5 Leia desde fuente con parches específicos para funcionamiento headless (sin X11, OpenGL, PulseAudio, ALSA, udev, D-Bus, Bluetooth, CEC).

## ✨ Características principales

- **Ejecución headless**: Kodi compilado sin dependencias gráficas para funcionar en servidores sin pantalla
- **Compatibilidad MySQL/MariaDB**: Diseñado para conectarse a base de datos compartida y realizar tareas de actualización y limpieza de biblioteca
- **Interfaz web y WebSockets**: Expone puerto 8080 (interfaz web) y 9090 (WebSockets) para control remoto e integración con herramientas como CouchPotato
- **Soporte multi-arquitectura**: Dockerfiles para x86-64, aarch64 y armhf con parches específicos por versión (Helix, Isengard, Jarvis, Krypton, Leia)
- **Gestión de permisos PUID/PGID**: Evita problemas de permisos en volúmenes mapeados mediante variables de entorno
- **Addons compilados**: Incluye vfs.libarchive y vfs.rar (requiere activación manual en interfaz web en rama Leia)

## 📋 Requisitos del sistema

- Docker Engine instalado
- Directorio en el host para persistir configuración (`/config/.kodi`)
- Usuario y grupo en el host con IDs conocidos para PUID/PGID
- Zona horaria válida para variable `TZ` (ej. `Europe/Madrid`)
- Servidor MySQL/MariaDB accesible para biblioteca compartida (opcional pero recomendado)

## 🐳 Instalación

### Docker CLI

```bash
docker create --name=kodi-headless \
  -v /ruta/host/config:/config/.kodi \
  -e PGID=1001 \
  -e PUID=1001 \
  -e TZ=Europe/Madrid \
  -p 8080:8080 \
  -p 9090:9090 \
  -p 9777:9777/udp \
  linuxserver/kodi-headless
```

### Docker Compose

```yaml
version: "3"
services:
  kodi-headless:
    image: linuxserver/kodi-headless
    container_name: kodi-headless
    environment:
      - PUID=1001
      - PGID=1001
      - TZ=Europe/Madrid
    volumes:
      - /ruta/host/config:/config/.kodi
    ports:
      - "8080:8080"
      - "9090:9090"
      - "9777:9777/udp"
    restart: unless-stopped
```

## ⚙️ Configuración

1. **Variables de entorno obligatorias**:
   - `PUID`: User ID del usuario en el host (ej. `1001`)
   - `PGID`: Group ID del grupo en el host (ej. `1001`)
   - `TZ`: Zona horaria (ej. `Europe/Madrid`)

2. **Volúmenes**:
   - `/config/.kodi`: Directorio de configuración persistente (userdata, addons, bases de datos locales)

3. **Puertos expuestos**:
   - `8080`: Interfaz web HTTP
   - `9090`: WebSockets para JSON-RPC
   - `9777/udp`: Descubrimiento y comunicación ESALL

4. **Versiones de Kodi mediante tags**:
   - `linuxserver/kodi-headless:Leia` (por defecto, Kodi 18.5)
   - `linuxserver/kodi-headless:Krypton`
   - `linuxserver/kodi-headless:Jarvis`
   - `linuxserver/kodi-headless:Isengard`
   - `linuxserver/kodi-headless:Helix`

## 🚀 Primeros pasos

1. **Crear directorio de configuración en el host**:
   ```bash
   mkdir -p /ruta/host/config
   chown -R 1001:1001 /ruta/host/config
   ```

2. **Desplegar el contenedor** usando Docker Compose o CLI (ver sección Instalación)

3. **Acceder a la interfaz web** en `http://IP_HOST:8080`
   - Usuario por defecto: `kodi`
   - Contraseña por defecto: `kodi`

4. **Configurar base de datos MySQL/MariaDB** editando `advancedsettings.xml` en `/ruta/host/config/.kodi/userdata/` (ver sección Configuración avanzada)

5. **Activar addon RAR** (solo Leia): Interfaz web → Ajustes → Add-ons → Mis add-ons → VFS RAR Archive Support → Habilitar

## 💡 Casos de uso

- Actualización automática de biblioteca Kodi compartida vía MySQL/MariaDB sin encender reproductores
- Limpieza de biblioteca (library cleaning) programada en entorno headless
- Integración con automatizadores (CouchPotato, Sonarr, Radarr) para notificar escaneos mediante API JSON-RPC sobre WebSockets
- Entornos de servidor sin interfaz gráfica donde se requiere solo la lógica de biblioteca de Kodi

## 🔒 Acceso remoto seguro

Para exponer la interfaz web de forma segura:

1. **Reverse proxy** (Nginx/Traefik) con autenticación y TLS
2. **VPN** (WireGuard, Tailscale) para acceso a red local
3. **Autenticación básica** en proxy + HTTPS obligatorio
4. **Cambiar credenciales por defecto** en interfaz web inmediatamente

## 🛠️ Gestión y mantenimiento

### Actualización de imagen (deprecada)
```bash
# El proyecto no recibe actualizaciones oficiales
# Para reconstruir localmente con cambios:
git clone https://github.com/linuxserver-archive/docker-kodi-headless
cd docker-kodi-headless
docker build -t kodi-headless-custom .
```

### Backup de configuración
```bash
tar -czf kodi-headless-backup-$(date +%F).tar.gz /ruta/host/config
```

### Monitoreo de logs
```bash
docker logs -f kodi-headless
```

### Acceso a consola del contenedor
```bash
docker exec -it kodi-headless /bin/bash
```

### Configuración avanzada: MySQL/MariaDB
Edita `/ruta/host/config/.kodi/userdata/advancedsettings.xml`:

```xml
<advancedsettings>
  <videodatabase>
    <type>mysql</type>
    <host>192.168.1.100</host>
    <port>3306</port>
    <user>kodi</user>
    <pass>kodi</pass>
    <name>kodi_video</name>
  </videodatabase>
  <musicdatabase>
    <type>mysql</type>
    <host>192.168.1.100</host>
    <port>3306</port>
    <user>kodi</user>
    <pass>kodi</pass>
    <name>kodi_music</name>
  </musicdatabase>
</advancedsettings>
```

### Prevención de pérdida de base de datos
Si el contenedor realizará tareas más allá de actualizaciones (ej. limpieza), copia `sources.xml` desde la máquina que hizo el escaneo inicial:

```bash
cp /origen/.kodi/userdata/sources.xml /ruta/host/config/.kodi/userdata/
```

## 📝 Licencia

Este proyecto está licenciado bajo **GPL-3.0** - ver el archivo [LICENSE](https://github.com/linuxserver-archive/docker-kodi-headless/blob/master/LICENSE) para detalles.

---

> **Nota**: Esta documentación está basada en el post original: [Kodi Headless en Docker: Contenedor sin interfaz gráfica para actualización de bibliotecas MySQL](https://genbyte.blogspot.com/2026/11/kodi-headless-en-docker-contenedor-sin.html)
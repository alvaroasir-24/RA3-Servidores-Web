# T2. Apache y Nginx: instalación, módulos, URLs y sitios virtuales (criterios b, c, d)

## Parte A — Instalación y endurecimiento (criterio b)

### 1. Instalación, versiones, MPM, módulos y puertos

#### Apache (`web-apache`, `172.31.17.33`)
```bash
apache2 -v
apache2ctl -V | grep -E "Server version|Server MPM"
```
```text
Server version: Apache/2.4.71 (Debian)
Server built:   2026-11-11T12:54:19
Server MPM:     event
```
**Interpretación:** Apache 2.4.71 está instalado en Debian 13 operando con el MPM `event` (basado en hilos asíncronos, el más eficiente de Apache).

#### Nginx (`web-nginx`, `172.31.33.114`, puerto `8080`)
Se instaló Nginx en la Máquina 2 configurado en el puerto `8080` para convivir sin colisiones con Varnish (`:80`) y HAProxy (`:443`):
```bash
nginx -V
ss -tlnp | grep -E "nginx|varnish|haproxy"
```
```text
nginx version: nginx/1.26.3
built with OpenSSL 3.5.7 9 Jun 2026 (running with OpenSSL 3.5.5 27 Jan 2026)
TLS SNI support enabled
configure arguments: ... --with-http_ssl_module --with-http_stub_status_module --with-http_realip_module --with-http_v2_module --with-http_v3_module ...
```
```text
LISTEN 0 4096 0.0.0.0:443  0.0.0.0:* users:(("haproxy",pid=692,fd=9))
LISTEN 0 511  0.0.0.0:8080 0.0.0.0:* users:(("nginx",pid=1283,fd=5),("nginx",pid=1282,fd=5),("nginx",pid=1281,fd=5))
LISTEN 0 511  [::]:8080    [::]:*    users:(("nginx",pid=1283,fd=6),("nginx",pid=1282,fd=6),("nginx",pid=1281,fd=6))
```
**Interpretación:** Nginx 1.26.3 corre con soporte SNI, HTTP/2, HTTP/3 y `stub_status` escuchando en el puerto `8080` sin interferir con los servicios de frontend.

---

### 2. Endurecimiento (`ServerTokens Prod`, `ServerSignature Off`, `server_tokens off`)

- **Apache ([security.conf](../configs/security.conf)):** Se configuró `ServerTokens Prod` y `ServerSignature Off`, además de `ServerName web-apache.asir.lan` en `/etc/apache2/apache2.conf` para suprimir el aviso `AH00558`.
- **Nginx ([nginx.conf](../configs/nginx.conf)):** Se aseguró `server_tokens off;` dentro del bloque `http {}`.

#### Comprobación antes y después con `curl -I`
```bash
# Apache ANTES:
HTTP/1.1 200 OK
Server: Apache/2.4.71 (Debian)

# Apache DESPUÉS:
HTTP/1.1 200 OK
Server: Apache

# Nginx DESPUÉS:
curl -sI http://127.0.0.1:8080/ | grep -iE "HTTP|Server"
HTTP/1.1 200 OK
Server: nginx
```
**Interpretación:** Al ocultar la versión exacta y el sistema operativo en la cabecera `Server`, se reduce la superficie de información expuesta ante escáneres automáticos de vulnerabilidades.

---

### 3. Validación de sintaxis y diferencia entre `reload` y `restart`
- **Validación previa:** Antes de aplicar cambios en producción se ejecuta siempre `apache2ctl -t` (o `apache2ctl configtest`) y `nginx -t`.
- **Por qué se valida antes:**
  - **`reload`** (`SIGHUP` en Nginx / *graceful* en Apache): relee la configuración sin cortar las conexiones activas; si hay un error de sintaxis, no aplica la nueva configuración y mantiene la anterior en memoria.
  - **`restart`**: detiene completamente el servicio y lo vuelve a arrancar cortando todas las conexiones; si hay un error de sintaxis, **el servicio queda caído** hasta corregirlo.

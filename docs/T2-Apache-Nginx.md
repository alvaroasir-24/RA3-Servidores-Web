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

---

## Parte B — Sitios virtuales (criterio d)

### 4. Sitios virtuales en Apache (`web1`, `web2`, `panel-8080`)
Se configuraron tres VirtualHosts en Apache:
- `web1.asir.lan` ([apache-web1.conf](../configs/apache-web1.conf)): `DocumentRoot /var/www/web1`, logs propios (`web1-access.log`, `web1-error.log`) y `Options -Indexes`.
- `web2.asir.lan` ([apache-web2.conf](../configs/apache-web2.conf)): `DocumentRoot /var/www/web2`, logs propios (`web2-access.log`, `web2-error.log`) y `Options -Indexes`.
- `panel.asir.lan` por puerto **`8080`** ([apache-panel-8080.conf](../configs/apache-panel-8080.conf)): `DocumentRoot /var/www/panel`, con `Listen 8080` en `/etc/apache2/ports.conf` y acceso restringido por IP (`Require ip 192.168.10.0/24 172.31.0.0/16 127.0.0.1`).

### 5. Comprobación con `apache2ctl -S` y página neutra por defecto
```bash
apache2ctl -S
```
```text
VirtualHost configuration:
*:443                  amr234.ddns.net (/etc/apache2/sites-enabled/default-ssl.conf:1)
*:8080                 panel.asir.lan (/etc/apache2/sites-enabled/panel-8080.conf:1)
*:80                   is a NameVirtualHost
         default server default.asir.lan (/etc/apache2/sites-enabled/000-default.conf:1)
         port 80 namevhost default.asir.lan (/etc/apache2/sites-enabled/000-default.conf:1)
         port 80 namevhost web1.asir.lan (/etc/apache2/sites-enabled/web1.conf:1)
         port 80 namevhost web2.asir.lan (/etc/apache2/sites-enabled/web2.conf:1)
```
**Interpretación:** Cuando llega una petición por IP sin cabecera `Host` conocida, Apache sirve el **primer VirtualHost** definido para ese puerto; dejando [000-default.conf](../configs/apache-000-default.conf) primero apuntando a `/var/www/neutra`, cualquier dominio desconocido recibe una página neutra en lugar de exponer `web1` o `web2`.

```bash
curl -s -H "Host: web1.asir.lan" http://127.0.0.1/
# <h1>Sitio Web 1 (web1.asir.lan)</h1>
curl -s -H "Host: web2.asir.lan" http://127.0.0.1/
# <h1>Sitio Web 2 (web2.asir.lan)</h1>
curl -s http://127.0.0.1/
# <h1>Pagina Neutra (Dominio no configurado)</h1>
curl -s http://127.0.0.1:8080/
# <h1>Panel Interno (Puerto 8080)</h1>
```

---

### 6. Nginx: `intranet.asir.lan` y `default_server` con `return 444`
En [nginx-default.conf](../configs/nginx-default.conf) se definió `default_server` con `return 444;` para cerrar la conexión sin enviar respuesta ante peticiones con `Host` desconocido:
```bash
curl -i -H "Host: x.asir.lan" http://127.0.0.1:8080/
```
```text
curl: (52) Empty reply from server
```
**Interpretación:** El código interno `444` de Nginx corta inmediatamente el socket TCP sin devolver cabeceras ni cuerpo HTTP, protegiendo al servidor frente a escaneos por IP o dominios no autorizados.

---

### 7. Ejercicio de selección de `location` en Nginx
Se añadieron los 6 bloques `location` en [nginx-intranet.conf](../configs/nginx-intranet.conf) y se probaron las 7 rutas:

| Petición | Respuesta | Bloque ganador y explicación |
| :--- | :---: | :--- |
| `/` | **A** | `location /` — único prefijo que coincide. |
| `/docs/` | **F** | `location = /docs/` — la coincidencia exacta (`=`) tiene máxima prioridad y detiene la búsqueda. |
| `/docs/guia.html` | **B** | `location /docs/` — gana por ser el prefijo más largo frente a `/`, y no coincide ninguna regex. |
| `/docs/guia.pdf` | **E** | `location ~ ^/docs/.*\.pdf$` — tras encontrar el prefijo `B`, Nginx evalúa las expresiones regulares y `E` coincide. |
| `/docs/logo.PNG` | **D** | `location ~* \.(png\|css)$` — la regex insensible a mayúsculas (`~*`) coincide con `.PNG` y prevalece sobre el prefijo `B`. |
| `/static/logo.png` | **C** | `location ^~ /static/` — el modificador `^~` detiene la evaluación de expresiones regulares, evitando que entre `D`. |
| `/img/logo.png` | **D** | `location ~* \.(png\|css)$` — gana la regex sobre el prefijo genérico `/`. |

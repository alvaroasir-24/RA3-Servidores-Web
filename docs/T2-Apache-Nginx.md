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

![T2 - Apache versión, MPM y estado](../capturas/T2/t2_01_apache_version_mpm.png)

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

![T2 - Nginx versión, estado y puertos](../capturas/T2/t2_05_nginx_status_puertos.jpg)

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

![T2 - Endurecimiento Apache ServerTokens Prod](../capturas/T2/t2_02_apache_servertokens.png)

---

### 3. Validación de sintaxis y diferencia entre `reload` y `restart`
- **Prueba de detección de error de sintaxis:**
  ```bash
  # Apache (directiva errónea / falta de configuración válida):
  sudo apache2ctl -t -f /tmp/bad_apache.conf
  # AH00534: apache2: Configuration error: No MPM loaded.

  # Nginx (falta ";" tras server_tokens off):
  sudo nginx -t -c /tmp/bad_nginx.conf
  # 2026/12/02 08:03:01 [emerg] 1834#1834: unexpected "}" in /tmp/bad_nginx.conf:3
  # nginx: configuration file /tmp/bad_nginx.conf test failed
  ```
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

![T2 - Apache VirtualHosts apache2ctl -S](../capturas/T2/t2_03_apache_vhosts.png)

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

> **Nota de estado actual en AWS:** Tras realizar y verificar estas pruebas (`neutra` y `return 444`), se restauró `/var/www/html` en `apache-000-default.conf` y se dejó `nginx-intranet.conf` como `default_server` (`server_name _;`) con la página por defecto `Welcome to nginx!` para permitir el acceso directo por IP pública desde el navegador durante las prácticas siguientes.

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

---

## Parte C — Módulos y mapeo de URLs (criterio c)

### 8. Gestión de módulos en Apache (`apache2ctl -M`)
```bash
# Antes:
apache2ctl -M | grep -E "rewrite|headers|userdir|status|autoindex"
 autoindex_module (shared)
 rewrite_module (shared)
 status_module (shared)

# Cambios aplicados:
a2enmod rewrite headers userdir status
a2dismod -f autoindex
systemctl restart apache2

# Después:
apache2ctl -M | grep -E "rewrite|headers|userdir|status|autoindex"
 headers_module (shared)
 rewrite_module (shared)
 status_module (shared)
 userdir_module (shared)
```
**Interpretación:** Se habilitaron `headers` y `userdir` (junto a `rewrite` y `status`) y se deshabilitó `autoindex` para impedir listados automáticos de directorios.

---

### 9. Alias, redirecciones 301, URLs amigables y `last` vs `break`

Configurados en [apache-web1.conf](../configs/apache-web1.conf) y [nginx-intranet.conf](../configs/nginx-intranet.conf):

1. **`/docs` → `/srv/documentacion` (`Alias` / `alias`):**
   ```bash
   curl -sI -H "Host: web1.asir.lan" http://127.0.0.1/docs/
   # HTTP/1.1 200 OK
   curl -sI -H "Host: intranet.asir.lan" http://127.0.0.1:8080/docs/
   # HTTP/1.1 200 OK
   ```
   **Interpretación:** El servidor mapea la ruta URL `/docs/` a una carpeta fuera del `DocumentRoot` (`/srv/documentacion/`) de forma transparente para el usuario.

2. **`/viejo` → `/nuevo` (Redirección externa `301`):**
   ```bash
   curl -sI -H "Host: web1.asir.lan" http://127.0.0.1/viejo
   # HTTP/1.1 301 Moved Permanently | Location: http://web1.asir.lan/nuevo
   curl -sI -H "Host: intranet.asir.lan" http://127.0.0.1:8080/viejo
   # HTTP/1.1 301 Moved Permanently | Location: http://intranet.asir.lan:8080/nuevo
   ```
   **Interpretación:** El servidor responde `301 Moved Permanently` indicando al cliente en la cabecera `Location` la nueva URL a la que debe redirigirse.

3. **URL amigable `/articulo/42` → `/articulo.php?id=42` (Reescritura interna):**
   ```bash
   curl -sI -H "Host: web1.asir.lan" http://127.0.0.1/articulo/42
   # HTTP/1.1 200 OK
   curl -s -H "Host: intranet.asir.lan" http://127.0.0.1:8080/articulo/42
   # HTTP/1.1 200 OK | Interno OK -> uri=/articulo.php args=id=42
   ```
   **Interpretación:** La reescritura ocurre internamente en el servidor devolviendo `200 OK` sin redirección, por lo que el navegador conserva la URL limpia `/articulo/42`.

![T2 - Módulos y mapeos URL en Apache](../capturas/T2/t2_04_apache_modulos_urls.png)

4. **Diferencia entre `rewrite ... last` y `rewrite ... break` en Nginx:**
   ```bash
   curl -s -H "Host: intranet.asir.lan" http://127.0.0.1:8080/test-last/algo
   # Entro en /destino-last/ gracias a last

   curl -s -H "Host: intranet.asir.lan" http://127.0.0.1:8080/test-break/algo
   # 404 Not Found
   ```
   **Interpretación:** Con **`last`**, Nginx detiene el bloque actual y vuelve a buscar un nuevo `location` para la URI reescrita (entrando en `/destino-last/`); con **`break`**, detiene las reescrituras y permanece en el `location` actual buscando el fichero en disco (produciendo `404` al no existir `/var/www/intranet/destino-break/algo`).

---

### 10. Cabeceras de seguridad y herencia de `add_header` en Nginx
```bash
curl -sI -H "Host: intranet.asir.lan" http://127.0.0.1:8080/ | grep -iE "HTTP|X-"
# HTTP/1.1 200 OK
# X-Content-Type-Options: nosniff
# X-Frame-Options: SAMEORIGIN

curl -sI -H "Host: intranet.asir.lan" http://127.0.0.1:8080/sin-herencia | grep -iE "HTTP|X-"
# HTTP/1.1 200 OK
# X-Solo-Este: 1
```
**¿Qué pasa en Nginx si añades otro `add_header` dentro de un `location`?**  
En Nginx, las directivas `add_header` de un bloque hijo (`location`) **anulan por completo todos los `add_header` heredados** del bloque padre (`server` o `http`). Por eso, en `/sin-herencia` desaparecieron `X-Content-Type-Options` y `X-Frame-Options` al definir `X-Solo-Este`.

![T2 - Mapeos, last/break y cabeceras en Nginx](../capturas/T2/t2_06_nginx_urls_headers.png)

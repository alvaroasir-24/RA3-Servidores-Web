# T3. Autenticación y control de acceso (criterio e)

## 1. Autenticación y control de acceso en Apache (`web1.asir.lan`)

Se habilitaron los módulos `auth_digest` y `authz_groupfile` y se configuraron las zonas protegidas en [apache-web1.conf](../configs/apache-web1.conf):

- **`/privado` (Basic con bcrypt):** Fichero `/etc/apache2/.htpasswd` generado con `htpasswd -bcB` para `ana` y `luis`.
- **`/digest` (Digest):** Fichero `/etc/apache2/.htdigest` con el *realm* `"Zona Digest"`.
- **`/lan` (Solo red interna):** `Require ip 192.168.10.0/24 172.31.0.0/16 127.0.0.1` sin contraseña.
- **`/mixto` (`<RequireAll>` vs `<RequireAny>`):** Combinando IP interna y usuario válido.
- **`/grupo` (`AuthGroupFile`):** Fichero `/etc/apache2/.htgroup` (`profes: ana`) con `Require group profes`.

### Pruebas de `/privado`, `/grupo` y códigos `401` (`WWW-Authenticate`)
```bash
curl -sI -H "Host: web1.asir.lan" http://127.0.0.1/privado/ | grep -iE "HTTP|WWW-Authenticate"
# HTTP/1.1 401 Unauthorized
# WWW-Authenticate: Basic realm="Zona Privada"
```
- `ana:asir2026` en `/privado` → **`200 OK`** | Credenciales erróneas (`ana:mal`) → **`401`**
- `ana:asir2026` en `/grupo` → **`200 OK`** | `luis:asir2026` (no pertenece a `profes`) → **`401`**

![T3 - Basic y Grupo en Apache](../capturas/T3/t3_01_apache_basic_grupo.png)

### Fallo de *realm* en `/digest`
En autenticación **Digest**, el hash MD5 almacenado en `.htdigest` se calcula incluyendo `usuario:realm:contraseña`. Al cambiar `AuthName` en `web1.conf` a `"Otro Realm"`, el cliente calcula un hash distinto al guardado y Apache rechaza la petición con **`401`**:
```text
digest OK: 200
digest realm distinto: 401
```
![T3 - Digest y fallo de realm](../capturas/T3/t3_02_apache_digest_realm.png)

---

## 2. Uso de `.htaccess` en `/proyectos/` (`AllowOverride None` vs `AuthConfig`)

Fichero `/var/www/web1/proyectos/.htaccess`:
```apache
AuthType Basic
AuthName "Proyectos Protegidos"
AuthUserFile /etc/apache2/.htpasswd
Require valid-user
```
- Con **`AllowOverride None`**, Apache ignora el `.htaccess` y responde **`200`** sin pedir credenciales.
- Con **`AllowOverride AuthConfig`**, Apache aplica el `.htaccess` y exige autenticación (**`401`** sin credenciales, **`200`** con `ana:asir2026`).
- **Coste de rendimiento:** Habilitar `AllowOverride` obliga a Apache a buscar y leer ficheros `.htaccess` en cada nivel de directorio en cada petición (`stat()` continuos en disco), por lo que en producción se recomienda `AllowOverride None` y centralizar las reglas en el *VirtualHost*.

![T3 - .htaccess AllowOverride None vs AuthConfig](../capturas/T3/t3_03_apache_htaccess.png)

---

## 3. Control por IP (`/lan`) y acceso mixto (`<RequireAll>` vs `<RequireAny>`)

- Desde una IP externa (`PC214`), `/lan` devuelve **`403 Forbidden`**.
- En `/mixto` con **`<RequireAll>`** (IP interna **Y** usuario), incluso enviando `ana:asir2026` desde fuera devuelve **`403 Forbidden`**.
- Al cambiar a **`<RequireAny>`** (IP interna **O** usuario), desde fuera sin credenciales devuelve **`401`**, y con `ana:asir2026` accede con **`200 OK`**.

![T3 - /lan y RequireAll desde fuera](../capturas/T3/t3_04_apache_lan_requireall.png)

![T3 - RequireAny desde fuera](../capturas/T3/t3_05_apache_requireany.png)

---

## 4. Nginx `/admin/` (`satisfy all` y `satisfy any`)

Configurado en [nginx-intranet.conf](../configs/nginx-intranet.conf) combinando `allow` (red local/VPC) + `deny all` + `auth_basic`:

| Modo | Origen | Credenciales | Código HTTP |
| :--- | :--- | :--- | :---: |
| **`satisfy all`** | Local (`127.0.0.1`) | Sin credenciales | **`401`** |
| **`satisfy all`** | Local (`127.0.0.1`) | `ana:asir2026` | **`200`** |
| **`satisfy all`** | Externo (`PC214`) | Sin credenciales | **`403`** |
| **`satisfy all`** | Externo (`PC214`) | `ana:asir2026` | **`403`** |
| **`satisfy any`** | Local (`127.0.0.1`) | Sin credenciales | **`200`** |
| **`satisfy any`** | Externo (`PC214`) | Sin credenciales | **`401`** |
| **`satisfy any`** | Externo (`PC214`) | `ana:asir2026` | **`200`** |

![T3 - Nginx satisfy all local](../capturas/T3/t3_06_nginx_satisfy_all_local.png)

![T3 - Nginx satisfy all fuera](../capturas/T3/t3_07_nginx_satisfy_all_fuera.png)

![T3 - Nginx satisfy any local](../capturas/T3/t3_08_nginx_satisfy_any_local.png)

![T3 - Nginx satisfy any fuera](../capturas/T3/t3_09_nginx_satisfy_any_fuera.png)

---

## 5. Captura Wireshark de autenticación Basic sobre HTTP y conclusión de seguridad

Al capturar con Wireshark (`ip.addr == 98.84.156.22 && tcp.port == 80`) la petición `GET /privado/`, se observa en texto claro la cabecera `Authorization: Basic YW5hOmFzaXIyMDI2`, que decodificada con Base64 revela directamente las credenciales:
```bash
echo "YW5hOmFzaXIyMDI2" | base64 -d
# ana:asir2026
```

![T3 - Captura Wireshark Basic Auth](../capturas/T3/t3_10_wireshark_basic_auth.png)

![T3 - Decodificación Base64 de Authorization](../capturas/T3/t3_11_base64_decode.png)

**Conclusión de seguridad:** La autenticación Basic sobre HTTP plano **no cifra** la contraseña, solo la codifica en Base64 (trivialmente reversible). Por tanto, en entornos reales **nunca debe usarse Basic sin HTTPS/TLS** (que cifra toda la petición HTTP, incluida la cabecera `Authorization`, como se comprobará en **T4**).

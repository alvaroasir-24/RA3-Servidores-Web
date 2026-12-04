# T4. CA propia y HTTPS endurecido (criterios f, g)

## Parte A — Certificados digitales y CA propia (criterio f)

### 1. Creación de la CA raíz propia (`ASIR Root CA`)
En el nodo CA (`PC214`, carpeta `~/ca-asir`), se generó la clave privada RSA de 4096 bits protegida con `chmod 600` y su certificado raíz autofirmado con validez de 10 años (3.650 días):
```bash
openssl genrsa -out ca.key 4096
chmod 600 ca.key
openssl req -x509 -new -nodes -key ca.key -sha256 -days 3650 \
  -subj "/C=ES/ST=Madrid/L=Madrid/O=ASIR/CN=ASIR Root CA" \
  -out ca.crt
```
![T4 - Creación de ASIR Root CA](../capturas/T4/t4_01_ca_raiz.png)

---

### 2. Generación de claves y CSR en cada servidor web
Cada servidor generó su propia clave privada (`chmod 600`) y su solicitud CSR en `/etc/ssl/asir/`:
- **Apache (`ip-172-31-17-33`):** `web1.asir.lan` y `web2.asir.lan`
- **Nginx / HAProxy (`ip-172-31-33-114`):** `intranet.asir.lan` y `www.asir.lan`

> **Principio de seguridad:** Las claves privadas (`.key`) nunca abandonan su servidor; únicamente se transfirieron los ficheros `.csr` a la CA.

![T4 - Claves y CSR en Apache](../capturas/T4/t4_02_csr_apache.png)

![T4 - Claves y CSR en Nginx/HAProxy](../capturas/T4/t4_03_csr_nginx.png)

---

### 3. Firma con SAN, `serverAuth` (397 días) y verificación
En la CA se firmaron los 4 CSR añadiendo `basicConstraints = CA:FALSE`, `keyUsage = digitalSignature, keyEncipherment`, `extendedKeyUsage = serverAuth` y `subjectAltName = DNS:<dominio>.asir.lan` con validez de **397 días**, verificando sujeto, emisor, fechas, SAN y cadena de confianza:
```bash
openssl x509 -in certs/web1.crt -noout -subject -issuer -dates -ext subjectAltName
openssl verify -CAfile ca.crt certs/*.crt
# certs/intranet.crt: OK | certs/web1.crt: OK | certs/web2.crt: OK | certs/www.crt: OK
```
![T4 - Firma y verificación de certificados](../capturas/T4/t4_04_firmar_verificar_certs.jpg)

---

### 4. Instalación de la CA en el cliente (`PC214`)
Se enviaron los certificados `.crt` firmados a `/etc/ssl/asir/` de cada servidor y se instaló `ca.crt` en el almacén de confianza del sistema cliente (`update-ca-certificates`) y de Firefox:
```bash
sudo cp ~/ca-asir/ca.crt /usr/local/share/ca-certificates/asir-root-ca.crt
sudo update-ca-certificates
```
![T4 - Envío de certificados e instalación de CA en cliente](../capturas/T4/t4_05_instalar_ca_cliente.jpg)

*(Nota: En entornos reales de aula no sirve Let's Encrypt público porque exige dominios públicos resolubles por DNS desde Internet y validación HTTP-01/DNS-01 contra sus servidores, lo cual no es posible con redes internas `192.168.10.0/24` y dominios privados `.lan`; en AWS sí se utilizó Let's Encrypt previamente para el dominio público `amr234.ddns.net`).*

---

## Parte B — Comunicaciones seguras y endurecimiento TLS (criterio g)

### 5. HTTPS con SNI y política TLS endurecida en Apache y Nginx
Se configuraron los VirtualHosts HTTPS en **Apache** ([apache-web-ssl.conf](../configs/apache-web-ssl.conf), `web1.asir.lan` y `web2.asir.lan` compartiendo `:443` mediante SNI, más redirección `301` en [apache-web2.conf](../configs/apache-web2.conf)) y en **Nginx** ([nginx-intranet-ssl.conf](../configs/nginx-intranet-ssl.conf), `intranet.asir.lan` en `:8443 ssl` con HTTP/2), aplicando las siguientes medidas (perfil *intermediate* de Mozilla / guía CCN-CERT BP/07):
- **Solo TLS 1.2 y TLS 1.3:** Deshabilita SSLv3, TLS 1.0 y TLS 1.1 por vulnerabilidades criptográficas conocidas (POODLE, BEAST, cifrados débiles).
- **`SSLSessionTickets Off` / `ssl_session_tickets off;`:** Desactiva los *session tickets* para preservar el *Perfect Forward Secrecy (PFS)* si no se rotan las claves de ticket.
- **HSTS (`Strict-Transport-Security: max-age=31536000; includeSubDomains`):** Obliga al navegador a usar siempre HTTPS durante un año, previniendo ataques *SSL stripping*.
- **Redirección `301` HTTP → HTTPS y cabeceras de seguridad:** `X-Content-Type-Options: nosniff` y `X-Frame-Options: SAMEORIGIN`.

![T4 - VirtualHosts HTTPS con SNI en Apache](../capturas/T4/t4_06_apache_https_sni.png)

![T4 - HTTPS endurecido en Nginx (:8443)](../capturas/T4/t4_07_nginx_https_8443.jpg)

---

### 6. Pruebas de verificación (`openssl s_client` y `curl -I`)
```bash
# SNI devuelve el certificado correcto en la misma IP:443
openssl s_client -connect 34.235.165.183:443 -servername web1.asir.lan </dev/null 2>/dev/null | openssl x509 -noout -subject
# subject=C=ES, O=ASIR, CN=web1.asir.lan
openssl s_client -connect 34.235.165.183:443 -servername web2.asir.lan </dev/null 2>/dev/null | openssl x509 -noout -subject
# subject=C=ES, O=ASIR, CN=web2.asir.lan

# TLS 1.1 rechazado vs TLS 1.3 aceptado con Verify return code: 0 (ok)
openssl s_client -connect 34.235.165.183:443 -servername web1.asir.lan -tls1_1
openssl s_client -connect 34.235.165.183:443 -servername web1.asir.lan -tls1_3

# Redirección 301 y HSTS presente sin -k
curl -sI --resolve web2.asir.lan:80:34.235.165.183 http://web2.asir.lan/
curl -sI --resolve web2.asir.lan:443:34.235.165.183 https://web2.asir.lan/
```

![T4 - Pruebas SNI, TLS 1.1/1.3, 301 y HSTS](../capturas/T4/t4_08_pruebas_sni_tls_hsts.jpg)

---

### 7. Repetición de captura Wireshark (T3 sobre HTTPS)
Al capturar con Wireshark (`ip.addr == 34.235.165.183 && tcp.port == 443`) la petición `curl -u ana:asir2026 https://web1.asir.lan/privado/`:
- **¿Se ve la cabecera `Authorization`?** **No.** Toda la petición HTTP (incluido el usuario y la contraseña en Base64) viaja cifrada dentro de paquetes `TLSv1.3 Application Data`.
- **¿Qué sigue viéndose en claro?** El nombre del dominio solicitado (**`web1.asir.lan`**) dentro de la extensión **`server_name` (SNI)** del mensaje inicial **`Client Hello`**, necesario para que el servidor elija el certificado antes de establecer el túnel cifrado.

![T4 - Captura Wireshark sobre HTTPS mostrando SNI en claro y Application Data cifrado](../capturas/T4/t4_09_wireshark_https_sni.jpg)

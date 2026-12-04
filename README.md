# Servicios de Red e Internet — RA3: Servidores Web

Repositorio de prácticas de **RA3 (Administración de servidores web)** sobre **Debian 13 (Trixie)** en **Amazon Web Services (AWS)**, cubriendo Apache, Nginx, HAProxy, Varnish Cache, ApacheBench (`ab`), Gnuplot y GoAccess.

---

## Prerrequisitos para Replicar la Práctica

1. **Instancias y Red en AWS EC2:**
   - **2 instancias EC2 con Debian 13 (Trixie)** dentro de la misma VPC de AWS (con conectividad privada entre ellas, p. ej. `172.31.17.33` y `172.31.33.114`) y claves SSH `.pem` con permisos `chmod 400`.
   - **Security Groups:**
     - **Máquina 1 (Backend - Apache):** Entrada TCP `22` (SSH), `80` (HTTP, desde `0.0.0.0/0` para pruebas directas o restringido a `172.31.33.114/32` en producción) y `443` (HTTPS). Salida: *Todo el tráfico* (`0.0.0.0/0`) para repositorios `apt` y Certbot.
     - **Máquina 2 (Frontend - HAProxy + Varnish + Nginx):** Entrada TCP `22` (SSH), `80` (HTTP), `443` (HTTPS) y `8080` (Nginx) desde `0.0.0.0/0`. Salida: *Todo el tráfico* (`0.0.0.0/0`).

2. **Dominio y Certificados SSL/TLS:**
   - Dominio DNS dinámico (en esta práctica **No-IP**: `amr234.ddns.net`) apuntando a la IP pública de la **Máquina 2 (Frontend)**.
   - Certificado **Let's Encrypt** (`certbot`) unificando `fullchain.pem` y `privkey.pem` en un único `.pem` para HAProxy (`/etc/haproxy/certs/`).

3. **Paquetes necesarios por máquina:**
   - **Máquina 1 (Backend):**
     ```bash
     sudo apt update && sudo apt install -y apache2 apache2-utils goaccess certbot python3
     ```
   - **Máquina 2 (Frontend):**
     ```bash
     sudo apt update && sudo apt install -y varnish haproxy nginx apache2-utils gnuplot curl git
     ```
     *(Nota: al convivir Varnish en `:80` y Nginx en `:8080` en la misma máquina, configurar el puerto `8080` en Nginx antes de arrancar ambos servicios).*

4. **Equipo Cliente (PC local):**
   - `ssh`, `curl`, navegador web y **Wireshark** (para las capturas de tráfico HTTP y autenticación Basic de T1 y T3).
   - Resolución de los dominios locales de prueba en `/etc/hosts` (`web-apache.asir.lan`, `web1.asir.lan`, `web2.asir.lan`, `intranet.asir.lan`) o uso de `curl -H "Host: ..."`.

---

## Infraestructura Actual en AWS (2 Máquinas)

```text
Internet / Navegador
   │
   ├──► https://amr234.ddns.net (:443) ──► [ MÁQUINA 2: Frontend ] (172.31.33.114 / 54.172.37.215)
   │                                            ├─ HAProxy (:443)  ── Terminación SSL + HTTP/2 + X-Forwarded-For
   │                                            ├─ Varnish (:80)   ── Caché HTTP en RAM (HIT/MISS)
   │                                            └─ Nginx (:8080)   ── Servidor web secundario (default_server)
   │                                                    │
   │                                                    │ (Si hay MISS en Varnish → HTTP :80)
   │                                                    ▼
   └──► http://54.172.37.215:8080/          [ MÁQUINA 1: Backend ] (172.31.17.33 / 98.84.156.22)
        (Acceso directo a Nginx)                ├─ Apache2 (:80, :443, :8080) ── Web principal + vhosts + mod_remoteip
                                                └─ GoAccess 1.9.3             ── Análisis de logs (report.html)
```

### Funciones de los servicios en cada máquina

| Máquina | Servicio | Puerto | Función principal |
| :--- | :--- | :---: | :--- |
| **Máquina 2 (Frontend)** `ip-172-31-33-114` | **HAProxy** | `443` | Terminador SSL/TLS (`amr234.ddns.net`, HTTP/2), inyecta `X-Forwarded-For` y `X-Forwarded-Proto`, y pasa el tráfico a Varnish (`127.0.0.1:80`). |
| **Máquina 2 (Frontend)** `ip-172-31-33-114` | **Varnish** | `80` | Acelerador/caché HTTP en RAM (`malloc,256m`). Sirve `HIT` sin tocar el backend y consulta a Apache (`172.31.17.33:80`) en caso de `MISS`. |
| **Máquina 2 (Frontend)** `ip-172-31-33-114` | **Nginx** | `8080` | Servidor web secundario (`server_tokens off`, página por defecto `Welcome to nginx!`, `/docs/`, `/viejo`, `/articulo/42` y cabeceras de seguridad). |
| **Máquina 1 (Backend)** `ip-172-31-17-33` | **Apache2** | `80`, `443`, `8080` | Servidor web principal (página Debian por defecto en `/var/www/html`, `web1.asir.lan`, `web2.asir.lan`, panel `:8080`, SSL Certbot y `mod_remoteip`). |
| **Máquina 1 (Backend)** `ip-172-31-17-33` | **GoAccess** | — | Analiza `/var/log/apache2/access.log` con las IPs reales de los clientes y genera `/var/www/html/report.html`. |

---

## Índice de Tareas

| Tarea | Documento |
| :--- | :--- |
| **T1. Anatomía de HTTP** *(criterio a)* | [T1 — Anatomía de HTTP](docs/T1-Anatomia-HTTP.md) |
| **T2. Apache y Nginx: instalación, módulos, URLs y vhosts** *(b, c, d)* | [T2 — Apache y Nginx](docs/T2-Apache-Nginx.md) |
| **T3. Autenticación y control de acceso** *(criterio e)* | [T3 — Autenticación y control de acceso](docs/T3-Autenticacion-Control-Acceso.md) |
| **T4. CA propia y HTTPS endurecido** *(criterios f, g)* | [T4 — CA propia y HTTPS endurecido](docs/T4-CA-HTTPS-Endurecido.md) |
| **T5. Proxy inverso, balanceo y rendimiento** *(criterios g, h)* | [T5 — Proxy inverso, balanceo y rendimiento](docs/T5-Proxy-Balanceo-Rendimiento.md) |
| **T6. Logs: estadísticas e incidencias** *(criterio i)* | [T6 — Logs, estadísticas e incidencias](docs/T6-Logs-Estadisticas-Incidencias.md) |

---

## Estructura del Repositorio

```text
RA3-Servidores-Web/
├── capturas/                 # Capturas de pantalla organizadas por tarea (T1, T2...)
├── configs/                  # Ficheros de configuración (Varnish, HAProxy, Apache, Nginx)
├── data/                     # Salidas crudas de ApacheBench (.tsv y .txt)
├── docs/                     # Documentación detallada de cada tarea (T1–T7)
├── graphs/                   # Gráficas generadas con Gnuplot
├── scripts/                  # Scripts auxiliares y de Gnuplot
└── README.md                 # Esquema de infraestructura e índice del repositorio
```

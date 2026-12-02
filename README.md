# Servicios de Red e Internet — RA3: Servidores Web

Repositorio de prácticas de **RA3 (Administración de servidores web)** sobre **Debian 13 (Trixie)** en **Amazon Web Services (AWS)**, cubriendo Apache, Nginx, HAProxy, Varnish Cache, ApacheBench (`ab`), Gnuplot y GoAccess.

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
| **T4. CA propia y HTTPS endurecido** *(criterios f, g)* | — |
| **T5. Proxy inverso, balanceo y rendimiento** *(criterios g, h)* | [T5 — Proxy inverso, balanceo y rendimiento](docs/T5-Proxy-Balanceo-Rendimiento.md) |
| **T6. Logs: estadísticas e incidencias** *(criterio i)* | [T6 — Logs, estadísticas e incidencias](docs/T6-Logs-Estadisticas-Incidencias.md) |

---

## Estructura del Repositorio

```text
practica-varnish/
├── capturas/                 # Capturas de pantalla organizadas por tarea (T1, T2...)
├── configs/                  # Ficheros de configuración (Varnish, HAProxy, Apache, Nginx)
├── data/                     # Salidas crudas de ApacheBench (.tsv y .txt)
├── docs/                     # Documentación detallada de cada tarea (T1–T7)
├── graphs/                   # Gráficas generadas con Gnuplot
├── scripts/                  # Scripts auxiliares y de Gnuplot
└── README.md                 # Esquema de infraestructura e índice del repositorio
```

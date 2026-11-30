# Servicios de Red e Internet — RA3: Servidores Web

Repositorio de prácticas de **RA3 (Administración de servidores web)** sobre **Debian 13 (Trixie)** en **Amazon Web Services (AWS)**, cubriendo Apache, Nginx, HAProxy, Varnish Cache, ApacheBench (`ab`), Gnuplot y GoAccess.

---

## Índice de Tareas

| Tarea | Documento |
| :--- | :--- |
| **T1. Anatomía de HTTP** *(criterio a)* | [T1 — Anatomía de HTTP](docs/T1-Anatomia-HTTP.md) |
| **T2. Apache y Nginx: instalación, módulos, URLs y vhosts** *(b, c, d)* | [T2 — Apache y Nginx](docs/T2-Apache-Nginx.md) |
| **T3. Autenticación y control de acceso** *(criterio e)* | — |
| **T4. CA propia y HTTPS endurecido** *(criterios f, g)* | — |
| **T5. Proxy inverso, balanceo y rendimiento** *(criterios g, h)* | [T5 — Proxy inverso, balanceo y rendimiento](docs/T5-Proxy-Balanceo-Rendimiento.md) |
| **T6. Logs: estadísticas e incidencias** *(criterio i)* | [T6 — Logs, estadísticas e incidencias](docs/T6-Logs-Estadisticas-Incidencias.md) |
| **T7. Documento de servicio** *(criterio j)* | — |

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
└── README.md                 # Índice general del repositorio
```

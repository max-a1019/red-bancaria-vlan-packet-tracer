# Red bancaria segmentada con VLAN — Cisco Packet Tracer

Laboratorio de red para **Banco Seguridad Financiera**, construido en Cisco Packet Tracer como proyecto del curso Conceptos Básicos de Redes (Cisco Networking Academy).

## Objetivo

Segmentar la red por departamentos con VLAN, permitir la comunicación entre ellos mediante router-on-a-stick y aplicar medidas básicas de seguridad en puertos y Wi-Fi.

**Autor:** max-a1019 — estudiante de Ingeniería en Telemática (UNADM)

## Tecnologías y conceptos

- VLAN y enlaces troncales
- Router-on-a-stick
- Port Security
- Wi-Fi WPA2 Personal con AES
- Direccionamiento IPv4 por departamento

## Topología

- 1 router Cisco 2911 (R1) con router-on-a-stick (subinterfaces G0/0.10, G0/0.20, G0/0.30)
- 2 switches Cisco Catalyst 2960 (SW1, SW2) con enlace troncal
- 1 router inalámbrico WRT300N (WR1), SSID `BANCO-SF`, WPA2 Personal AES
- 12 computadoras + 1 laptop inalámbrica (módulo WPC300N)

## VLAN y direccionamiento

| VLAN | Nombre | Departamento | Red | Gateway |
|---|---|---|---|---|
| 10 | Administracion | Administración | 172.16.10.0/24 | 172.16.10.1 |
| 20 | Ventas | Ventas | 172.16.20.0/24 | 172.16.20.1 |
| 30 | Seguridad | Seguridad | 172.16.30.0/24 | 172.16.30.1 |

## Seguridad aplicada

- **Port Security** en los puertos de acceso de SW1 y SW2: máximo 1 MAC por puerto, MAC sticky y violación en modo shutdown.
- **Contraseñas de consola y de enable secret** configuradas en R1, SW1 y SW2 (no se publican en este repositorio).
- **Wi-Fi** con WPA2 Personal AES.

> Nota: este es un laboratorio académico. No incluyas contraseñas reales ni datos personales o de una organización real en archivos públicos.

## Archivos

| Archivo | Descripción |
|---|---|
| `red_bancaria_vlan.pkt` | Topología completa en Packet Tracer |
| `topologia.png` | Captura de la topología |
| `docs/plan-de-direccionamiento.md` | Plan de direccionamiento IP por host |
| `docs/comandos-configuracion.md` | Comandos de configuración usados |

## Cómo abrirlo

1. Descarga `red_bancaria_vlan.pkt`.
2. Ábrelo con Cisco Packet Tracer (versión 9.0 o compatible).
3. Prueba la conectividad con ping entre hosts de distintas VLAN.

## Resultados de verificación

- Ping entre VLAN (Administración ↔ Ventas, Administración ↔ Seguridad): exitoso.
- Port Security activo en puertos de acceso de SW1 y SW2.
- Laptop inalámbrica conectada a la red `BANCO-SF`.

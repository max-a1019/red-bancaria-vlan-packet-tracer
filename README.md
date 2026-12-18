# Red bancaria segmentada con VLAN — Cisco Packet Tracer

Proyecto de red para **Banco Seguridad Financiera**: segmentación lógica por departamentos y seguridad básica de puertos, construido en Cisco Packet Tracer como proyecto del curso Conceptos Básicos de Redes (Cisco Networking Academy).

**Autor:** Max Angel Balan Carranco — estudiante de Ingeniería en Telemática (UNADM)

## Topología

- 1 router Cisco 2911 (R1) con router-on-a-stick (subinterfaces G0/0.10, G0/0.20, G0/0.30)
- 2 switches Cisco Catalyst 2960 (SW1, SW2) con enlace troncal
- 1 router inalámbrico WRT300N (WR1), SSID `BANCO-SF`, WPA2 Personal AES
- 12 computadoras + 1 laptop inalámbrica (módulo WPC300N)

## VLAN y direccionamiento

| VLAN | Nombre | Departamento | Red | Gateway |
|---|---|---|---|---|
| 10 | GERENCIA | Gerencia | 192.168.10.0/24 | 192.168.10.1 |
| 20 | CAJAS | Cajas | 192.168.20.0/24 | 192.168.20.1 |
| 30 | ATENCION | Atención al Cliente | 192.168.30.0/24 | 192.168.30.1 |

Equipos finales con IP estática `.11`–`.14` en cada VLAN; laptop inalámbrica en 192.168.10.50.

## Seguridad implementada

**Port Security** en todos los puertos de computadoras:

```
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
```

Se realizó una prueba controlada de violación: el puerto Fa0/1 pasó a `Secure-shutdown` con contador de violación en 1, y se recuperó con `shutdown` / `no shutdown`, verificando `Secure-up` y contador en 0.

## Verificación

- `show vlan brief` — VLAN 10, 20 y 30 activas en SW1 y SW2
- `show port-security` — máximo 1 MAC, acción Shutdown
- Ping a cada gateway (192.168.10.1 / .20.1 / .30.1): 4 enviados, 4 recibidos, 0% de pérdida
- Laptop inalámbrica conectada a `BANCO-SF` con ping correcto a las tres redes

## Archivos

- `red-bancaria-vlan.pkt` — topología en Cisco Packet Tracer
- `informe-red-bancaria.pdf` — informe técnico completo

## Cómo abrirlo

Descarga `red-bancaria-vlan.pkt` y ábrelo con Cisco Packet Tracer. La contraseña WiFi del laboratorio no se publica en este repositorio.

# TechSolutions - Red Empresarial

Diseño, implementación, verificación y documentación de una infraestructura de red empresarial en **Cisco Packet Tracer**, gestionada bajo un flujo de trabajo profesional con **Git y GitHub** (ramas por funcionalidad, Pull Requests, resolución de conflictos y registro de incidencias).

**Autor:** Alejandro Sánchez Abellán  
**Repositorio:** `Abellan-AS/techsolutions-red-empresarial`

## Topología y direccionamiento

- **Router `R1` (1941):** Enlace punto a punto de capa 3 (`G0/0: 10.0.0.2/30`) y adyacencia OSPF área 0.
- **Switch multicapa `MLS` (3560-24PS):** Enlace `G0/1: 10.0.0.1/30`, `ip routing`, interfaces SVI, OSPF área 0 y DHCP Relay (`ip helper-address`).
- **Switch de acceso `SW1` (2960-24TT):** Enlace trunk `Fa0/24` (802.1Q) hacia `MLS` y conectividad de servidores/cliente de Servicios.

| Segmento / Equipo | Red / Máscara | Gateway / IP asignada | Servicios / Notas |
| :--- | :--- | :--- | :--- |
| **Enlace R1–MLS** | `10.0.0.0/30` | `R1: 10.0.0.2` / `MLS: 10.0.0.1` | OSPF Área 0 |
| **VLAN 10 — Administración** | `192.168.10.0/24` | `192.168.10.1` | DHCP (`PC-Admin`: `.21`), `ip helper-address` |
| **VLAN 20 — Ventas** | `192.168.20.0/24` | `192.168.20.1` | DHCP (`PC-Ventas`: `.21`), `ip helper-address` |
| **VLAN 30 — Servicios** | `192.168.30.0/24` | `192.168.30.1` | DHCP (`PC-SRV`: `.21`) |
| **VLAN 40 — RRHH** | `192.168.40.0/24` | `192.168.40.1` | DHCP (`PC-RRHH`: `.21`), `ip helper-address` |
| **Servidor DNS** | `192.168.30.0/24` | `192.168.30.10` (estática) | Registros A: `empresa.local`, `dhcp.local` |
| **Servidor DHCP** | `192.168.30.0/24` | `192.168.30.20` (estática) | Pools: `ADMIN`, `VENTAS`, `SERVICIOS`, `RRHH` |

## Estructura del repositorio

- `configuraciones/` — Copias de `show running-config` de `R1.txt`, `MLS.txt` y `SW1.txt`.
- `servidores/` — Documentación de configuración y verificación en `DHCP.md` y `DNS.md`.
- `documentacion/` — Plan de direccionamiento (`direccionamiento.md`), topología (`topologia.md`) y registro de incidencias (`incidencias.md`).
- `evidencias/` — Capturas de verificación CLI, clientes, resolución de conflictos y Pull Requests.
- `packet-tracer/` — Archivo `.pkt` con la topología de red.

## Fases y flujo de trabajo en Git

1. **`main` — Fase 1:** Inicialización del repositorio, estructura de directorios y primer commit.
2. **`feature/vlans` (PR #1):** Creación de VLANs 10, 20 y 30, puertos de acceso y enlace trunk `Fa0/24`.
3. **`feature/inter-vlan` (PR #2):** Habilitación de `ip routing` y pasarelas SVI en `MLS`.
4. **`feature/ospf` (PR #3):** Enlace capa 3 `R1–MLS` (`10.0.0.0/30`), OSPF área 0 e interfaces pasivas.
5. **`feature/dhcp-dns` (PR #4):** Pools DHCP, `ip helper-address` en VLAN 10/20 y registros DNS (`empresa.local`, `dhcp.local`).
6. **`bugfix/incidencia-ventas` (PR #5):** Simulación, diagnóstico y corrección de fallo DHCP/APIPA en VLAN 20 (`INC-001`).
7. **`docs/topologia-a` (`merge --no-ff`):** Provocación controlada y resolución manual de conflicto en `documentacion/topologia.md`.
8. **`feature/vlan40-rrhh` (PR #6):** Ampliación con el departamento de RRHH (VLAN 40, `192.168.40.0/24`) en tres commits diferenciados (VLAN, direccionamiento/DHCP y OSPF/pruebas).

## Verificación rápida

- **OSPF:** Vecindad `FULL` entre `R1` (`2.2.2.2`) y `MLS` (`1.1.1.1`); rutas `O` aprendidas en `R1` para las VLAN 10, 20, 30 y 40.
- **DHCP y DNS:** Asignación automática `.21` en todos los clientes con resolución y conectividad hacia `empresa.local` y `dhcp.local`.

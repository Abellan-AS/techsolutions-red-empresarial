# Servidor DHCP - TechSolutions

## Datos de configuración del servidor
- **VLAN:** 30 (Servicios)
- **Dirección IP:** `192.168.30.20`
- **Máscara de subred:** `255.255.255.0`
- **Puerta de enlace:** `192.168.30.1`
- **Servidor DNS:** `192.168.30.10`
- **Estado del servicio:** `On`

## Pools configurados

| Pool Name | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Max Users |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ADMIN` | `192.168.10.1` | `192.168.30.10` | `192.168.10.21` | `255.255.255.0` | 235 |
| `VENTAS` | `192.168.20.1` | `192.168.30.10` | `192.168.20.21` | `255.255.255.0` | 235 |
| `SERVICIOS` | `192.168.30.1` | `192.168.30.10` | `192.168.30.21` | `255.255.255.0` | 235 |
| `RRHH`   | `192.168.40.1`  |  `192.168.30.10` | `192.168.40.21` | `255.255.255.0` | 235 |

> **Nota:** Se ha ajustado el `serverPool` por defecto (`192.168.30.21`, gateway `192.168.30.1` y DNS `192.168.30.10`) para evitar que los clientes de la VLAN 30 reciban concesiones con gateway `0.0.0.0`.

## DHCP Relay en `MLS`
Se ha configurado `ip helper-address 192.168.30.20` en las interfaces virtuales:
- `interface Vlan10` (Administración)
- `interface Vlan20` (Ventas)

En `Vlan30` no es necesario porque el servidor DHCP pertenece a esa misma subred y recibe directamente los mensajes broadcast.

## Verificación en clientes
- **PC-Admin:** `192.168.10.21` / GW `192.168.10.1`
- **PC-Ventas:** `192.168.20.21` / GW `192.168.20.1`
- **PC-SRV:** `192.168.30.21` / GW `192.168.30.1`
- **PC-RRHH:** `192.168.40.21` / GW `192.168.40.1`
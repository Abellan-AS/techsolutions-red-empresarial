# Servidor DNS - TechSolutions

## Datos de configuración del servidor
- **VLAN:** 30 (Servicios)
- **Dirección IP:** `192.168.30.10`
- **Máscara de subred:** `255.255.255.0`
- **Puerta de enlace:** `192.168.30.1`
- **Estado del servicio:** `On`

## Registros configurados

| Nombre | Tipo | Dirección IP |
| :--- | :--- | :--- |
| `empresa.local` | A Record | `192.168.30.10` |
| `dhcp.local` | A Record | `192.168.30.20` |

## Verificación
Desde `PC-Admin`, `PC-Ventas` y `PC-SRV` se ha comprobado la resolución de nombres y conectividad mediante:
- `ping empresa.local` → resuelve a `192.168.30.10` (4/4 recibidos)
- `ping dhcp.local` → resuelve a `192.168.30.20` (4/4 recibidos)
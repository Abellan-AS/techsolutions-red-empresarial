# Registro de incidencias - TechSolutions

## INC-001: PC-Ventas sin asignación de dirección IP por DHCP

- **Fecha:** 26/12/2026
- **Rama Git:** `bugfix/incidencia-ventas`
- **Equipo afectado:** `PC-Ventas` (VLAN 20) y `MLS` (`interface Vlan20`)

### 1. Síntoma detectado
Al renovar la concesión DHCP en `PC-Ventas` (`ipconfig /release` y `ipconfig /renew`), el equipo no recibe respuesta del servidor DHCP (`192.168.30.20`), muestra el error `DHCP failed. APIPA is being used` y se autoconfigura con una IP del rango `169.254.x.x`.

### 2. Diagnóstico
Al revisar la configuración de las interfaces SVI en `MLS` (`show running-config`), se detecta que falta el comando `ip helper-address 192.168.30.20` dentro de `interface Vlan20`, por lo que las peticiones broadcast `DHCPDISCOVER` de Ventas no se reenvían a la VLAN 30.

### 3. Solución aplicada
Se vuelve a configurar el reenvío DHCP en `MLS`:

```cisco
configure terminal
interface vlan 20
 ip helper-address 192.168.30.20
end
write memory
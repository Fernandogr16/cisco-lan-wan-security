# Plan de Direccionamiento IPv4 (VLSM) e IPv6 (Dual Stack)

Documentación técnica de la asignación de subredes para la topología empresarial LAN/WAN antes de la fase de configuración en Cisco IOS.

---

## 1. Arquitectura General de la Red

- **Dispositivos de capa 3 (Routers):** `R1` (Matriz), `R2` (Sucursal Norte), `R3` (Sucursal Sur).
- **Dispositivos de capa 2 (Switches):** `SW1` (Matriz), `SW2` (Norte), `SW3` (Sur).
- **Esquema de direccionamiento:** Doble pila (*Dual Stack*) con bloque base IPv4 `172.16.0.0/22` y bloque global IPv6 `2001:DB8:ACAD::/48`.
- **Enrutamiento dinámico:** OSPFv2 (IPv4) y OSPFv3 (IPv6) en área única (`Area 0`).

---

## 2. Tabla de Subneteo IPv4 con VLSM (`172.16.0.0/22`)

Las subredes fueron calculadas ordenando los requerimientos de mayor a menor cantidad de hosts útiles ($2^h - 2 \ge \text{hosts}$) para evitar traslapes y optimizar el espacio de direcciones.

| Segmento / VLAN | Ubicación | Hosts Req. | Hosts Útiles | Dirección de Red | Prefijo | Máscara de Subred | Primer Host (Gateway) | Último Host Útil | Broadcast |
| :--- | :--- | :---: | :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| **VLAN 20** (Operaciones) | Matriz (`R1`) | 120 | 126 | `172.16.0.0` | `/25` | `255.255.255.128` | `172.16.0.1` | `172.16.0.126` | `172.16.0.127` |
| **VLAN 30** (Ingeniería) | Norte (`R2`) | 60 | 62 | `172.16.0.128` | `/26` | `255.255.255.192` | `172.16.0.129` | `172.16.0.190` | `172.16.0.191` |
| **VLAN 10** (Admin TI) | Matriz (`R1`) | 30 | 30 | `172.16.0.192` | `/27` | `255.255.255.224` | `172.16.0.193` | `172.16.0.222` | `172.16.0.223` |
| **VLAN 40** (Invitados) | Sur (`R3`) | 14 | 14 | `172.16.0.224` | `/28` | `255.255.255.240` | `172.16.0.225` | `172.16.0.238` | `172.16.0.239` |
| **WAN 1** (`R1` ↔ `R2`) | Enlace Serial | 2 | 2 | `172.16.0.240` | `/30` | `255.255.255.252` | `172.16.0.241` (`R1`) | `172.16.0.242` (`R2`) | `172.16.0.243` |
| **WAN 2** (`R2` ↔ `R3`) | Enlace Serial | 2 | 2 | `172.16.0.244` | `/30` | `255.255.255.252` | `172.16.0.245` (`R2`) | `172.16.0.246` (`R3`) | `172.16.0.247` |
| **WAN 3** (`R1` ↔ `R3`) | Enlace Serial | 2 | 2 | `172.16.0.248` | `/30` | `255.255.255.252` | `172.16.0.249` (`R1`) | `172.16.0.250` (`R3`) | `172.16.0.251` |

---

## 3. Plan de Direccionamiento IPv6 (`2001:DB8:ACAD::/48`)

Siguiendo las mejores prácticas para IPv6, todas las subredes LAN y enlaces punto a punto WAN utilizan un prefijo estándar `/64`, variando el 4.º hexteto como identificador de red.

| Segmento / Enlace | Ubicación | Subred IPv6 (`/64`) | Interfaz / Gateway | Dirección IPv6 Asignada |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** (Admin TI) | Matriz (`R1`) | `2001:DB8:ACAD:10::/64` | `R1 G0/0.10` | `2001:DB8:ACAD:10::1/64` |
| **VLAN 20** (Operaciones) | Matriz (`R1`) | `2001:DB8:ACAD:20::/64` | `R1 G0/0.20` | `2001:DB8:ACAD:20::1/64` |
| **VLAN 30** (Ingeniería) | Norte (`R2`) | `2001:DB8:ACAD:30::/64` | `R2 G0/0` | `2001:DB8:ACAD:30::1/64` |
| **VLAN 40** (Invitados) | Sur (`R3`) | `2001:DB8:ACAD:40::/64` | `R3 G0/0` | `2001:DB8:ACAD:40::1/64` |
| **WAN 1** (`R1` ↔ `R2`) | Enlace Serial | `2001:DB8:ACAD:A001::/64` | `R1 S0/1/0` / `R2 S0/1/0` | `::1/64` (`R1`) · `::2/64` (`R2`) |
| **WAN 2** (`R2` ↔ `R3`) | Enlace Serial | `2001:DB8:ACAD:A002::/64` | `R2 S0/1/1` / `R3 S0/1/0` | `::1/64` (`R2`) · `::2/64` (`R3`) |
| **WAN 3** (`R1` ↔ `R3`) | Enlace Serial | `2001:DB8:ACAD:A003::/64` | `R1 S0/1/1` / `R3 S0/1/1` | `::1/64` (`R1`) · `::2/64` (`R3`) |

---

## 4. Asignación de Interfaces Físicas y Lógicas

| Dispositivo | Interfaz | Descripción / Destino | IPv4 | IPv6 |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `G0/0.10` | Subinterfaz VLAN 10 (Admin TI) | `172.16.0.193/27` | `2001:DB8:ACAD:10::1/64` |
| **R1** | `G0/0.20` | Subinterfaz VLAN 20 (Operaciones) | `172.16.0.1/25` | `2001:DB8:ACAD:20::1/64` |
| **R1** | `S0/1/0` | Enlace WAN 1 hacia `R2` (DCE) | `172.16.0.241/30` | `2001:DB8:ACAD:A001::1/64` |
| **R1** | `S0/1/1` | Enlace WAN 3 hacia `R3` (DCE) | `172.16.0.249/30` | `2001:DB8:ACAD:A003::1/64` |
| **R2** | `G0/0` | LAN VLAN 30 (Ingeniería) | `172.16.0.129/26` | `2001:DB8:ACAD:30::1/64` |
| **R2** | `S0/1/0` | Enlace WAN 1 hacia `R1` | `172.16.0.242/30` | `2001:DB8:ACAD:A001::2/64` |
| **R2** | `S0/1/1` | Enlace WAN 2 hacia `R3` (DCE) | `172.16.0.245/30` | `2001:DB8:ACAD:A002::1/64` |
| **R3** | `G0/0` | LAN VLAN 40 (Invitados) | `172.16.0.225/28` | `2001:DB8:ACAD:40::1/64` |
| **R3** | `S0/1/0` | Enlace WAN 2 hacia `R2` | `172.16.0.246/30` | `2001:DB8:ACAD:A002::2/64` |
| **R3** | `S0/1/1` | Enlace WAN 3 hacia `R1` | `172.16.0.250/30` | `2001:DB8:ACAD:A003::2/64` |
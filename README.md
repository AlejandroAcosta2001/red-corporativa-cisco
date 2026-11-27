# 🛡️ Diseño e Implementación de Red Corporativa Segura

Topología de red empresarial simulada en **Cisco Packet Tracer**, enfocada en segmentación lógica de departamentos, asignación dinámica de direccionamiento, administración remota cifrada y control de acceso perimetral.

![Topología principal](imagenes/topologia_principal.png)

---

## 🎯 Objetivos del Proyecto

* **Segmentación de Red (VLANs):** Aislar el tráfico por áreas operativas mediante enrutamiento *Router-on-a-Stick* (IEEE 802.1Q).
* **Automatización (DHCP):** Desplegar pools independientes de direcciones IP desde el router principal para cada segmento.
* **Endurecimiento de Capa 2 (Port Security):** Restringir el acceso físico en puertos de usuario final mediante aprendizaje dinámico (`sticky`) de direcciones MAC.
* **Administración Segura (SSHv2):** Sustituir protocolos en texto plano (Telnet) por acceso remoto cifrado con llaves RSA de 2048 bits.
* **Control de Tráfico (ACLs Extendidas):** Bloquear el acceso desde la red de Invitados hacia los segmentos internos de Administración y Soporte TI.

---

## 📊 Tabla de Direccionamiento y VLANs

| Departamento | VLAN | Subred | Puerta de Enlace | Rango DHCP Asignado | Puertos Switch |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Administración** | VLAN 10 | `192.168.10.0/24` | `192.168.10.1` | `.10` – `.254` | `Fa0/1` – `Fa0/5` |
| **Soporte TI** | VLAN 20 | `192.168.20.0/24` | `192.168.20.1` | `.10` – `.254` | `Fa0/6` – `Fa0/10` |
| **Invitados** | VLAN 30 | `192.168.30.0/24` | `192.168.30.1` | `.10` – `.254` | `Fa0/11` – `Fa0/15` |

---

## ✅ Pruebas de Validación

1. **Asignación DHCP:** Cada terminal recibe automáticamente su configuración IP, máscara, gateway y DNS correspondiente a su VLAN.
2. **Aislamiento de Red (ACL):** Las peticiones ICMP/IP desde la VLAN 30 (`192.168.30.10`) hacia las VLANs 10 y 20 son denegadas por la lista `BLOQUEAR_INVITADOS`.
3. **Gestión Remota:** Conexión verificada desde la estación de Soporte TI hacia `192.168.20.1` utilizando exclusivamente **SSH versión 2**.

![Pruebas de Verificación](imagenes/pruebas_verificacion.png)

---

## 📂 Archivos del Repositorio

* `red-corporativa-segura.pkt`: Archivo fuente editable para Cisco Packet Tracer 9.0+.
* `configs/router-principal.txt`: Configuración completa (`running-config`) de `RTR-PRINCIPAL`.
* `configs/switch-core.txt`: Configuración completa (`running-config`) de `SW-CORE`.

---

## 👤 Autor

**Daniel Alejandro García Acosta** — [@AlejandroAcosta2001](https://github.com/AlejandroAcosta2001)

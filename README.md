<div align="center">
  <h1>🌐 Diseño e Implementación de Infraestructura de Red Empresarial</h1>
  <p>Topología multicapa con redundancia HSRP, EtherChannel LACP, wireless corporativo con WLC y seguridad en Capa 2 desarrollada en Cisco Packet Tracer.</p>

  <img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/Switching-VLANs%20%7C%20LACP%20%7C%20STP-2EA44F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Routing-HSRP%20%7C%20Inter--VLAN%20%7C%20Static-F39C12?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Security-DAI%20%7C%20DHCP%20Snooping%20%7C%20Port--Security-D73A49?style=for-the-badge" />
</div>

---

## 🗺️ Topología de Red
![Topología Principal](topologia/diagrama-logico.png)

## 🎥 Demostración en Video (Configuración y Pruebas)
Haz clic sobre las imágenes para reproducir las sesiones completas directamente en OneDrive:

| Parte 1: Switching, VLANs, LACP, HSRP y Enrutamiento (2h) | Parte 2: WLC Wireless y Hardening Capa 2 (1h) |
| :---: | :---: |
| [![Ver Video Parte 1](topologia/diagrama-logico.png)]([PEGA_AQUI_TU_ENLACE_ONEDRIVE_1](https://itlaedudo-my.sharepoint.com/:v:/g/personal/20260515_itla_edu_do/IQA2iExGpVZLSKbs_yWQbt9DAVH-5rnnjipDkGA_sqULvc0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=kH3kAm)) | [![Ver Video Parte 2](topologia/diagrama-logico.png)]([PEGA_AQUI_TU_ENLACE_ONEDRIVE_2](https://itlaedudo-my.sharepoint.com/:v:/g/personal/20260515_itla_edu_do/IQCHfhwv7CuwTquePfL5HsMkAfj_r8PemgLyJWej6OHz5rw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=WaeG1I)) |

---

## ⚙️ Arquitectura y Tecnologías Implementadas
* **Conmutación y Redundancia:** Troncales 802.1Q, agregación de enlaces con EtherChannel LACP, Spanning Tree Protocol, VLAN nativa dedicada y aislamiento de puertos inactivos en VLANs Blackhole.
* **Enrutamiento y Alta Disponibilidad:** Inter-VLAN Routing mediante SVIs en switch multicapa (`SMC1`), enrutamiento estático hacia el ISP y redundancia de puerta de enlace con **HSRP** (con prioridad y `preempt`).
* **Servicios y Red Inalámbrica:** Servidor DHCP centralizado con retransmisión (`ip helper-address`), controlador inalámbrico **Cisco WLC**, APs ligeros y segmentación por perfiles WLAN (Biblioteca, Corporativo, Campus).
* **Seguridad en Capa 2:** Port-Security (límite de MACs, `sticky` y modo `shutdown`), PortFast, BPDU Guard, DHCP Snooping y Dynamic ARP Inspection (DAI).

---

## 📂 Estructura del Repositorio
* `topologia/` — Archivo original `.pkt` de Cisco Packet Tracer y diagrama lógico de la red.
* `configs/` — Scripts limpios (`running-config`) de cada router y switch de la infraestructura.

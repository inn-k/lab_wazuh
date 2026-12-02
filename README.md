# LAB: Implementación de Wazuh | SIEM

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge)
![Networking](https://img.shields.io/badge/Networking-008CFF?style=for-the-badge)
![Blue Team](https://img.shields.io/badge/Blue_Team-101345?style=for-the-badge)
![Wazuh](https://img.shields.io/badge/Wazuh-3585F9?style=for-the-badge)
![SOC](https://img.shields.io/badge/SOC-171434?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge)

---

## Descripción

Laboratorio de instalación y configuración de **Wazuh** como plataforma SIEM/EDR de código abierto, realizado en un entorno virtualizado propio.

Documenta el despliegue del servidor, el acceso al dashboard, la incorporación de un agente y la verificación de sus capacidades de monitoreo, como base para prácticas de **SOC / Blue Team**.

---

## Entorno

| Componente | Detalle |
|---|---|
| Servidor | Máquina virtual dedicada con Wazuh (Manager, Indexer y Dashboard) |
| Red | Configuración de IP estática en red local de laboratorio |
| Endpoint | Ubuntu 24.04 con Wazuh Agent |

---

## Qué se hizo

**Configuración inicial**
- Despliegue de la máquina virtual del servidor.
- Configuración de red estática.
- Cambio de las credenciales por defecto.

**Acceso al dashboard**
- Ingreso vía navegador web.
- Revisión de métricas básicas y alertas clasificadas por severidad.

**Despliegue del agente**
- Instalación del agente en Ubuntu 24.04.
- Enlace con el Wazuh Manager.
- Verificación de servicios (`wazuh-agent`, `wazuh-dashboard`).
- Confirmación de 1 agente activo en el panel.

---

## Contacto

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge)](https://github.com/inn-k)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ingrid-k/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge)](mailto:ingridkaufmannok@gmail.com)

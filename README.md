# DNS_Spoof
<div align="center">

# 🌸 DNS Spoofing & Defensa en Profundidad (Capa 2 y 3) 🌸

<p align="center">
  <i>Laboratorio práctico de explotación y mitigación de vulnerabilidades en redes locales.</i>
</p>

<img src="https://img.shields.io/badge/Autor-Abigail_Rosario-ff69b4?style=for-the-badge&logo=github&logoColor=white" alt="Autor" />
<img src="https://img.shields.io/badge/ID-2024--1179-ff1493?style=for-the-badge" alt="Matrícula" />
<img src="https://img.shields.io/badge/Especialidad-Seguridad_de_la_Información-ffb6c1?style=for-the-badge&logo=shield&logoColor=white" alt="Seguridad" />
<img src="https://img.shields.io/badge/Python-Scapy-ff69b4?style=for-the-badge&logo=python&logoColor=white" alt="Python" />

---
</div>

## 🎀 1. Presentación y Demostración

Este repositorio contiene la configuración, los scripts de ataque y las políticas de mitigación para un entorno empresarial simulado. El objetivo principal es demostrar cómo un atacante puede interceptar y manipular tráfico DNS, y cómo un administrador de red puede blindar la infraestructura utilizando seguridad de acceso (AAA) y validación de paquetes.

📺 **[Haz clic aquí para ver la Demostración en Video del Proyecto](https://drive.google.com/file/d/1TCBaiIr8VCWaIDJV3O497TaPAqzXoabM/view?usp=sharing)**

---

## 🎯 2. Objetivo del Proyecto

El script en Python, desarrollado con la librería Scapy, tiene como objetivo demostrar la vulnerabilidad de envenenamiento de caché DNS (DNS Spoofing) en una LAN. La herramienta intercepta las peticiones DNS (puerto UDP 53) y responde con paquetes falsificados (Forged DNS Responses). 

Al inyectar una dirección IP controlada por el atacante, se logra redirigir el tráfico legítimo hacia un servidor malicioso. Este laboratorio demuestra la importancia crítica de asegurar la Capa 2 y Capa 3 del modelo OSI.

---

## 🗺️ 3. Topología de Red y Direccionamiento

El entorno de pruebas consta de una topología empresarial con enrutamiento OSPF, segmentación mediante VLANs y un servidor centralizado para autenticación RADIUS.

> **Nota:** *[Inserta aquí la imagen de tu topología subiendo el archivo a tu repo y enlazándolo así: `![Topología](ruta/de/tu/imagen.png)`]*

### 🪧 Tabla de Direccionamiento IP

| Equipo | Interfaz | VLAN | IP | Máscara | Gateway |
|--------|----------|------|----|---------|---------|
| **R1** | Gi1/0 | - | `11.79.1.1` | `/30` | - |
| **R1** | Gi2/0.79 | 79 | `10.24.79.1` | `/24` | - |
| **R1** | Gi2/0.11 | 11 | `10.24.11.1` | `/24` | - |
| **R1** | Gi2/0.24 | 24 | `10.24.24.1` | `/24` | - |
| **R2** | Gi1/0 | - | `11.79.1.2` | `/30` | - |
| **R2** | Gi2/0 | - | `20.24.11.1` | `/24` | - |
| **SW1** | VLAN 11 | 11 | `10.24.11.2` | `/24` | `10.24.11.1` |
| **SW2** | VLAN 11 | 11 | `10.24.11.3` | `/24` | `10.24.11.1` |
| **Server** | NIC | - | `20.24.11.100` | `/24` | `20.24.11.1` |
| **Victima** | eth0 | 79 | `10.24.79.50` | `/24` | `10.24.79.1` |
| **Kali** | eth0 | 79 | `10.24.79.11` | `/24` | `10.24.79.1` |

---

## 💻 4. Requisitos de Ejecución

Para ejecutar con éxito la herramienta de ataque en un entorno controlado, se requiere:

* 💽 **Sistema Operativo:** Distribución Linux (Kali Linux recomendado).
* 🐍 **Dependencias:** Python 3 y la librería `scapy` (`pip install scapy`).
* 🔑 **Permisos:** Ejecución con privilegios de `root`.
* 📡 **Pre-requisito de Red:** Un ataque de **ARP Spoofing** activo para garantizar la posición de MITM (Man-in-the-Middle).
* ⚙️ **Configuración del Kernel:** Habilitación de IP Forwarding (`sysctl -w net.ipv4.ip_forward=1`).

---

## 🛠️ 5. Parámetros del Script

El archivo principal de ataque (`dns_spoof.py`) utiliza las siguientes variables críticas:

```python
interfaz = "eth0"               # Interfaz de red del atacante (VLAN 79)
dominio_objetivo = "itla.edu.do" # FQDN a interceptar
ip_falsa = "10.24.79.11"        # IP de la máquina atacante
mac_v = "00:50:79:66:68:00"     # MAC de la víctima para forzar entrega en Capa 2
````` 
🛡️ 6. Medidas de Mitigación (Defensa en Profundidad)
Para neutralizar la viabilidad de este ataque, se implementó una estrategia de seguridad en la infraestructura Cisco, enfocada en detener el envenenamiento desde la raíz:

💖 DHCP Snooping (ip dhcp snooping vlan 79): Construye una base de datos confiable que vincula direcciones MAC e IPs basándose en las asignaciones legales del servidor DHCP.

💖 Dynamic ARP Inspection (DAI) (ip arp inspection vlan 79): Valida todos los paquetes ARP interceptados cruzándolos con la base de datos de DHCP Snooping. Los paquetes falsificados de Kali son descartados.

💖 IP Source Guard (ip verify source): Restringe el tráfico IP a las direcciones asignadas dinámicamente, bloqueando tráfico con IP Spoofing.

💖 Autenticación AAA (RADIUS): Servidor NPS configurado para garantizar que un atacante que logre acceso a la red física no pueda comprometer la administración de los Routers y Switches.

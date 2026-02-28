# 🛡️ Auditoría de Red: DNS Spoofing & ARP Poisoning (MITM)

⚠️ **Disclaimer / Descargo de Responsabilidad**
This project was developed for educational and academic purposes only as part of a Cybersecurity degree. The purpose of this repository is to demonstrate network vulnerabilities and defense mechanisms in a controlled laboratory environment.
**Usage:** I am not responsible for any misuse or damage caused by this software. **Ethics:** Unauthorized access to networks or systems is illegal and unethical. Always perform these tests on equipment you own or have explicit permission to test.

**Este proyecto ha sido desarrollado únicamente con fines educativos y académicos como parte de mis estudios en Ciberseguridad.** El propósito de este repositorio es demostrar vulnerabilidades de red y mecanismos de defensa en un entorno de laboratorio controlado.
**Uso:** No me hago responsable del mal uso o de los daños causados por este software. **Ética:** El acceso no autorizado a redes o sistemas es ilegal y poco ético. Realiza siempre estas pruebas en equipos de tu propiedad o en aquellos donde tengas permiso explícito para realizar tests.

---

## 1. Objetivo del Script
El script automatiza un ataque de **Man-in-the-Middle (MITM)** mediante el envenenamiento de tablas ARP para interceptar el tráfico entre una víctima y su puerta de enlace. Una vez establecido el MITM, el script filtra las peticiones DNS y suplanta las respuestas para redirigir el tráfico de un dominio específico (`itla.edu.do`) hacia una dirección IP controlada por el auditor.

---

## 2. Escenario de Auditoría (Topología)
* **Atacante (Kali):** `20.23.3.35`
* **Víctima (Client):** `20.23.3.36`
* **Gateway (Router):** `20.23.3.31`
* **URL Objetivo:** `itla.edu.do`

| Rol | Dirección IP |
| :--- | :--- |
| Atacante | 20.23.3.35 |
| Víctima | 20.23.3.36 |
| Gateway | 20.23.3.31 |

<img width="793" height="553" alt="Topologia" src="https://github.com/user-attachments/assets/13e74390-8be4-4439-bd98-bc2dbc3d2653" />



---

## 3. Parámetros Técnicos
* **IP Forwarding:** El script habilita el reenvío de paquetes en el kernel de Linux (`ip_forward`) para que la víctima no pierda conectividad a internet mientras es interceptada.
* **Threading:** Se utiliza un hilo secundario para mantener el flujo constante de paquetes ARP falsos mientras el hilo principal realiza el sniffing de DNS.
* **Sniffing:** Captura selectiva de tráfico UDP en el puerto 53 para procesar únicamente consultas DNS.

---

## 4. Requisitos
1. **Python 3.x**
2. **Librería Scapy:** `pip install scapy`
3. **Privilegios de Root:** Necesarios para manipular sockets crudos y habilitar el forwarding

---

## 5. Medidas de Mitigación
* **DNSSEC:** Para garantizar que las respuestas DNS no hayan sido manipuladas.
* **Inspección ARP Dinámica (DAI):** En switches administrables para prevenir el ARP Spoofing.
* **Uso de VPN:** Cifra el tráfico de extremo a extremo, haciendo inútil la interceptación en Capa 2.

---

## 6. Capturas de Referencia
* **Código Fuente:**
<img width="658" height="385" alt="image" src="https://github.com/user-attachments/assets/43e2bf16-f0a4-4b5b-841f-7c8e1db5ed2c" />
<img width="658" height="239" alt="image" src="https://github.com/user-attachments/assets/cc673596-3537-4c0c-8734-31c2b662c327" />

* **Ejecución del Ataque:**
<img width="364" height="95" alt="image" src="https://github.com/user-attachments/assets/a1888501-9c19-43d0-b29f-67a0b4078b5d" />

* **Maquina Victima siendo spoofed:**
<img width="560" height="305" alt="image" src="https://github.com/user-attachments/assets/68a5f1a9-0cfd-4876-b24e-b6682548165e" />

* **Paquetes siendo reenviados desde maquina atacante:**
<img width="506" height="387" alt="image" src="https://github.com/user-attachments/assets/378cf6d5-a8ef-4b2c-9fe3-d602e78d39bb" />

## 7. Enlace a video
https://www.youtube.com/watch?v=k2rEJPfNvAw

# OWASP IoT Top 10 | Architectural Mapping

This document provides a mapping of the **IoT-Shield-Arch** core pillars to the **OWASP IoT Top 10** vulnerabilities.

| Vulnerability (OWASP)                        | Architectural Mitigation (IoT-Shield-Arch)      | Priority |
| -------------------------------------------- | ----------------------------------------------- | -------- |
| **I1: Weak, Guessable or Hardcoded Passwords** | Use of **X.509 Device Certificates** instead of passwords. | Critical |
| **I2: Insecure Network Services**           | Disabling non-essential ports (JTAG/UART/SSH) by default. | High     |
| **I3: Insecure Ecosystem Interfaces**        | TLS 1.3 enforced for ALL Broker/Cloud communication. | High     |
| **I4: Lack of Secure Update Mechanism**     | **Secure OTA** with PKI-based signature verification. | Critical |
| **I5: Use of Outdated Components**          | Embedded **Anti-Rollback Protection** in the bootloader. | Medium   |
| **I6: Insufficient Privacy Protection**     | Granular MQTT ACLs ensuring data "Least Privilege". | Medium   |
| **I7: Insecure Data Transfer and Storage**  | **XTS-AES-256** for local storage (Flash Encryption).   | High     |
| **I8: Lack of Device Management**           | Unique device identity via Hardware UID.        | Medium   |
| **I9: Insecure Default Settings**           | "Secure by Default" initial configurations.    | High     |
| **I10: Lack of Physical Hardening**         | Disabling physical debug ports in production.   | High     |

---

## 🔒 Focus: Secure OTA (I4)
The **Secure OTA** pillar addresses one of the most common vectors in IoT attacks. By requiring a valid cryptographic signature *before* any firmware update is applied, we ensure the device cannot be co-opted into a botnet via malicious updates.

## 📡 Focus: MQTT Transport (I3)
Transport layers in IoT-Shield-Arch prioritize confidentiality and integrity. We explicitly forbid anonymous logins and plain-text MQTT (TCP 1883) in favor of **MQTTS (TCP 8883)** with mandatory mutual TLS (mTLS).

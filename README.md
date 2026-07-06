# LAB 39 — SECURE Campus Area Network System Design & Implementation

IS)Conception et implémentation d'un réseau de campus sécurisé multi-site (HQ + Branche), réalisé sur Cisco Packet Tracer dans le cadre du Mastère Expert IT Cybersécurité (École IR.

**Auteur :** Antonio S. Lopes — Junior Network Engineer
[LinkedIn](https://www.linkedin.com/in/antoniolopess/) · [GitHub](https://github.com/lop2) · lopes05vany@gmail.com

---

## 🎯 Objectifs

- Concevoir une topologie hiérarchique multi-site (HQ / Branche) avec double raccordement Internet
- Segmenter le trafic par VLAN (Management, LAN, WLAN) sur les deux sites
- Assurer la redondance L2 (STP PortFast, BPDU Guard) et L3 (HSRP, EtherChannel LACP)
- Déployer le routage dynamique OSPF entre pare-feu, routeurs ISP et cœurs de réseau L3
- Configurer deux pare-feu Cisco ASA (zones INSIDE/OUTSIDE/DMZ, NAT, politique d'inspection)
- Centraliser le Wi-Fi via un WLC Cisco 2504 (HQ) pilotant des AP légers sur les deux sites (CAPWAP)
- Sécuriser les échanges inter-sites par un tunnel VPN IPsec de site à site
- Sécuriser l'accès distant (SSH) par ACL standard

## 🗺️ Architecture

![Topologie du réseau](topology/topology-overview-1.jpg)

Deux campus (HQ et Branche) interconnectés via deux fournisseurs d'accès Internet indépendants et un tunnel VPN IPsec de site à site. Chaque site dispose d'un pare-feu ASA, d'une paire de commutateurs de cœur en HSRP/EtherChannel, et de commutateurs d'accès par département (Santé, Commercial, Ingénierie, Art & Design, IT côté HQ). Une DMZ héberge la ferme de serveurs (DHCP, WEB, MAIL, FTP) côté HQ. Un WLC Cisco 2504 centralisé au HQ gère le Wi-Fi des deux campus.

### Plan d'adressage IP

| Catégorie | Réseau / Masque | Passerelle |
|---|---|---|
| WLAN — HQ | 10.10.0.0/16 | 10.10.0.1 |
| WLAN — Branche | 10.11.0.0/16 | 10.11.0.1 |
| LAN — HQ | 172.16.0.0/16 | 172.16.0.1 |
| LAN — Branche | 172.17.0.0/16 | 172.17.0.1 |
| Management | 192.168.10.0/24 | 192.168.10.1 |
| DMZ | 10.20.20.0/27 | 10.20.20.1 |

Détail complet (liens WAN, ISP, pare-feu) dans le [rapport](docs/LAB_39_SECURE_Campus_Area_Network_System_Design_Implementation.docx).

## 🧰 Technologies

`Cisco IOS` `ASA Firewall` `OSPF` `HSRP` `EtherChannel (LACP)` `VLAN / Trunking` `WLC 2504 / CAPWAP` `VPN IPsec (IKEv1)` `ACL` `SSHv2` `DHCP`

## 📁 Structure du dépôt

```
├── README.md
├── LAB_39_SECURE_CAMPUS.pkt        # Fichier Cisco Packet Tracer complet
├── docs/                           # Rapport de projet (Word + PDF)
├── topology/                       # Schémas de topologie, plan d'adressage, vérifications HSRP
├── configs/                        # Notes de configuration par étape (base, VLAN, OSPF, ASA, VPN, Wi-Fi)
└── wlc-configuration/              # Captures pas à pas du setup du WLC Cisco 2504 et des WLAN
```

## ✅ Tests réalisés

- Bascule HSRP validée sur les VLAN Management/LAN/WLAN (`show standby brief`)
- Attribution DHCP automatique validée côté poste client (passerelle + DNS reçus)
- WLC opérationnel (25 AP supportés, 0 rogue actif) et WLAN "Admin wi-fi" (WPA+WPA2/PSK) actif

## 🚧 Points en cours de finalisation

- Découverte CAPWAP de l'AP Branche par le WLC HQ (traversée L3 / VPN)
- Établissement du tunnel VPN IPsec de site à site entre HQ-FWL et BRANCH-FWL

La démarche de diagnostic pour ces deux points est détaillée dans la section 6 du rapport.

## 📄 Rapport complet

👉 [LAB_39_SECURE_Campus_Area_Network_System_Design_Implementation.docx](docs/LAB_39_SECURE_Campus_Area_Network_System_Design_Implementation.docx)

---

*Projet réalisé en continuité du [LAB 36](https://github.com/lop2/lab36-secure-health-network) dans le cadre du Mastère 1 Expert IT Cybersécurité — École IRIS.*

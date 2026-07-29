# 🔒 Network Security Lab – FortiGate Firewall & VLAN Segmentation

---

## 📋 Table des matières

- [Objectifs du projet](#-objectifs-du-projet)
- [Architecture réseau](#-architecture-réseau)
- [Adressage IP & VLANs](#-adressage-ip--vlans)
- [Composants utilisés](#-composants-utilisés)
- [Configuration – Switch ASW1](#-configuration--switch-asw1)
- [Configuration – FortiGate Firewall](#-configuration--fortigate-firewall)
- [Politiques de sécurité](#-politiques-de-sécurité)
- [Tests de validation](#-tests-de-validation)
- [Compétences démontrées](#-compétences-démontrées)
- [Auteur](#-auteur)

---

## 🎯 Objectifs du projet

Ce lab réseau a pour objectif de simuler une infrastructure réseau d'entreprise sécurisée, intégrant :

- La **segmentation réseau par VLANs** pour isoler les flux selon les périmètres métier
- Un **pare-feu FortiGate** comme point central de contrôle des flux (North-South & East-West)
- Des **politiques de sécurité granulaires** pour filtrer le trafic inter-VLAN et vers Internet
- Une approche **Zero Trust** : tout trafic non explicitement autorisé est bloqué par défaut

---

## Architecture réseau

![image alt](https://github.com/AbdoukaderBagayan/Network_Security_Lab_2/blob/2ade49a75367397d87ea44e4c335a0ca587b250c/Archi_Sec_RX.jpg)


## 📊 Adressage IP & VLANs

| VLAN | Nom | Réseau | Passerelle | Hôtes associés |
|------|-----|--------|------------|----------------|
| 10 | Utilisateurs A | 10.10.0.0/24 | 10.10.0.1 | PC1, PC3 |
| 20 | Utilisateurs B | 10.20.0.0/24 | 10.20.0.1 | PC2 |
| Native | Mgmt / Non taggé | — | — | PC4 |

| Segment | Interface | Adresse réseau |
|---------|-----------|----------------|
| LAN (ASW1 → FortiGate) | Gi0/0 / Port2 | 192.168.245.0/24 |
| WAN (FortiGate → Internet) | Port1 / eth1 | DHCP ou IP publique |

---

## 🛠 Composants utilisés

| Équipement | Rôle | Outil de simulation |
|------------|------|---------------------|
| **ASW1** | Switch L3 – routage inter-VLAN, trunk | Cisco IOS (GNS3 / EVE-NG) |
| **FortiGate-FW** | Pare-feu NGFW – filtrage, NAT, policies | FortiOS (VM FortiGate) |
| **PC1 / PC2 / PC3 / PC4** | Postes clients pour tests | VPCS |
| **Internet** | Simulation WAN | Cloud NAT GNS3 / EVE-NG |

---

## ⚙️ Configuration – Switch ASW1

### Création des VLANs

```bash
ASW1(config)#vlan 10
ASW1(config-vlan)#name RH
ASW1(config-vlan)#vlan 20
ASW1(config-vlan)#name IT
ASW1(config-vlan)#exit
```

#### Affectation des ports aux VLAN respectifs 
```bash
ASW1(config)#interface e1/1
ASW1(config-if)#switchport mode access
ASW1(config-if)#switchport access vlan 10
ASW1(config-if)#exit
ASW1(config)#interface e1/0
ASW1(config-if)#switchport mode access
ASW1(config-if)#switchport access vlan 10
ASW1(config-if)#exit
ASW1(config)#interface e2/0
ASW1(config-if)#switchport mode access
ASW1(config-if)#switchport access vlan 20
ASW1(config-if)#
ASW1(config)#end
```
####Vérification des VLAN et ports d'affectations
```bash
ASW1#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Et0/0, Et0/1, Et0/2, Et0/3
                                                Et1/2, Et1/3, Et2/1, Et2/2
                                                Et2/3, Et3/0, Et3/1, Et3/2
                                                Et3/3
10   RH                               active    Et1/0, Et1/1
20   IT                               active    Et2/0
```

#### Configuration port Trunk ASW1 vers Fortigate
```bash

ASW1(config)#interface e0/0
ASW1(config-if)#switchport trunk ?
  allowed        Set allowed VLAN characteristics when interface is in trunking
                 mode
  encapsulation  Set trunking encapsulation when interface is in trunking mode
  native         Set trunking native characteristics when interface is in
                 trunking mode
  pruning        Set pruning VLAN characteristics when interface is in trunking
                 mode

ASW1(config-if)#switchport trunk encapsulation dot1q
ASW1(config-if)#switchport mode trunk
*Jun  8 00:16:13.202: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/0, changed state to down
```

#### Vérification du port Trunk ASW1 vers Fortigate
```bash
ASW1#show interfaces trunk

Port        Mode             Encapsulation  Status        Native vlan
Et0/0       on               802.1q         trunking      1

Port        Vlans allowed on trunk
Et0/0       1-4094

Port        Vlans allowed and active in management domain
Et0/0       1,10,20

Port        Vlans in spanning tree forwarding state and not pruned
Et0/0       1,10,20
```

### Configuration des endpoints (PC)

```bash

PC1> show

NAME   IP/MASK              GATEWAY           MAC                LPORT  RHOST:PORT
PC1    0.0.0.0/0            0.0.0.0           00:50:79:66:68:00  20006  127.0.0.1:20007
       fe80::250:79ff:fe66:6800/64

PC1> ip 10.10.0.2 255.255.255.0 10.10.0.1
Checking for duplicate address...
PC1 : 10.10.0.2 255.255.255.0 gateway 10.10.0.1

PC1> ip 10.10.0.2 255.255.255.0 10.10.0.1
Checking for duplicate address...
PC1 : 10.10.0.2 255.255.255.0 gateway 10.10.0.1

PC1> ping 10.10.0.1

84 bytes from 10.10.0.1 icmp_seq=1 ttl=255 time=1.656 ms
84 bytes from 10.10.0.1 icmp_seq=2 ttl=255 time=2.006 ms
84 bytes from 10.10.0.1 icmp_seq=3 ttl=255 time=1.803 ms
84 bytes from 10.10.0.1 icmp_seq=4 ttl=255 time=2.021 ms
84 bytes from 10.10.0.1 icmp_seq=5 ttl=255 time=1.700 ms


PC2> ip 10.20.0.2 255.255.255.0 10.20.0.1
Checking for duplicate address...
PC2 : 10.20.0.2 255.255.255.0 gateway 10.20.0.1

PC2> ping 10.20.0.1

84 bytes from 10.20.0.1 icmp_seq=1 ttl=255 time=2.638 ms
84 bytes from 10.20.0.1 icmp_seq=2 ttl=255 time=1.626 ms
84 bytes from 10.20.0.1 icmp_seq=3 ttl=255 time=2.089 ms
84 bytes from 10.20.0.1 icmp_seq=4 ttl=255 time=1.502 ms
84 bytes from 10.20.0.1 icmp_seq=5 ttl=255 time=1.818 ms


PC3-(10)> ip 10.10.0.3 255.255.255.0 10.10.0.1
Checking for duplicate address...
PC3-(10) : 10.10.0.3 255.255.255.0 gateway 10.10.0.1

PC3-(10)> ping 10.10.0.1

84 bytes from 10.10.0.1 icmp_seq=1 ttl=255 time=5.488 ms
84 bytes from 10.10.0.1 icmp_seq=2 ttl=255 time=1.820 ms
84 bytes from 10.10.0.1 icmp_seq=3 ttl=255 time=2.759 ms
84 bytes from 10.10.0.1 icmp_seq=4 ttl=255 time=2.755 ms
84 bytes from 10.10.0.1 icmp_seq=5 ttl=255 time=2.184 ms


PC4(Native)> ip 192.168.245.2 255.255.255.0 192.168.245.1
Checking for duplicate address...
PC4(Native) : 192.168.245.2 255.255.255.0 gateway 192.168.245.1

PC4(Native)> ping 192.168.245.1

84 bytes from 192.168.245.1 icmp_seq=1 ttl=255 time=1.303 ms
84 bytes from 192.168.245.1 icmp_seq=2 ttl=255 time=1.752 ms
84 bytes from 192.168.245.1 icmp_seq=3 ttl=255 time=1.216 ms
84 bytes from 192.168.245.1 icmp_seq=4 ttl=255 time=2.587 ms
84 bytes from 192.168.245.1 icmp_seq=5 ttl=255 time=1.104 ms

```

### Route internet vers FortiGate

---

## 🔥 Configuration - FortiGate Firewall

### Interface Port2 (LAN)

```bash
config system interface
    edit "port2"
        set mode static
        set ip 192.168.245.1 255.255.255.0
        set allowaccess ping https ssh
        set alias "LAN"
    next
end
```

### Interface Port1 (WAN)

```bash
config system interface
    edit "port1"
        set mode dhcp
        set alias "WAN"
        set allowaccess ping
    next
end
```

### NAT – Accès Internet (PAT)

```bash
config firewall ippool
    edit "PAT-POOL"
        set type overload
        set startip <IP_WAN>
        set endip <IP_WAN>
    next
end
```

---

## 🛡 Politiques de sécurité

### Politique 1 – VLAN 10 → Internet (autorisé)

```bash
config firewall policy
    edit 1
        set name "VLAN10-to-Internet"
        set srcintf "port2"
        set dstintf "port1"
        set srcaddr "10.10.0.0/24"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "HTTP" "HTTPS" "DNS"
        set nat enable
    next
end
```

### Politique 2 – VLAN 20 → Internet (autorisé)

```bash
config firewall policy
    edit 2
        set name "VLAN20-to-Internet"
        set srcintf "port2"
        set dstintf "port1"
        set srcaddr "10.20.0.0/24"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "HTTP" "HTTPS" "DNS"
        set nat enable
    next
end
```

### Politique 3 – Inter-VLAN (bloqué par défaut)

```bash
config firewall policy
    edit 3
        set name "DENY-InterVLAN"
        set srcintf "port2"
        set dstintf "port2"
        set srcaddr "10.10.0.0/24" "10.20.0.0/24"
        set dstaddr "10.10.0.0/24" "10.20.0.0/24"
        set action deny
        set schedule "always"
        set service "ALL"
        set logtraffic all
    next
end
```

> ⚠️ La politique **Deny-All implicite** de FortiGate bloque tout trafic non couvert par une règle explicite.

---

## ✅ Tests de validation

| Test | Source | Destination | Résultat attendu |
|------|--------|-------------|-----------------|
| Ping passerelle VLAN 10 | PC1 (10.10.0.x) | 10.10.0.1 | ✅ Succès |
| Ping passerelle VLAN 20 | PC2 (10.20.0.x) | 10.20.0.1 | ✅ Succès |
| Ping inter-VLAN | PC1 → PC2 | 10.20.0.x | ❌ Bloqué (policy 3) |
| Accès Internet HTTP | PC1 | 8.8.8.8 | ✅ Succès (NAT) |
| Accès Internet HTTP | PC2 | 8.8.8.8 | ✅ Succès (NAT) |
| Traceroute WAN | PC1 | Internet | ✅ Passe par FortiGate |

### Commandes de test (VPCS)

```bash
# Depuis PC1
PC1> ip 10.10.0.10 255.255.255.0 10.10.0.1
PC1> ping 10.10.0.1         # Test passerelle VLAN 10
PC1> ping 10.20.0.10        # Doit être bloqué
PC1> ping 8.8.8.8           # Test accès Internet

# Depuis PC2
PC2> ip 10.20.0.10 255.255.255.0 10.20.0.1
PC2> ping 10.20.0.1         # Test passerelle VLAN 20
PC2> ping 8.8.8.8           # Test accès Internet
```

---

## 🧠 Compétences démontrées

- **Segmentation réseau** : création et gestion de VLANs (IEEE 802.1Q)
- **Routage L3** : SVIs, routage inter-VLAN sur switch Cisco
- **FortiOS** : configuration d'interfaces, politiques de sécurité, NAT/PAT
- **Sécurité périmétrique** : pare-feu NGFW, règles deny-all, principe du moindre privilège
- **Zero Trust Networking** : isolation des périmètres, contrôle explicite des flux
- **Documentation technique** : schémas d'architecture, plans d'adressage, procédures de validation

---

## 👤 Auteur

**AbdoulKader Bagayan**  
Ingénieur Système, Réseaux & Cybersécurité | Île-de-France  
Master Cybersécurité & Cloud – IPSSI Paris (2024)  
Certifications : AZ-900 · SC-900 · CCNA · NSE 1-3 · CEH v13 (en cours)

LinkedIn: [https://www.linkedin.com/in/abdoul-kader-bagayan-network-cybersecurity/](https://www.linkedin.com/in/abdoulkader-bagayan/)


---

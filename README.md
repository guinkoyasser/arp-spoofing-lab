# ARP Spoofing & Man-in-the-Middle — Laboratoire personnel

Laboratoire personnel documentant, de bout en bout, une attaque **ARP Spoofing** et le **Man-in-the-Middle (MITM)** qui en découle : principe théorique, simulation pratique en environnement virtualisé, détection, puis protections. Mené à titre pédagogique dans un environnement isolé et contrôlé.

## Contexte

Le protocole ARP ne prévoit aucun mécanisme d'authentification des réponses qu'il reçoit, ce qui permet à une machine du réseau local de falsifier les associations IP/MAC d'une autre machine. Ce laboratoire reproduit ce mécanisme de bout en bout : empoisonnement de cache ARP, interception de trafic, puis détection et contre-mesures.

**Cadre éthique :** aucune collecte de données personnelles, d'identifiants ou de cookies, aucune technique de dissimulation visant à attaquer un réseau réel. Environnement entièrement virtualisé, isolé de tout réseau physique ou d'Internet.

## Environnement

Trois machines virtuelles (VMware Workstation, réseau Host-only isolé) :

| Rôle | Machine | Adresse IP |
|---|---|---|
| Attaquant / analyse | Kali Linux | 192.168.86.66 |
| Passerelle | Ubuntu Server | 192.168.86.2 |
| Victime | Ubuntu Desktop | 192.168.86.20 |

## Ce qui est démontré

1. **Théorie du protocole ARP** — fonctionnement requête/réponse, cache ARP, absence d'authentification
2. **Architecture et préparation** de l'environnement de test
3. **Observation du fonctionnement normal** d'ARP (capture Wireshark de référence)
4. **Principe de l'ARP Spoofing** — mécanisme d'empoisonnement bidirectionnel
5. **Principe du MITM et ses limites** face au chiffrement TLS/HTTPS
6. **Simulation pratique complète** — empoisonnement avec `arpspoof`, relais IP, anomalie des redirections ICMP, preuve par analyse du TTL et des trames Ethernet
7. **Détection** — surveillance manuelle, script one-liner, déploiement d'`arpwatch`
8. **Protections** — Dynamic ARP Inspection, DHCP Snooping, segmentation VLAN, chiffrement de bout en bout

## Contenu du dépôt

```
├── rapport/
│   └── Rapport_ARP_Spoofing_MITM.pdf     ← rapport complet (29 pages)
└── captures/                              ← captures d'écran annotées du laboratoire
```

## Outils utilisés

`arpspoof` (dsniff), Wireshark, `arpwatch`, outils réseau standards de Kali Linux et d'Ubuntu.

---

*Projet personnel réalisé dans le cadre d'une formation en Télécommunications et Réseaux (INP-HB).*

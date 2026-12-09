# My Project Victron Rip4 VenusOS + Esp32 Ve-Direct + Ha 

![VenusOS](https://img.shields.io/badge/VenusOS-3.86-green)
![ESPHome](https://img.shields.io/badge/ESPHome-2026-blue)
![Hardware](https://img.shields.io/badge/Hardware-ESP32-orange)
![ESS](https://img.shields.io/badge/Victron-MultiPlusII-blue)
![License](https://img.shields.io/badge/license-MIT-green)

![Architecture](Schema_Electrique_V3.png)

# Victron VenusOS DIY Integration (ESP32 + MQTT)

## Introduction

Projet d’intégration **GX-like pour Venus OS** basé sur **ESP32 + ESPHome + MQTT**, permettant
d'utiliser des équipements Victron **sans Cerbo GX**.

Le système permet de créer :

- Batterie GX virtuelle (SmartShunt)
- MPPT GX virtuels (BLE + VE.Direct)
- Smart Meter GX-like (Shelly)
- ESS MultiPlus-II supervisé 48-3000-35
- Automatisations Home Assistant

Compatible VenusOS **3.70+**

Mon Besoin : 
N'ayant pas de gros besoin, compteur 6kva maison BBC chauffage bois thermodynamique talon 250W jour 150 Nuit, pic Max a 4Kw , Routeur MsunPV Charge Boost Thermo + Radiateur Acova Salon 1500w
Mon But dans un premier temps recharger sur le Surplus Uniquement, pouvoir mettre en Pause la charge ou la décharge , si trop de surplus laisser le Routeur Solaire faire son Travail.

Evolution a venir : 
RAS a ce jour

---

## Installation réelle (Configuration de référence)

Ce projet est utilisé en production sur une installation Victron complète.

> **Mise à jour du 27/11/2026 : batterie Docan DO-NOON.**
> Les 2 batteries 24 V (sans BMS communicant) ont été remplacées par une batterie **Docan DO-NOON 51,2 V** dont le BMS
> dialogue en **CAN** avec le GX et devient le seul maître. La configuration actuelle est décrite dans
> [Ma_Conf_Docan.md](Ma_Conf_Docan.md). Les sections « batterie d'origine » ci-dessous sont **conservées** :
> elles restent valables pour une installation avec batteries sans BMS communicant (SmartShunt relayé par l'ESP32).

### Batterie actuelle (depuis le 27/11/2026)

- Docan DO-NOON, LiFePO4 16S, 51,2 V, 314 Ah nominaux (329 Ah de capacité pleine annoncée par le BMS)
- BMS Daren en CAN 500 kbit/s (adaptateur isolé sur le Raspberry Pi), protocole CAN2 `500K_Victron`
- Moniteur de batterie et BMS de contrôle du GX : le BMS Docan
- SmartShunt 500A conservé à titre informatif : aucune automation ne l'utilise
- Surveillance des cellules : proxy BLE ESP32 Heltec V2 (ESPHome) près de la batterie, lu par Home Assistant (intégration BMS BLE, lecture seule). Le CAN reste la seule source pour le pilotage et la sécurité
- Contact sec du MP2 : Sonoff MINI-ZBD (Zigbee2MQTT) à la place du Shelly Uni
- Détails : [Ma_Conf_Docan.md](Ma_Conf_Docan.md) et dépôt [Docan_Noon](https://github.com/patmtp35/Docan_Noon)

### Système GX

- Venus OS **3.86** (mis à jour le 02/12/2026 ; installation d'origine en 3.70)
- Raspberry Pi 4B **4 Go**
- Écran tactile officiel **7 pouces**
- MQTT activé
- VRM activé

---

### Batterie d'origine (remplacée le 27/11/2026)

Configuration batterie :

- 2 × Cloud Energy CLA24-150Ah (Bms-Non comunicant)
- Technologie LiFePO4
- Montage série → 48V
- Capacité totale : 150Ah
- Energie totale : 7680Wh

Mesure batterie :

- SmartShunt 500A
- 2 * Shelly Uni V1 (important le V1)
- BMS logiciel Node-Red & HA en redondance

---

### Onduleur ESS

- MultiPlus-II 48/3000/35
- Mode ESS actif
- Recharge uniquement sur surplus solaire
- SmartShunt utilisé comme référence batterie (configuration d'origine ; depuis le 27/11/2026, la référence est le BMS Docan en CAN)

Pilotage via :

- VenusOS
- Node-Red 
- Home Assistant

---

### MPPT Victron

- 2 × SmartSolar MPPT 100/20
- Esp32 Ve-diret-to-mqtt  (fallback Bluetooth)

Panneaux :

- 4 × Trina Solar Mono 420W ( expo pas terrible )

Puissance totale :

1680W

---

### Production solaire AC

Micro-onduleurs :

- 4 × APSystems DS3-H

Panneaux :

- 8 × Trina Solar Full Black Bifacial 500W

Puissance panneaux :

4000 Wc ( Expo Sud-Est Sud en 50/50 )

Puissance AC :

3200 W

---

### Smart Meter GX-like

Basé sur :

- Shelly Pro3EM
- Node-RED (flux Shelly Pro 3EM, version 2 depuis décembre 2026)

Le Shelly Uni (BMS logiciel, contact sec du MP2) a été remplacé par le BMS Docan en CAN et par un Sonoff MINI-ZBD (Zigbee2MQTT) pour le contact sec.

Fonctions :

- Mesure réseau
- Mesure production AC
- Injection stabilisée
- Compensation ESS

---

### Supervision

Partie du système pilotée par **Home Assistant**.

Fonctions :

- Routage solaire
- Automatisation batterie
- Pilotage ESS
- Chauffage solaire / Eau Chaude
- Monitoring batterie avancé

---

## Architecture

ESP32 → MQTT → VenusOS → VRM

Home Assistant → Automatisations ESS

---

## Contenu du projet

### EspHome_Ble_Vedirect_VenusOs

Interface Victron GX-like basée ESPHome.

Fonctions :

- BLE + VE.Direct redondant
- SmartShunt GX-compatible
- MPPT GX-compatible
- Historique journalier GX-like
- Keepalive VenusOS
- PortalID dynamique

---

### Shelly_VenusOs_nodered

Smart Meter GX-like.

Basé sur :

- Shelly Pro3EM
- Node-RED

Le flux Shelly Uni est conservé dans le dossier pour une installation sans BMS communicant ; il n'est plus utilisé ici. Détails dans le [readme du dossier](Shelly_VenusOs_nodered/readme.md).

---

### MP2_VenusOs_Ha

Configuration ESS MultiPlus-II.

Contient :

- Paramètres ESS
- Notes configuration
- Automatisations Home Assistant

---

### Schéma à jour

![Architecture Docan](Schema_Docan_Architecture_2026-12.svg)

Schéma vulgarisé de l'installation actuelle (batterie Docan, liaison CAN2, proxy BLE, contact sec Sonoff du MP2) : [Schema_Electrique_V3.png](Schema_Electrique_V3.png).

Les anciens schémas ([`old/Schema_Electrique_V2.png`](old/Schema_Electrique_V2.png), `victron_ess_Ha_schema_complet_v3.svg`, `Fonctionement_Victron.png`) décrivent l'installation d'origine (jusqu'au 27/11/2026).

## Zéro injection

Géré par Home Assistant (limitation des micro-onduleurs APsystems par curseur `maxpwr`, boucle de 30 s sur la puissance réseau du GX), pas par le Victron : voir [`Zero_Injection_HA.md`](Zero_Injection_HA.md).

## Ma_Conf.md et Ma_Conf_Docan.md

Réglages Victron de l'installation.

- [Ma_Conf.md](Ma_Conf.md) : configuration d'origine (2 batteries 24 V, SmartShunt)
- [Ma_Conf_Docan.md](Ma_Conf_Docan.md) : configuration actuelle (batterie Docan, BMS en CAN)

---

## Dépendances VenusOS

### dbus-mqtt-devices

Virtual battery GX

https://github.com/freakent/dbus-mqtt-devices

---

### venus-os_dbus-mqtt-solar-charger

Virtual MPPT GX

https://github.com/mr-manuel/venus-os_dbus-mqtt-solar-charger

---

## Version

Victron Unified ESP32 :

v6.6

Testé sur VenusOS 3.86

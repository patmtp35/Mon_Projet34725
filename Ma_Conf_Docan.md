# ⚡ Configuration Victron ESS avec batterie Docan DO-NOON (BMS en CAN)

Cette page décrit la configuration **actuelle** (depuis le 27/11/2026), après le remplacement des 2 batteries
24 V Cloud Energy par une batterie **Docan DO-NOON 51,2 V**.
La configuration d'origine reste décrite dans [Ma_Conf.md](Ma_Conf.md) : elle peut servir de base à une installation
sans BMS communicant.

Les détails de la batterie (BMS, appli, Bluetooth, intégrations Home Assistant) sont dans le dépôt
[Docan_Noon](https://github.com/patmtp35/Docan_Noon).

> Configuration personnelle, fournie à titre informatif. Chaque installation est différente et doit être validée
> électriquement. Une valeur marquée « non revérifié » a été relevée à la date indiquée et n'a pas été contrôlée depuis.

---

## Matériel

- Batterie Docan DO-NOON : LiFePO4 16S, 51,2 V nominal, 314 Ah nominaux (le BMS annonce 329 Ah de capacité pleine)
- BMS Daren, firmware `DR_YP07_16S200JC35_V1.0.7_T1`
- GX : Raspberry Pi 4B, Venus OS **3.86** (mis à jour le 02/12/2026)
- Liaison CAN : adaptateur isolé DSD TECH SH-C30G sur le Raspberry Pi
- MultiPlus-II 48/3000/35, 2 MPPT SmartSolar, SmartShunt 500A (conservé à titre informatif)

---

## Principe : le BMS est le seul maître

- Le BMS Docan est le **moniteur de batterie et le BMS de contrôle** du GX.
- Les valeurs batterie du GX (SOC, tension, courant, puissance) font foi. **Aucune automation n'utilise le SmartShunt.**
- Le BMS apparaît dans Venus OS comme une batterie CAN (unité Modbus **225**, seul service batterie).
  Depuis Venus OS 3.86 son nom affiché est « YP07 16S200JC ». Les identifiants d'entités Home Assistant
  `sensor.pylontech_battery_id_512_*` n'ont pas changé.

---

## CAN

```text
Port : CAN2 (BMS-Can), 500 kbit/s
Protocole CAN2 : 500K_Victron   (protocole indiqué par Docan pour les Victron)
Ancien protocole : 500K PY20_SL13
Dip-switches ADD du BMS : les 4 sur OFF
```

Constats :

- Avec `500K_Victron`, le champ « capacité » lu au CAN est la **capacité restante** (par exemple 179 Ah pour un SOC de 54 %).
  Avec `500K PY20_SL13`, il valait la capacité nominale (314 Ah).
- Le BMS calcule son SOC sur 329 Ah.
- La tension de charge demandée par le BMS (CVL) est de 57,0 V : elle reste **au-dessus** de la limite DVCC ci-dessous,
  c'est cette dernière qui borne la charge.

⚠️ **Dip-switch `ADD` n° 1 sur ON = le BMS disparaît côté Victron** (constaté le 27/11/2026). Laisser les 4 sur OFF.
Après tout essai de liaison PC, contrôler que CAN2 est sur le bon protocole et que le BMS est revenu (redémarrer Venus OS sinon).

---

## DVCC (Venus OS)

```text
DVCC : ON
Limit managed battery charge voltage : ON, 54.4 V   (ne jamais désactiver)
Maximum charge current : 30 A
```

Le courant de charge maximal **ESS** est en plus abaissé à 10 A ou 1 A par Home Assistant quand le GX est en sustain : voir
« Sustain et courant de charge » dans [HA_VenusOs](MP2_VenusOs_Ha/HA_VenusOs/README.md).

Relevé en Modbus le 01/12/2026. Les états SVS / STS / SCS ont été relevés le 27/11/2026 avec l'ancien protocole
et **ne sont pas revérifiés** depuis le changement de protocole ni depuis Venus OS 3.86.

## ESS

```text
Mode : Optimized without BatteryLife (BatteryLife désactivé)
Minimum SOC : 17 %   (15 % jusqu'au 01/12/2026)
Maximum inverter power : 2000 W   (1900 W avant le 30/11/2026)
Grid setpoint : -10 W
```

Le minimum SOC a été relevé de 15 à 17 % pour rester à l'écart de l'alarme « SOC bas » du BMS (15 %).
Efficacité non vérifiée en conditions réelles : un écart de SOC entre le BMS et le GX reste possible.

---

## MultiPlus-II (VE Configure, chargé le 27/11/2026)

| Réglage | Ancien | Nouveau |
|---|---|---|
| Capacité | 150 Ah | 300 Ah |
| Coupure dynamique (4 points) | 52 / 50 / 49,2 / 48 V | 48,00 V partout |
| Redémarrage | non relevé | +1,20 V |
| Sustain | 54,00 V | 50,00 V |

Le chargeur est inchangé : absorption 54,40 V, float 53,60 V, 35 A.
La valeur de coupure de 48,00 V est un **choix fait pendant la migration, pas une valeur fournie par Docan**.

## MPPT SmartSolar (relevé le 27/11/2026)

```text
Battery voltage : 48 V       Charger enabled : ON
Absorption : 54.40 V         Float : 53.60 V
Equalization : OFF           Temperature compensation : OFF
Re-bulk offset : 0.20 V      Absorption duration : 25 min (fixe)
Tail current : 4.5 A
```

Les MPPT sont publiés vers le GX par MQTT (lecture seule) : **le BMS ne les pilote pas**. Garder leur absorption
à 54,40 V ou moins. La coupure basse température (5 °C) est inactive, faute de source de température.

---

## Seuils du BMS (lus dans l'appli Docan le 01/12/2026, rien écrit)

| Paramètre | Protection | Alarme |
|---|---|---|
| Tension cellule haute | 3650 mV | 3580 mV |
| Tension cellule basse | 2700 mV | 2800 mV |
| Tension pack haute | 58,4 V | 57,0 V |
| Tension pack basse | 43,2 V | 44,8 V |
| Écart entre cellules | 800 mV | 500 mV |
| Surintensité (charge et décharge) | 220 A | 205 A |
| Température charge haute | 60 °C | 55 °C |
| Température charge basse | 0 °C | 5 °C |
| Température décharge haute | 65 °C | 60 °C |
| Température décharge basse | -20 °C | -15 °C |

SOC bas : alarme à 15 %, retour à 20 %.

Précautions :

- Ne pas appliquer de mise à jour de firmware sans confirmation écrite du fabricant (le guide fourni vise un autre modèle de BMS).
- Ne pas écrire de paramètre depuis l'appli sans avoir noté les valeurs d'origine.
- Le démarrage de l'équilibrage n'est pas identifié avec certitude. Avec une limite de charge à 54,4 V
  (3,40 V par cellule en moyenne), un seuil d'équilibrage à 3,40 V ou plus risque de ne presque jamais démarrer.

---

## Contact sec du MP2

Depuis le 30/11/2026, le contact sec « remote » du MP2 est commandé par un **Sonoff MINI-ZBD** (Zigbee2MQTT)
et non plus par un relais Shelly Uni.
L'entité Home Assistant est `switch.remote_mp2_on_off` (ON = MP2 en marche), reprise à l'identique
pour ne modifier aucune automation.

---

## Home Assistant

Voir [MP2_VenusOs_Ha/HA_VenusOs/README.md](MP2_VenusOs_Ha/HA_VenusOs/README.md), section « Depuis la migration Docan ».

## Zéro injection

Géré par Home Assistant, pas par le Victron (Limit AC export OFF) : voir [Zero_Injection_HA.md](Zero_Injection_HA.md).

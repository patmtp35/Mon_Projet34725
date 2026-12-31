
# Intégration Home Assistant ↔ Victron MultiPlus-II (MP2)

## Présentation

Ce document décrit comment **Home Assistant (HA)** interagit avec l’**onduleur/chargeur Victron MultiPlus-II (MP2)** dans l’architecture actuelle.

L’installation repose sur :

- Victron MultiPlus-II 48/3000
- MPPT Victron
- SmartShunt 500A
- Venus OS sur Raspberry Pi (GX)
- MQTT
- Home Assistant
- ESS Victron (Energy Storage System)

Home Assistant ne pilote directement le MultiPlus-II. et il communique aussi avec **Venus OS**, qui agit comme contrôleur central du système Victron.

Architecture simplifiée :

Panneaux solaires → MPPT → Batterie → MultiPlus-II → Maison / Réseau  
↑  
Venus OS  
↑  
MQTT  
↑  
Home Assistant


---

# Architecture du système

## Couche Victron

L’écosystème Victron gère :

- la charge batterie
- l’onduleur
- les flux réseau / maison
- la logique ESS

| Équipement | Rôle |
|------------|------|
| MultiPlus-II | Onduleur / chargeur |
| MPPT | Régulateur solaire |
| SmartShunt | Surveillance batterie |
| Venus OS | Contrôleur central |


---

# Flux de communication

La communication passe par **MQTT exposé par Venus OS**.

Victron Device → D-Bus Venus OS → dbus-mqtt → MQTT Broker → Home Assistant

Home Assistant peut donc :

- lire les états du système
- envoyer des commandes ESS
- déclencher des automatisations


---

# Contrôles principaux du MP2 depuis Home Assistant

## Consigne de puissance réseau (Grid Setpoint)

Permet de définir la puissance échangée avec le réseau.

Entité typique :

number.gx_device_point_de_consigne_de_puissance_ca

Utilisation :

| Consigne | Comportement |
|----------|-------------|
| 0 W | neutre |
| négatif | injection réseau |
| positif | import réseau |

Exemple :

Grid setpoint = -50W  
Permet d’éviter les imports réseau.


---

# Limitation du courant de charge ESS

Permet de limiter la vitesse de charge de la batterie.

Entité :

number.system_setup_courant_de_charge_maximal_ess

Utilisation :

- limiter la charge nocturne
- protéger les batteries
- adapter la charge au surplus solaire


---

# Limitation de puissance de l'onduleur

Permet de limiter la puissance fournie par la batterie.

Entité :

number.gx_device_limite_de_puissance_maximale_de_l_onduleur_ess

Utilisation :

- bloquer la décharge
- protéger la batterie
- limiter la puissance délivrée


---

# Mode pause du MultiPlus-II

Le MP2 peut être mis en pause virtuellement en définissant :

puissance onduleur = 0 W  
courant de charge = 0 A

Résultat :

- charge batterie bloquée
- décharge batterie bloquée
- système toujours alimenté

Utilisé pour :

- protection batterie
- maintenance
- équilibrage batterie


---

# Contrôle de l'entrée AC

Dans cette installation l’entrée AC peut être coupée via une prise connectée.

Entité :

switch.prise_prod_batteries

Lorsque l’entrée AC est coupée :

- le réseau est déconnecté
- la charge réseau est impossible
- le MP2 passe en mode onduleur


---

# Surveillance de la batterie

Les informations batterie proviennent du SmartShunt :

sensor.victron_unified_interface_smartshunt500a_battery_power  
sensor.gx_device_tension_de_la_batterie_cc  
sensor.gx_device_soc_cible_dynamic_ess

Utilisation :

- déclenchement automatisations
- protection batterie
- optimisation solaire


---

# Protection contre le déséquilibre des batteries

Surveillance via :

sensor.bms1_24v150ah_adc  
sensor.bms2_adc  
sensor.battery_voltage_delta

Logique typique :

| Écart | Action |
|------|------|
| <0.4V | normal |
| 0.4-0.7V | alerte |
| >0.7V | protection |

Actions possibles :

- pause MP2
- arrêt de charge
- notification

Reprise automatique lorsque l’équilibre revient.


---

# Gestion du surplus solaire

Home Assistant pilote plusieurs consommateurs pour absorber le surplus solaire.

Exemples :

- radiateurs
- chauffe‑eau thermodynamique
- routeur solaire
- recharge batterie

Logique simple :

Production solaire > consommation  
→ activation charges


---

# Gestion tarifaire Tempo

Le système intègre les signaux tarifaires RTE Tempo.

Capteurs :

sensor.rte_tempo_couleur_actuelle  
sensor.rte_tempo_prochaine_couleur

Exemple :

Si demain = jour rouge  
et SOC batterie < 80 %

→ blocage décharge batterie  
→ stockage énergie


---

# Automatisations de sécurité

Exemples :

Protection décharge batterie :

battery power < -50W  
→ arrêt radiateurs solaires

Surveillance alarmes MP2 :

- ripple
- batterie faible
- perte réseau

Les alertes utilisent :

script.alert_manager


---

# Avantages de l’intégration Home Assistant

Cette architecture permet :

- automatisations avancées
- optimisation autoconsommation
- protection batterie
- gestion tarifaire
- supervision complète

Home Assistant agit comme un **EMS (Energy Management System)** au-dessus de Victron ESS.


---

# Limites

Points importants :

- ESS Victron reste le contrôleur principal
- éviter les boucles d'automatisation
- respecter les limites du système
- ne pas court-circuiter les sécurités Victron




---

# Depuis la migration Docan (27/11/2026)

Les sections ci-dessus décrivent l'installation d'origine (2 batteries 24 V, SmartShunt, deux Shelly Uni).
Ce qui a changé depuis le remplacement par la batterie Docan DO-NOON (voir [Ma_Conf_Docan.md](../../Ma_Conf_Docan.md)) :

## Mesures batterie

Les automations lisent les valeurs batterie du **GX** (le BMS Docan en CAN en est la source), plus le SmartShunt :

```text
sensor.gx_device_charge_de_la_batterie_cc   (SOC)
sensor.gx_device_dc_battery_power
sensor.gx_device_dc_battery_voltage
```

Le BMS apparaît sous `sensor.pylontech_battery_id_512_*` (nom hérité du protocole CAN, inchangé même si Venus OS
affiche maintenant « YP07 16S200JC »).

## Contact sec du MP2

La mise en marche / arrêt du MP2 passe par `switch.remote_mp2_on_off`, un Sonoff MINI-ZBD (Zigbee2MQTT) câblé
sur le contact sec « remote » du MP2. Il remplace le relais d'un Shelly Uni, avec le même nom d'entité.

## Protection contre le déséquilibre

Il n'y a plus qu'une batterie et son BMS gère l'équilibrage des cellules. La chaîne d'automations de protection
décrite plus haut (`bms1` / `bms2`, écart de tension) a été désactivée : elle ne concerne que l'installation d'origine.

## Alarmes MP2

Les capteurs d'alarme du MP2 valent `no_alarm`, `warning` ou `alarm` (et non `0` / `1`). La détection se déclenche
sur `alarm` pendant 10 s (surcharge, température, batterie faible, perte réseau). Ne pas déclencher sur `warning`.

## Jours Tempo Rouge

- **La veille :** dès que RTE annonce un lendemain Rouge, si le jour en cours n'est pas Rouge et si le SOC est sous 80 %,
  la décharge est coupée (`switch.mp2_batterie_active` OFF) pour garder l'énergie : automation `tempo_anticipation_jour_rouge`.
- **Jour Rouge :** la batterie produit.
- **La nuit (22 h à 6 h) :** la décharge n'est coupée que si le lendemain est **encore Rouge (ou inconnu)** et si le SOC est
  sous le seuil de nuit. Elle reste coupée jusqu'à 6 h 00 : automation `tempo_gestion_batteries_hp_hc_rouge`.
  Si le lendemain est Bleu ou Blanc, la batterie continue de décharger jusqu'au SOC minimum ESS (17 %).
  Cette condition sur le lendemain date du 31/12/2026 et **n'a pas encore été observée en réel**.
- **Seuil de nuit :** figé à 22 h à 30 % si Solcast prévoit au moins 5 kWh le lendemain et 3 kWh le surlendemain, sinon 35 %.
- **Filet de 6 h 15 :** si le jour est Rouge mais que le mode Rouge ou la décharge est resté coupé, les deux sont réactivés :
  automation `tempo_filet_6h15_jour_rouge`.

## Sustain et courant de charge

L'automation « MP2 Gestion Sustain / Maintain » réagit quand le GX passe en `sustain`, `sustain_alt` ou `maintain`.
Elle agit sur le courant de charge maximal ESS (`number.gx_device_courant_de_charge_maximal_ess`) :

| Situation | Action |
|---|---|
| Nuit d'hiver (22 h à 6 h, octobre à avril), jour Bleu ou Blanc, ou Rouge suivi d'un Rouge | charge à 10 A |
| Jour Bleu, hors de cette fenêtre | charge à 1 A |
| Jour Rouge (hors de cette fenêtre), ou Blanc de 7 h à 22 h | ESS en pause ; MP2 arrêté si la pause dure plus de 10 minutes |
| Sustain depuis plus de 20 minutes, hors fenêtre de nuit | redémarrage du MP2 (sauf jour Bleu avec SOC à 45 % ou moins) |
| Sortie de sustain | retour à 30 A |

Le retour à 30 A après les limites à 1 A ou 10 A a été corrigé le 25/12/2026 (limite sous 29,5 A et sustain terminé depuis
plus de 5 minutes) et **n'a pas encore été observé en réel**.

## Cycle de nuit du ballon thermodynamique

À 22 h 15, hors jour Rouge et si l'eau est sous 45 °C, une automation :

1. coupe le MP2 (`switch.remote_mp2_on_off`), pour que le ballon ne tire pas sur la batterie ;
2. allume le ballon et passe `input_boolean.ballon_auto_active` à ON ;
3. rallume le MP2 à la fin de la chauffe (détection de fin de chauffe).

Si le ballon est coupé en cours de cycle (à la main, par exemple), la détection de fin de chauffe ne se déclenche pas,
le drapeau reste à ON et le MP2 reste éteint. Une seconde automation sert de filet de sécurité : ballon éteint pendant
2 minutes alors que le drapeau est ON → drapeau remis à OFF et MP2 rallumé (hors mode maintenance).

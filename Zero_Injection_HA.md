# Zéro injection : géré par Home Assistant

Le zéro injection n'est **pas** géré par le Victron (ESS : `Limit AC export` = OFF, consigne réseau -10 W). Il est géré par **Home Assistant**, qui limite la puissance des micro-onduleurs APsystems DS3 couplés en AC.

> Dernière relecture des automations : 06/12/2026. Les automations « Reset Quotidien » et « Reset Immédiat » sont décrites d'après mes mémos (non relues ce jour).

## Pourquoi HA

- Les micro-onduleurs APsystems DS3 sont raccordés à une passerelle **ECU-R-Pro** (intégration HACS `apsystems_ecu_reader`).
- Le zéro injection natif par pince CT demande une ECU-C, que je n'ai pas.
- Chaque onduleur expose donc un curseur HA `maxpwr` (limite de puissance), que HA ajuste en boucle.

## Principe

Une boucle de régulation incrémentale dans l'automation `⚡ Zero Export DS3 - Contrôle Incrémental`, qui tourne **toutes les 30 secondes** tant que l'interrupteur `input_boolean.zero_export_ds3_actif` est ON.

Mesure : `sensor.gx_device_grid_power_l1` (puissance réseau lue par le GX, rafraîchie en quelques secondes). Négatif = injection.

| Situation | Action sur les 5 curseurs `maxpwr` |
|---|---|
| réseau < -tampon (injection) | baisse de 20 W (50 W pour les 2 onduleurs 880 VA, facteur 0,4) |
| réseau > 0 (soutirage) | hausse de 15 W (38 W pour les 880 VA) |
| entre les deux (zone morte) | aucune écriture |

Depuis le 14/12/2026, un curseur n'est écrit que si sa valeur change : en butée (500 W ou 20 W), l'ECU ne reçoit plus
d'écriture inutile. Les automations sont dans le dépôt
[homeassistant](https://github.com/patmtp35/homeassistant/tree/main/zero-export-ds3). L'effet sur la régulation reste à voir en saison.

- Plancher 20 W, plafond 500 W par onduleur.
- **Tampon** (zone morte côté injection) : 120 W quand le système est en absorption, sinon la valeur du helper `input_number.zero_export_tampon_reseau_w` (70 W).
- Pas de baisse plus grand que le pas de hausse : on privilégie la réactivité pour éviter d'injecter.
- Si l'interrupteur est OFF et qu'au moins un curseur est sous 500 W, ils sont tous remis à 500 W (pas d'écriture si tout est déjà à 500 W).

## Activation et désactivation automatiques

Automation `Zero Export DS3 - Activation Auto Saisonnière` (activée par `input_boolean.zero_export_auto_saisonnier`) :

- **Activation** : le système passe en absorption ou float, ou le SOC dépasse 99 % pendant 2 min ; uniquement entre le **01/05 et le 15/10**, de jour (lever à coucher du soleil), et si le zéro injection est inactif.
- **Désactivation** : SOC sous 97 %, ou production de l'ECU sous 100 W ; contrôlée à chaque changement d'état du système et toutes les 5 minutes.
- Après le 15/10 il reste inactif : en hiver, le surplus part dans les radiateurs (routeurs MsunPV et F1ATB), pas à l'injection.

## Sécurités

- `Zero Export DS3 - Remontée Urgente Décharge MP2` : si le MP2 reste en décharge 1 min alors que le zéro injection est actif et que le SOC dépasse 97 %, les curseurs montent d'un coup de +80 W (+200 W pour les 880 VA), pour que la batterie ne se vide pas en plein soleil.
- `🌙 Zero Export DS3 - Reset Quotidien 00h30` : remet les 5 curseurs à 500 W chaque nuit, quel que soit l'état de l'interrupteur.
- `🔄 Zero Export DS3 - Reset Immédiat Sliders` : remet les curseurs à 500 W après 90 s de désactivation (un blip de 16 s ne déclenche rien).

## Limites connues

- Chaque écriture vers l'ECU prend environ 2,3 s : un cycle complet des 5 curseurs dure environ 11 s, d'où le pas de 30 s.
- L'ECU met plusieurs minutes à refléter la consigne dans sa propre production (APsystems déconseille moins de 300 s entre deux mises à jour), ce qui limite la finesse de la régulation. Un pas proportionnel et un cycle plus long ont été essayés : ils donnaient un yoyo continu. Les pas fixes ont été conservés.
- Quelques pics d'export récurrents n'ont pas de cause identifiée.
- Depuis la batterie Docan (27/11/2026), le SOC lu est celui du BMS via le GX (`sensor.gx_device_charge_de_la_batterie_cc`). La logique n'a pas encore tourné en été avec la nouvelle batterie : à revalider au printemps.

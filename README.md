# Aurora Sofle avec dongle USB

Les deux moitiés utilisent des nice!nano v2. Le dongle Seeed XIAO nRF52840
Sense utilise la cible ZMK `seeeduino_xiao_ble`. Il doit rester branché
et reçoit les événements des moitiés par Bluetooth.

## Installation

Télécharger la nouvelle archive du workflow « Build ZMK firmware » après
le push. Décompresser les fichiers avant de les copier.

| Carte | Firmware | Réinitialisation des appairages |
| --- | --- | --- |
| Dongle XIAO | `sofle_dongle_xiao.uf2` | `settings_reset_xiao.uf2` |
| nice!nano gauche | `sofle_left.uf2` | `settings_reset_nano.uf2` |
| nice!nano droit | `sofle_right.uf2` | `settings_reset_nano.uf2` |

Si les moitiés sont déjà flashées, commencer par le dongle seul.

1. Éteindre les moitiés. Brancher le XIAO et appuyer deux fois rapidement
   sur Reset. Copier `sofle_dongle_xiao.uf2` sur le lecteur UF2.
2. Après le redémarrage, vérifier que le PC détecte un clavier USB,
   même avec les moitiés éteintes. Si le lecteur UF2 reste visible,
   vérifier le modèle dans `INFO_UF2.TXT` et le fichier copié.
3. Allumer les deux moitiés à proximité du dongle. Tester chaque côté
   et les encodeurs. Aucun appairage Bluetooth avec le PC n’est nécessaire.

Pour une première migration depuis un clavier sans dongle ou en cas
d’échec de l’appairage après détection USB, effacer les anciens réglages
sur les trois cartes. Pour chacune, entrer en mode UF2 par double reset,
copier le fichier de réinitialisation correspondant et laisser redémarrer.
Une fois les trois cartes réinitialisées, revenir en mode UF2 et installer
les firmwares du tableau. Démarrer le dongle puis les deux moitiés.

Pour modifier seulement les touches dans `config/splitkb_aurora_sofle.dtsi`,
recompiler et flasher le dongle seul. ZMK Studio est activé sans verrouillage.

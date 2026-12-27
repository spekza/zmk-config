# Aurora Sofle avec dongle USB

Les trois contrôleurs ciblent le nice!nano v2. Le dongle exécute la disposition
définie dans `config/splitkb_aurora_sofle.dtsi` et reçoit les événements des
deux moitiés par Bluetooth. Il doit rester branché. Les écrans nice!view
affichent désormais tous les deux les informations de périphérique.

## Première migration

1. Après un push, télécharger et décompresser l’archive firmware du workflow
   GitHub Actions « Build ZMK firmware ».
2. Éteindre les deux moitiés. Pour chaque contrôleur, passer en mode bootloader
   (double reset sur nice!nano v2), puis copier `settings_reset.uf2` sur le
   lecteur USB. Cette étape efface les paramètres et les anciens appairages.
   Débrancher chaque contrôleur après le redémarrage.
3. Repasser chaque contrôleur en mode bootloader et installer son fichier.
   Utiliser `sofle_left.uf2` à gauche, `sofle_right.uf2` à droite et
   `sofle_dongle.uf2` sur le dongle. Laisser les moitiés éteintes.
4. Brancher le dongle en USB, puis allumer les moitiés à proximité.
   L’appairage des moitiés est automatique. Tester chaque côté et les encodeurs.
   Aucun appairage Bluetooth avec le PC n’est nécessaire en USB.

Pour modifier seulement les touches, recompiler et flasher le dongle seul.
Conserver les appairages lors des mises à jour ordinaires.
ZMK Studio est activé sans verrouillage sur le dongle.

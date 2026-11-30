## 2027.3.6 — réception des niveaux sous Windows

- Correction de la lecture de l’adresse MAC de la carte correspondant exactement à l’interface Dante choisie sous Windows. L’absence de cette information empêchait la demande de vu-mètres détaillés d’être envoyée.
- Vérification réelle par l’utilisateur sur une Yamaha QL1 : niveaux détaillés reçus sur UDP 8752 et valeurs en dBFS visibles. Cette validation ne couvre pas tous les modèles du réseau.
- Les appareils peuvent fournir des niveaux détaillés, la seule présence de signal, ou aucune donnée de niveau. Les patchs et réglages audio ne sont pas modifiés par cette correction.

Publication Windows ; macOS reste en 2027.3.3 jusqu’à qualification et publication des nouveaux DMG.

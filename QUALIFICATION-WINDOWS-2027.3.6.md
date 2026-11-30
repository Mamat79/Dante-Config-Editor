# Dante Config Editor 2027.3.6 — qualification Windows

Source privée : `aaa5fd7ec21efbf6d023b0ce7939d3f8d169e2bc`. Arbre : `1e24067fc7d4a6e86dcd47781b793a7d488b5663`.

- 1 114 tests du moteur dans le périmètre de régression autorisé, 110 tests de l’interface partagée sous Windows, 19 tests du compagnon, 25 contrôles de packaging et 18 tests simulés du service historique réussis. Les reproductions d’exploit restent exclues du filtre moteur.
- Compilation WPF sans erreur ni avertissement. Le véritable EXE du Setup extrait a démarré et s’est fermé normalement (code 0) sur bureau isolé, sans ouvrir de projet ni accéder au réseau Dante.
- Le runtime extrait passe les 19 tests et la simulation. Les modules corrigés sont identiques octet par octet au correctif local essayé par l’utilisateur.
- Sur sa Yamaha QL1 Sono, l’utilisateur a confirmé les niveaux détaillés reçus sur UDP 8752 et les barres actives. Cette observation qualifie ce cas Windows, pas tous les modèles ni une réception native Mac.
- Les banques, fonctions hors ligne/en ligne/mixte, licences et protocole StageFlow LIVE sont conservés. Installateur non signé. Mac reste en 2027.3.3 tant que ses nouveaux DMG ne sont pas qualifiés et publiés.

## English

Windows 2027.3.6 was built from the exact private source above. The extracted commercial EXE started and closed normally on an isolated desktop (exit 0). Companion hashes, 19 companion tests and simulation passed. The user confirmed detailed levels and active bars from one real Yamaha QL1 on Windows, UDP8752, using byte-identical corrected modules. This does not qualify all device models or native Mac reception. Existing banks, offline/online/hybrid functions, licensing and StageFlow LIVE protocol are preserved. The installer is unsigned. Mac remains 2027.3.3 pending its separate qualification and publication.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| DanteConfigEditor2027_Installer.exe | 103053660 | e3c31ae870da2d603ab56e19f24712313ada6c1e70be05f8b43e1a1f073a59c6 |
| DanteConfigEditor2027_Installer.exe.sha256 | 102 | 1df37e4771ce44d93293c5f490eb5ac859b59491d7b4b2a4bdad9aceb912f626 |
| Notice_DanteConfigEditorV3_FR.pdf | 3019815 | b6a1ff6ce3a24d78ae0a0cec66d94675bb323d558caccd44f7425a217bf46f55 |
| Notice_DanteConfigEditorV3_EN.pdf | 2858071 | e3acaeb2f3c73b8e7c7c8428f1be691ff9cfb766777a9325d252450d62a5045d |
| QuickStart_DanteConfigEditorV3_FR.pdf | 136185 | bb0facd4fc4720471e3a5d5ea4e55903fab7ffbb806495be45bd87e697da157b |
| QuickStart_DanteConfigEditorV3_EN.pdf | 135231 | bb3a09ce679aebc63b62c06b76ce56d5bcbfd5a0bcf69f2cf733f5361708505d |

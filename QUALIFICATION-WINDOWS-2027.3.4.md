# Dante Config Editor 2027.3.4 · qualification Windows

Source privée : `9d6f46d622fd09f0ae3c8c01dbe7da7b296d5be6`. Arbre construit : `64d1215e499bfc31b25fff7e4ee0f19f9618892d`.

- 1 103 cas moteur autorisés, 105 cas d’interface partagée exécutés localement, 25 contrôles Python et 8 parcours légitimes simulés du service historique de licences ont réussi.
- Les scénarios de reproduction d’exploit ont été exclus du mandat : les résultats ne constituent pas une validation dynamique de toute la surface de sécurité. Les protections de ces scénarios ont fait l’objet d’une lecture statique.
- Compilation WPF sans erreur ni avertissement. L’EXE commercial du paquet extrait a ouvert une fenêtre réactive et s’est fermé normalement, code 0, sur un bureau Win32 isolé, sans utiliser l’entrée du bureau utilisateur, ouvrir un XML ou accéder au réseau Dante.
- 2 471 fichiers extraits, 2 181 empreintes du compagnon et quatre PDF Windows vérifiés ; moteur réseau testé en simulation locale. Les contrats de version ont aussi été vérifiés dans le paquet.
- Le catalogue historique et les trois archives de banques sont préservés. Le catalogue v2 distinct est authentifié par le digest compilé `ef3975e0e0953777f066202dbe77c4a3a9ee101a0b717ff3f11d6bb8f586fab9`.
- Les parcours Dante hors ligne, en ligne et mixtes et le contrat LIVE existant sont conservés. La migration HTTPS de StageFlow LIVE et le déploiement du service web historique sont séparés de cette installation desktop.
- Installateur Windows non signé. Cette qualification ne prouve ni une installation de terrain ni une connexion à du matériel Dante physique.
- Les téléchargements Mac restent en 2027.3.3 ; aucun paquet Mac n’a été reconstruit dans cette livraison Windows.

## English

The authorized scope passed 1,103 Core cases, 105 shared-interface cases run locally, 25 Python checks and 8 legitimate simulated license-service cases. Exploit reproductions were excluded; these counts are not a complete dynamic security audit. The extracted commercial Windows EXE started and closed normally with exit 0 on an isolated Win32 desktop, without user-input capture, project XML or Dante network access. Extracted content, network-engine hashes, simulated networking, version contracts and four Windows PDFs passed. Existing bank archives and the legacy catalog are preserved alongside a separately pinned v2 catalog. StageFlow LIVE HTTPS migration and historical web-service deployment are separate. The installer is unsigned; physical Dante hardware and field installation were not tested. Mac packages remain 2027.3.3.

| Fichier / File | Octets / Bytes | SHA-256 |
| --- | ---: | --- |
| DanteConfigEditor2027_Installer.exe | 103029314 | 0fa0992fb7d9b279add4424cf5b46d6e02263e9ddf67f52e22e4567f033b5b5c |
| DanteConfigEditor2027_Installer.exe.sha256 | 102 | df34a1592dfa9c9a49fdc74050bf6ae0cec78621bf944aa5518eced3f9796d17 |
| Notice_DanteConfigEditorV3_FR.pdf | 3017399 | ba9e6d2f8c7d48386d763b681a797279ab249a164683e971527673777547a027 |
| Notice_DanteConfigEditorV3_EN.pdf | 2856110 | 38c9ab72ddcb768d01635f79c7a452396b79c9b698bd18b70a8b4c138c43616f |
| QuickStart_DanteConfigEditorV3_FR.pdf | 134480 | c47ff4ad7e26845adc5ae0168687baf297dfa6d2f56f76ce92f938ffa9435929 |
| QuickStart_DanteConfigEditorV3_EN.pdf | 133519 | 981fe3186fcc1953fbf50a351b55cc4fc5f75ac8a0c4df17dd7434929b24217e |

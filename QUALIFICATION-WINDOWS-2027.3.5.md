# Dante Config Editor 2027.3.5 — qualification Windows

Source privée : `7a84416807f5016ff3989819629226073e8d3fdf`.

- 1 114 tests du moteur dans le périmètre de régression autorisé, 14 tests synthétiques du compagnon, 25 contrôles de packaging, 18 tests simulés du service historique et 5 nouveaux contrôles de dialogue ont réussi. Les 105 contrôles de base de l’interface partagée restent la preuve précédente ; les reproductions d’exploit sont exclues du filtre moteur.
- Compilation WPF sans erreur ni avertissement. Le véritable EXE du Setup extrait a démarré sur un bureau Win32 isolé et s’est fermé normalement (code 0), sans projet ni réseau Dante réel.
- Les sept modules compagnons correspondent au pin, dont les trois nouveaux modules. Le runtime extrait a passé les 14 tests synthétiques et le smoke en simulation.
- Le suivi des niveaux et l’attribution des sources ont été testés sur données synthétiques. Aucune réception de vu-mètres sur matériel Dante physique n’est revendiquée.
- Le dépatch global exige confirmation. L’annulation explicite ne mémorise que les suppressions acquittées et relues ; les changements concurrents sont bloqués. La vérification utilise clé de découverte, nom, IP et métadonnées de canal, sans identité matérielle EUI indépendante.
- Installateur non signé. Mac reste en 2027.3.3, nouvelle fabrication programmée après renouvellement gratuit Codemagic. Aucun changement de prix, licence ou protocole StageFlow LIVE.

## English

Windows 2027.3.5 was built from the exact private source above. The extracted commercial EXE started and closed normally on an isolated desktop, exit 0. Companion hashes, synthetic tests and simulation passed. Real Dante hardware meter reception is unqualified. Global disconnect requires confirmation; explicit undo restores only acknowledged and read-back-confirmed removals and blocks concurrent route changes. Identity checks use discovery key, name, IP and channel metadata rather than an independent hardware EUI. The installer is unsigned. Mac remains 2027.3.3 pending its separately scheduled free-quota build. No pricing, licensing or StageFlow LIVE protocol change.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| DanteConfigEditor2027_Installer.exe | 103054878 | ca77118ec0a17025f03255ba6afbc95295c7338e56e8e80b6bf8a9f9fdb5a281 |
| DanteConfigEditor2027_Installer.exe.sha256 | 102 | 444790fc98b1677ca778fb27e4dce0a82f80f5647c4f3f613c544dc090fd2dcb |
| Notice_DanteConfigEditorV3_FR.pdf | 3019637 | 0e32a3ea8908f60d00f94952c5470fc8c87b0cd89a955f61678f353228bddddd |
| Notice_DanteConfigEditorV3_EN.pdf | 2857925 | c9d834339d404bdc6c6921ecb2bfca262fce7e08751f04cf91c2fc4e17cea125 |
| QuickStart_DanteConfigEditorV3_FR.pdf | 136185 | 288ec69f0dd66be261386c216f17791db58ecb78f353a2148a25d6b0be36274f |
| QuickStart_DanteConfigEditorV3_EN.pdf | 135231 | 17c722e2250e164f3780d6ba7b9ed839635021d340dccac9cd11e21fff1d23ad |

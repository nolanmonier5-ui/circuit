# GT5 Circuit Edition

Fork de [Laufbursche Edition](https://github.com/Laufbursche42/nv-lb-edition) de Laufbursche, réservé à la **NAVEE GT5 Max**
(écran 1.0.0.4 · contrôleur 0.0.1.3 · BMS 1.0.1.1). Licence : PolyForm Noncommercial 1.0.0 + conditions additionnelles (voir license.md).

## Ce qui change par rapport à l'original
- **GT5 Max uniquement** : le patcher n'accepte plus que l'écran GT5 1.0.0.4 et les contrôleurs GT5 Max 0.0.1.1 / 0.0.1.6. Tout autre firmware est refusé.
- **Bouton Bridée / Débridée** en grand sur l'accueil (avec le patch « Limiteur commutable » de l'écran). Vitesse libre au choix : 25 · 27 · 30 · 35 · 40 km/h ; vitesse bridée : 20 · 22 · 25 km/h. Batterie, température et distance de freinage estimée affichées.
- **Débridage permanent du contrôleur** jusqu'à **50 km/h** (25 · 27 · 32 · 35 · 40 · 45 · 50 selon la version). Dans ce cas le bouton est désactivé : le contrôleur patché ignore l'écran.
- 40 km/h = vitesse d'usine de la GT5 Max US (même moteur 700 W / 1638 W, même batterie 46,8 V). 45 et 50 dépassent la conception d'usine.
- Correction d'un bug de l'original : le contrôleur GT5 Max patché (marqueur 4411 / 4413) n'était pas reconnu comme patché.
- **Contrôleur 0.0.1.3** : aucun patch n'existe pour cette version. L'app propose par défaut le contrôleur officiel le plus récent (0.0.1.6), patché - une mise à niveau, pas un retour en arrière.
- **Garde-fou batterie** : flash bloqué sous 50 % de batterie.
- **Interface en français** par défaut (écrans connexion, patcher, flash et guide ; le reste retombe en anglais).
- Les vérifications d'origine restent : chaque octet patché est contrôlé avant écriture, un firmware non d'origine est refusé, CRC recalculé.

## Compiler l'APK (sans rien installer)
1. Crée un compte GitHub, puis un nouveau dépôt (privé si tu veux).
2. Envoie le contenu de ce dossier dans le dépôt (bouton « uploading an existing file », glisser-déposer).
3. Onglet **Actions** → **Compiler l'APK** → **Run workflow**.
4. Après ~5 min, ouvre l'exécution terminée et télécharge l'artefact **circuit-edition-apk** (zip contenant l'APK).
5. Sur ton Android : autorise « sources inconnues » et installe l'APK.

## Avertissement
Le patch GT5 Max est **expérimental** : jamais confirmé sur une vraie trottinette. Un flash raté du contrôleur ne se répare qu'au SWD
ou en changeant la pièce. Circuit / terrain privé uniquement.

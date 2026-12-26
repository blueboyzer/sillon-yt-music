# Sillon

Une coque légère en Rust pour YouTube Music, avec son propre style. Usage privé, non officielle, sans lien avec Google.

- **Lancer** : garde `sillon.exe` et `WebView2Loader.dll` dans le même dossier, puis ouvre `sillon.exe`.
- **Mises à jour** : automatiques. Sillon cherche une nouvelle version au démarrage puis toutes les demi-heures, et regarde aussi Téléchargements. Il l'installe tout seul si elle porte la signature de Sillon, et passe dessus au prochain démarrage, ou tout de suite avec le bouton en haut.
- **Réglages** : en bas du menu de gauche, ou Ctrl+Maj+T. Mini-lecteur : Ctrl+Maj+M.
- **Bloc de droite, « Titre »** : le morceau, l'artiste, les crédits et la discographie.
- **Menu** : « Importer » lit un lien Spotify, SoundCloud, Deezer, Apple Music ou YouTube (titre, album, playlist publique), retrouve les morceaux sur YouTube Music et les range dans une playlist de ton compte. Aucun son n'est copié. « Ma rotation » montre ce que tu écoutes le plus ; le compteur reste sur ton PC, dans `ecoutes.jsonl`.
- **Playlists** : « Musique » et « YouTube » séparent les titres d'artistes des vidéos (prods, mixes). Clic droit sur une playlist pour la changer de côté.
- **Aide et guide** : Réglages, puis Aide.
- **Bloqueurs de publicité** : uBlock Origin Lite (GPLv3) et AdGuard (GPLv3) sont téléchargés chez leurs auteurs au premier démarrage, et vérifiés. Ils s'allument et s'éteignent dans Réglages, Extensions.
- **Bloc de droite, « Amis »** : envoie ton code ami, ou colle celui de quelqu'un pour lui faire une demande. Tu vois les demandes reçues en haut, à accepter ou refuser. Ensuite chacun voit ce que l'autre écoute. « Écouter avec » suit un ami de morceau en morceau, « Ce morceau » lance seulement le sien. Un groupe réunit plusieurs personnes avec une seule invitation, sans demande. Tout passe chiffré par un relais public gratuit, ntfy.sh, qui ne peut pas lire les titres. « Partager ce que j'écoute » coupe l'envoi.
- **Thème et couleur** : dans Réglages, chacun a sa page. Le thème change la forme, la couleur marche avec tous.
- **Tes thèmes** : « Mes couleurs », copie `Exemple.css`, change les couleurs, puis « Recharger ».
- **Tes scripts** : dossier `scripts`, un fichier `.js` par extension. Relance Sillon, puis active-le. Un script a accès à ta page connectée : n'installe que ce en quoi tu as confiance.
- **Extensions Chrome** : dépose le dossier décompressé (celui qui contient `manifest.json`) dans `extensions-chrome` ou son `.zip`, puis « Charger » (Sillon redémarre au besoin). Prends le format Manifest V3 : l'ancien (V2, comme uBlock Origin classique) est abandonné par Edge. Toutes ne marchent pas dans WebView2, et leurs boutons ne s'affichent pas. Pour les couper toutes, vide ce dossier.
- **Page vide** : au bout de dix secondes Sillon recharge, puis redémarre sans extensions. Le détail est dans `%LOCALAPPDATA%\Sillon\sillon.log`.
- **Désinstaller** : quitte Sillon, supprime ce dossier et `%LOCALAPPDATA%\Sillon`.

Polices : Familjen Grotesk, Instrument Sans, Oxanium et Chakra Petch (licence OFL, dans `source/assets`).
Compiler sous Windows : `cargo build --release` dans `source`.

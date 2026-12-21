# Synchro — versions publiques

Ce dépôt public contient :
- les **installateurs** de l'appli Synchro pour Mac et PC (onglet *Releases*, publiés automatiquement depuis le dépôt privé `Synchro`) ;
- la **version téléphone**, servie par GitHub Pages.

## Version téléphone

Mesure du décalage son / image d'une installation audiovisuelle, directement sur le téléphone.
On filme la mire de synchro (flash rouge + bip 1 kHz à l'image 0 de chaque seconde) et la page indique le retard à régler.

**Ouvrir :** https://xilef69.github.io/Synchro-releases/
**Installer :** Safari › Partager › « Sur l'écran d'accueil » (iPhone), ou Chrome › ⋮ › « Installer l'application » (Android). Fonctionne ensuite hors connexion.

- L'analyse se fait entièrement sur le téléphone : aucune vidéo n'est envoyée.
- Même moteur de calcul que l'appli Synchro pour Mac et PC.
- Vidéos MP4 / MOV (H.264, HEVC) décodées image par image avec WebCodecs ; autres formats lus en temps réel.
- Mise à jour : modifier les fichiers puis changer `VERSION` dans `sw.js`.

mp4box.js (lecture des fichiers MP4/MOV) : © GPAC, licence BSD-3 (voir LICENSE-mp4box.txt).

Développé avec Claude par Félix.D.

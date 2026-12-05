# Nuzlocke DBD

Le défi Nuzlocke adapté à **Dead by Daylight** : tes survivants et tes tueurs ne vivent qu'une fois. Le but est de jouer le plus grand nombre de parties possible avant de perdre tous tes personnages.

L'app tire tes starters, enregistre chaque partie, gère les captures et le cimetière, et garde ton record.

**Jouer :** https://moifay.github.io/nuzlocke-dbd/

**Le défi en live :** [twitch.tv/moifay7up](https://www.twitch.tv/moifay7up). Un follow fait déjà plaisir, et rien ne vaut un chat actif pour faire vivre le stream.

## Règles

### But
- Jouer le plus de parties possible. Toutes comptent, même celle qui termine le défi.
- Départ : 3 survivants et 3 tueurs tirés au hasard parmi ceux que tu possèdes. Tu en gardes 1 de chaque.

### En partie
- Seulement les 3 perks de base du personnage joué.
- Objets, add-ons et offrandes autorisés.
- À chaque partie, tu choisis de jouer Survivant ou Tueur, sauf si tu n'as plus aucun personnage d'un des deux côtés.

### Survivant
- Évasion (porte ou trappe), ou le tueur quitte la partie : tu captures le tueur affronté, s'il n'a jamais été capturé.
- Mort : le survivant est perdu pour toujours.

### Tueur
- Victoire : 4 kills, ou 3 kills + 1 évasion par la trappe. Sinon le tueur meurt. 3 kills + 1 sortie par la porte = défaite.
- 4 kills : capture garantie. 3 kills + trappe : un tirage à 75 %.
- 1 capture maximum par partie, choisie parmi les survivants tués jamais capturés.
- Un survivant remplacé par un bot compte comme ce survivant.

### Déconnexions
- Tu quittes volontairement : ton personnage meurt.
- Bug ou crash : ne saisis pas la partie, elle ne compte pas.

### Fin
- Chaque personnage n'est capturable qu'une seule fois.
- Plus de survivants : tu dois jouer Tueur jusqu'à en capturer un, et inversement.
- Plus aucun personnage : le défi est terminé.

## Sauvegarde

La partie est enregistrée dans le navigateur du joueur, sur son appareil. Rien n'est envoyé sur un serveur.

Elle est perdue si les données du navigateur sont effacées. Le bouton **Exporter ma sauvegarde** télécharge un fichier `.json`. **Importer une sauvegarde** permet de le recharger, ou de continuer sur un autre appareil.

## Fichiers

- `index.html` : toute l'app (HTML, CSS et JavaScript, sans dépendance).
- `img/` : portraits des personnages (`s-` pour les survivants, `k-` pour les tueurs).

## Mention

Fan-projet non officiel, sans lien avec Behaviour Interactive. Dead by Daylight est une marque de Behaviour Interactive Inc. Les portraits des personnages sont la propriété de Behaviour Interactive et de leurs ayants droit respectifs.

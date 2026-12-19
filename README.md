# 🎲 Tableau du MJ

**Un tableau noir pour maître du donjon : fenêtres de personnages déplaçables, PV et CA, actions entre personnages, dés animés et historique complet. Application web installable, qui fonctionne sans connexion.**

Pensé pour mener une partie de jeu de rôle (Donjons et Dragons) sur tablette, téléphone ou ordinateur : on pose les personnages et les monstres sur un grand tableau noir, on les range selon l'initiative, et on suit les points de vie sans papier ni calculs.

> Aucun compte, aucun serveur, aucune publicité. Tout est enregistré sur l'appareil.

---

## ✨ Fonctions

### Le tableau
- **Grand tableau noir** qui s'agrandit avec les fenêtres : on le fait défiler du doigt et on le zoome (de 20 % à 150 %).
- **Plusieurs tableaux** (une salle, un combat, une séance…), chacun avec ses fenêtres, son historique et son fond.
- **Image de fond** choisie dans la galerie de l'appareil, pour chaque tableau.
- **Ranger le combat** : on coche les personnages qui combattent (et on peut ajuster leur jet d'initiative), puis ils se rangent de la plus haute initiative à la plus basse, sans superposition. Les personnages à 0 PV ne sont pas rangés, et les autres fenêtres ne bougent pas.
- **Copier des personnages vers un autre tableau** : on coche les personnages, on choisit le tableau d'arrivée (ou un nouveau), le nombre d'exemplaires (« Gobelin 1 », « Gobelin 2 »…) et si leurs PV sont remis au maximum. Les originaux restent en place.
- **Tout voir** : dézoome pour afficher toutes les fenêtres d'un coup.

### Les fenêtres
- **Personnage** : nom, couleur du pseudo (10 au choix), PV maximum, CA, jet d'initiative, joueur ou monstre, participation au combat. Déplaçable en tirant son bandeau.
- **Compteurs de PV et d'initiative** avec les boutons **−** et **+** (un appui long compte pour 5). La CA est affichée dans le bandeau ; elle se modifie par la fiche (✏️) ou par une action (bonus ou malus de CA).
- **Compteur de PV détachable** : il devient un petit jeton à poser où l'on veut.
- **Texte** : une note déplaçable et redimensionnable (titre + contenu).
- **Dés** : une fenêtre déplaçable qui ne bloque jamais le tableau. d4, d6, d8, d10, d12 et d20, de 1 à 20 dés, bonus ou malus, choix de qui lance. Le dé tourne et rebondit avant de s'arrêter ; réussite et échec critiques signalés sur un d20.

### Les actions entre personnages
Touchez **⚔️ Action sur…** sur le personnage qui agit, puis touchez la cible (ou lui-même) :
- 🗡️ **Dégâts**, 💚 **Soin**, 🛡️ **Bonus de CA**, 🔻 **Malus de CA**, avec le montant et le nom de l'action (« épée longue », « boule de feu »…).
- Une **flèche étiquetée** relie les deux fenêtres (« −5 PV »).
- Les PV restent entre 0 et le maximum ; à 0, le personnage est marqué **À TERRE**.
- **↶ Annuler** défait le dernier changement de PV ou de CA.

### L'historique
Chaque changement est noté avec l'heure et les valeurs avant et après :
`Aria → Gobelin [arc court] : -5 PV (7 → 2)`
Les dégâts, soins, jets de dés et modifications de fiche sont en couleur. L'historique peut être partagé ou vidé.

### Application installable
- S'installe sur l'écran d'accueil comme une vraie application (PWA).
- **Fonctionne sans connexion** après la première ouverture.
- **Sauvegarde automatique** à chaque modification, avec export et import dans un fichier.

---

## 🚀 Utiliser l'application

Ouvrez l'adresse du site :

**https://TON-NOM.github.io/tableau-mj/**

*(remplacez `TON-NOM` par votre nom d'utilisateur GitHub)*

### Installer sur l'écran d'accueil
| Appareil | Comment faire |
|---|---|
| **iPad / iPhone** | Ouvrir l'adresse dans **Safari**, toucher **Partager**, puis **Sur l'écran d'accueil** |
| **Android** | Bouton **📲 Installer** de l'appli, ou menu ⋮ puis **Installer l'application** |
| **Ordinateur** | Icône d'installation dans la barre d'adresse de Chrome ou Edge |

---

## 🧭 Prise en main rapide

| Bouton | Ce qu'il fait |
|---|---|
| 📚 **Tableaux** | Créer, renommer, supprimer, changer de tableau. Exporter et importer les sauvegardes |
| 🧙 **＋ Personnage** | Ajouter un personnage joueur ou un monstre |
| 📝 **＋ Texte** | Ajouter une note |
| 🎲 **Dés** | Ouvrir la fenêtre de dés |
| 🖼️ **Fond** | Choisir ou retirer l'image de fond |
| 🗂️ **Ranger** | Choisir les combattants, puis les ranger par initiative |
| 📋 **Copier** | Copier des personnages vers un autre tableau |
| ↶ **Annuler** | Annuler le dernier changement de PV ou de CA |
| 🧹 **Flèches** | Effacer les flèches entre les fenêtres |
| 📜 **Historique** | Afficher ou masquer l'historique |

**Gestes** : glisser sur le fond pour faire défiler · pincer à deux doigts pour zoomer (ou Ctrl + molette sur ordinateur) · tirer le **bandeau** d'une fenêtre pour la déplacer.

---

## 💾 Vos données

- Les tableaux sont enregistrés **dans le navigateur de l'appareil** : ils ne sont ni envoyés sur internet ni partagés entre vos appareils.
- Pour les **sauvegarder** ou les **passer à un autre appareil** : 📚 Tableaux, puis **💾 Exporter** (crée un fichier) et **📂 Importer** sur l'autre appareil.
- Effacer les données du navigateur efface aussi les tableaux : pensez à exporter de temps en temps.
- Sur iPad et iPhone, **installer l'appli sur l'écran d'accueil** est le meilleur moyen de garder les données.

---

## 🛠️ Mettre en ligne sa propre copie (GitHub Pages)

1. Créer un compte gratuit sur [github.com](https://github.com).
2. **New repository** : nom `tableau-mj`, **Public**, puis **Create repository**.
3. **Add file**, puis **Upload files** : glisser tous les fichiers de ce dossier, puis **Commit changes**.
4. **Settings**, puis **Pages** : *Source* = **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
5. Après 1 à 10 minutes, le site est disponible à l'adresse `https://TON-NOM.github.io/tableau-mj/`.

**Mettre à jour** : renvoyer les fichiers modifiés avec **Add file → Upload files → Commit changes**, puis ouvrir l'application deux fois.

---

## 📁 Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète (page, styles et code) |
| `manifest.webmanifest` | Nom, couleurs et icônes pour l'installation |
| `sw.js` | Fonctionnement sans connexion |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Icônes de l'application |

Technique : HTML, CSS et JavaScript simples, **sans bibliothèque ni outil de compilation**. L'application ne contacte aucun serveur, hormis pour charger ses propres fichiers.

---

## ⚠️ Limites connues

- Les tableaux ne se synchronisent pas entre appareils : chacun a les siens.
- Une seule fenêtre de dés par tableau.
- Une image de fond est réduite à 1600 pixels au plus sur son côté le plus long, pour rester légère.
- Testée dans un navigateur de bureau et en simulation tactile ; un essai sur votre appareil reste conseillé.

---

*Fait pour les maîtres du donjon. Bonnes parties ! 🐉*

---
title: "Figma : l'auto layout et les raccourcis qui font gagner des heures"
description: Hug, fill, fixed, gap, padding et les raccourcis clavier à connaître pour maquetter plus vite et plus proprement dans Figma en BUT MMI.
date: 2026-12-16
category: Logiciels
readtime: 6 min
tldr: Mets de l'auto layout (Maj+A) sur tout ce qui contient du texte ou se répète, règle chaque élément en hug, fill ou fixed, et transforme en composant (Ctrl+Alt+K) tout ce que tu utilises deux fois. Avec une dizaine de raccourcis en plus, tu modifies une maquette entière en quelques minutes au lieu de tout redécaler à la main.
---

En première année, on fait tous pareil dans Figma : un rectangle, un texte posé dessus, on aligne à l'œil, et on recommence pour chaque bouton. Ça marche jusqu'au jour où le prof demande de changer un libellé ou d'ajouter une ligne dans un menu. Là, il faut tout redécaler à la main.

La solution, c'est l'auto layout. Une fois que tu l'as compris, tu ne reviens plus en arrière. Voici ce qu'il faut savoir, plus les raccourcis qui servent vraiment.

*Les raccourcis sont donnés pour Windows. Sur Mac, remplace Ctrl par Cmd et Alt par Option.*

## L'auto layout, c'est quoi

Un frame en auto layout range ses éléments tout seul, les uns après les autres, avec un espacement et des marges intérieures que tu définis. Si tu allonges un texte, le bouton s'élargit. Si tu ajoutes une carte dans une liste, les suivantes se décalent.

Si tu fais du CSS, c'est exactement l'idée de flexbox : une direction, un `gap`, un `padding`, un alignement. D'ailleurs les options d'espacement automatique de Figma (Between, Evenly, Around) correspondent à `space-between`, `space-evenly` et `space-around`. Bonus : quand tu passeras la maquette en intégration, ta structure sera déjà pensée comme du code.

Pour l'activer : sélectionne un ou plusieurs éléments et fais **Maj+A**. Pour l'enlever : **Alt+Maj+A**.

## Les trois réglages à comprendre

### La direction

Vertical (les éléments s'empilent), horizontal (ils se mettent en ligne), et l'option **Wrap**, qui fait passer à la ligne quand il n'y a plus de place. Le wrap est parfait pour une grille de tags ou une galerie de cartes.

### Le gap et le padding

- **Gap** : l'espace entre les éléments. Tu peux mettre une valeur fixe ou « Auto » pour répartir l'espace. La touche **X**, quand tu es dans les réglages d'auto layout, bascule entre les deux.
- **Padding** : l'espace entre le bord du frame et son contenu. Tu peux taper `8, 16, 8, 16` pour haut, droite, bas, gauche, comme en CSS.

Prends l'habitude d'utiliser une échelle fixe (4, 8, 12, 16, 24, 32…). Ta maquette paraîtra tout de suite plus propre, et c'est le genre de détail qu'un jury remarque.

### Hug, fill, fixed

C'est le point qui bloque le plus de monde. Chaque élément a une largeur et une hauteur réglées sur l'un de ces trois modes :

- **Hug contents** : l'élément fait la taille de ce qu'il contient. C'est ce que tu veux pour un bouton : le texte grandit, le bouton suit.
- **Fill container** : l'élément prend toute la place disponible dans son parent. C'est ce que tu veux pour un champ de formulaire ou une carte qui doit occuper toute la largeur d'une colonne.
- **Fixed** : taille fixe, quoi qu'il arrive. Utile pour une icône ou un avatar.

Quand un truc ne se comporte pas comme prévu, neuf fois sur dix c'est un parent en fixed qui devrait être en hug, ou un enfant en hug qui devrait être en fill. Vérifie ça avant de tout casser.

## Un exemple concret : la carte de projet

Pour un portfolio ou une page de SAE, la carte de projet revient partout. Voici comment la construire proprement :

1. Une image, un titre, une ligne de description, un bouton « Voir le projet ».
2. Sélectionne le titre et la description, **Maj+A** : tu as un bloc texte vertical, gap de 8.
3. Sélectionne l'image, ce bloc texte et le bouton, **Maj+A** à nouveau : la carte entière est en auto layout vertical, gap de 16, padding de 16.
4. Mets la carte en largeur fixe, l'image et le bloc texte en **fill**, le bouton en **hug**.
5. **Ctrl+Alt+K** pour en faire un composant.

Maintenant, duplique-la avec **Ctrl+D**, change les textes, et regarde : la hauteur s'adapte toute seule. Si tu modifies le composant principal (le radius, la couleur du bouton), toutes les copies suivent. Si une copie doit vraiment devenir différente, **Ctrl+Alt+B** la détache, mais fais-le le moins possible, sinon tu perds tout l'intérêt.

## Les raccourcis qui servent tous les jours

Inutile d'apprendre la liste complète. Ceux-là suffisent pour aller deux fois plus vite.

**Créer**
- **F** : frame
- **R** : rectangle
- **T** : texte
- **P** : plume

**Organiser**
- **Maj+A** : ajouter l'auto layout
- **Ctrl+Alt+G** : mettre la sélection dans un frame (mieux qu'un groupe pour une mise en page)
- **Ctrl+G** : grouper
- **Ctrl+R** : renommer le calque sélectionné. Nomme tes calques, surtout si quelqu'un d'autre reprend ton fichier en SAE.

**Gagner du temps**
- **Ctrl+K** : ouvrir le menu Actions, une barre de recherche pour toutes les commandes et tes composants. Si tu ne sais plus où est une option, tape son nom.
- **Ctrl+Alt+C** puis **Ctrl+Alt+V** : copier les propriétés d'un élément (couleur, effets, contour) et les coller sur un autre.
- **Ctrl+Maj+R** : coller pour remplacer. Copie une nouvelle icône, sélectionne l'ancienne, et elle prend sa place au même endroit.
- **Alt** maintenu en survolant un élément : affiche la distance avec l'élément sélectionné. Parfait pour vérifier un espacement sans règle.

**Naviguer**
- **Maj+1** : tout afficher
- **Maj+2** : zoomer sur la sélection
- **Ctrl+\\** : masquer l'interface pour voir ta maquette en plein écran, pratique avant de faire une capture pour un dossier.

## Les erreurs classiques

- **Mettre l'auto layout à la fin.** Il faut le poser au fur et à mesure, petit bloc par petit bloc. Le rajouter sur une page déjà montée à la main, c'est souvent plus long que de refaire.
- **Tout imbriquer dans un seul frame.** Un bon découpage, c'est des petits blocs (bouton, carte, en-tête) imbriqués dans des plus grands. Un seul niveau avec quarante éléments, c'est ingérable.
- **Des valeurs au hasard.** Un gap de 13 ici, 17 là : ça se voit. Reste sur ton échelle.
- **Oublier de nommer.** « Frame 482 » ne dit rien à personne, et surtout pas à toi dans deux semaines.

## Pour t'entraîner

Reprends une page que tu as déjà maquettée et refais juste le header et une carte en auto layout. Change ensuite tous les textes en plus long ou plus court. Si rien ne déborde et que tout reste aligné, tu as compris. À partir de là, construis tes prochaines maquettes de SAE comme ça dès le départ : tu gagneras du temps au moment des retours, et ton intégration HTML/CSS sera beaucoup plus simple.

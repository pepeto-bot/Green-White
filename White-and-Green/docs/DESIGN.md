# Design System — White & Green

## Product Context
- **Quoi** : site vitrine de White & Green, marque qui transforme les tenues de ski réformées des moniteurs ESF en vêtements et accessoires de golf premium, en séries limitées.
- **Pour qui** : clubs de golf, associations sportives, entreprises et organisateurs de tournois (B2B d'abord), zone pilote PACA ; jury et partenaires du projet SAÉ Création E25.
- **Espace** : vêtement et accessoires de golf premium, upcycling textile.
- **Type** : marketing / vitrine (les actions commerciales mènent à une page « Actuellement indisponible »).
- **Memorable thing** : un club-house feutré — le luxe discret d'un vieux club : marine profond, blanc brodé, grands silences, rien de criard. On sent la maison établie, pas la start-up.

## Aesthetic Direction
- **Direction** : Luxury/Refined, version claire (beige, depuis le 2026-12-03)
- **Décoration** : intentionnelle — filets fins couleur laiton, étiquette cousue (pointillés) comme motif récurrent, aucun autre ornement
- **Mood** : calme, assuré, patrimonial ; les photos marine et l'image paysage portent l'émotion, l'interface se fait discrète.
- **Références** : codes des maisons de luxe et du golf patrimonial (pas de recherche web)

## Typography
- **Display/Hero** : Instrument Serif — serif à fort contraste, proche du logo brodé ; l'italique porte « green. » et l'esperluette du monogramme W&G
- **Body** : Instrument Sans — même famille que le display, lisible et sobre, jamais décorative
- **Data/Tables** : IBM Plex Mono (tabular-nums) — étiquettes de lot, sources, tableau des concurrents
- **Code** : IBM Plex Mono
- **Loading** : `https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=Instrument+Sans:wght@400;500;600&family=Instrument+Serif:ital@0;1&display=swap`
- **Scale** : 11 (kicker, capitales espacées .32em) / 13 / 15 / 17 (texte) / 20 / 28 / 40 / 56 / 68 / 96 px
- **Règles** : titres en Instrument Serif 400, jamais en gras ; labels en capitales Instrument Sans 500 avec interlettrage .16 à .32em

## Color
- **Approche** : balanced — beige en couleur principale, bleu marine en couleur secondaire, laiton en accent rare
- **Primary** : `#E6DCCB` Sable — fond principal ; `#F3EEE5` Ivoire pour les pages catalogue (collection, engagements) ; `#FAF7F1` Papier pour les étiquettes cousues
- **Secondary** : `#142140` Marine — texte, boutons principaux, et bandeaux d'alternance (circuit, chiffres de l'accueil, pages Marché et Équipe, pied de page) avec texte ivoire
- **Texte sur beige** : `#0E1A33` Encre marine ; `#4A5468` Encre douce pour le texte secondaire et les sources (≥ 4,5:1)
- **Texte sur marine** : `#EEEAE1` Ivoire ; `#C3C8D2` pour le texte secondaire
- **Accent** : Laiton — `#6A5328` pour le texte sur beige (kickers, italiques, chiffres), `#A88A55` pour les filets, `#D4BC8A` clair sur marine, sur photo et sur feutre ; jamais sur un bouton
- **Vert** : `#1E3A2B` Feutre — le seul vert franc, réservé au devis (bandeau d'accueil et page devis), texte ivoire
- **Boutons** : principal marine sur beige ; clair (papier) sur photo, sur marine et sur feutre
- **Voiles sur photo** : `#0B1324` Nuit (dégradés de l'accueil et des cartes)
- **Semantic** : success `#6E9C78`, warning `#C9A25A`, error `#C0605A`, info `#7D95BF`
- **Dark mode** : look unique assumé (clair), indépendant du thème du lecteur

## Spacing
- **Base** : 8px
- **Densité** : spacieuse — l'espace vide fait le luxe
- **Scale** : 2xs(2) xs(4) sm(8) md(16) lg(24) xl(32) 2xl(48) 3xl(64) 4xl(96) 5xl(128) 6xl(160)
- **Sections** : 96 à 160px de padding vertical selon la largeur

## Layout
- **Approche** : creative-editorial, sans blocs (référence : page Porsche Taycan Turbo GT) — pas de cartes encadrées ni de grilles de boîtes ; l'espace et les filets fins séparent les contenus
- **Structure** : site en pages routées par `#` (accueil, concept, collection, clubs, marche, engagements, equipe, devis, indisponible), toutes accessibles depuis le menu du haut ; chaque page se termine par un lien « Page suivante »
- **Accueil** : synthétique — image paysage W&G plein écran, puis un aperçu court par partie (phrase-manifeste, galerie horizontale, image en chevauchement, trois chiffres, étiquette posée sur une photo, bandeau devis), chacun avec un lien vers sa page
- **Motifs** : images qui débordent jusqu'au bord de l'écran ; image qui chevauche la section du dessus ; texte posé sur les photos (dégradé en bas) ; galerie horizontale à défilement aimanté, carte suivante visible ; grands chiffres flottants à côté d'une image fixe au défilement ; rangées produit alternées image/texte ; grande phrase seule centrée
- **Grid** : 12 colonnes desktop (≥ 1200px), 2 colonnes tablette, 1 colonne mobile (< 900px pour les compositions en chevauchement) ; `--edge` aligne les éléments débordants sur la marge du contenu
- **Max content width** : 1320px, texte courant ≤ 38em
- **Accueil mobile** : image en cadre adapté (le logo W&G reste entier), slogan et bouton en dessous sur fond nuit
- **Border radius** : sm:0px, md:0px, lg:2px (cartes étiquettes), full:9999px (pastilles d'état uniquement) — coupe de tailleur, pas d'arrondis

## Motion
- **Approche** : intentionnelle
- **Moments** : zoom arrière lent de l'image d'accueil au chargement (1,06 → 1 sur 2,4 s) ; menu transparent en haut de l'accueil, nuit ailleurs ; légère montée des pages au changement (opacité jamais sous 0,55) ; zoom léger des photos au survol ; défilement doux de la galerie
- **Easing** : enter(ease-out) exit(ease-in) move(cubic-bezier(.2,.7,.2,1))
- **Duration** : micro(50-100ms) court(150-250ms) moyen(250-400ms) long(800-2400ms, image d'accueil uniquement)
- **Accessibilité** : tout est coupé sous `prefers-reduced-motion`

## Decisions Log
| Date | Décision | Rationale |
|------|----------|-----------|
| 2026-11-26 | Création initiale | /design — refonte premium du site vitrine White & Green, ressenti « club-house feutré » |
| 2026-11-26 | Image paysage W&G en arrière-plan plein écran de l'accueil | Demande explicite ; le logo de l'image reste la seule signature, aucun texte posé dessus |
| 2026-11-26 | Laiton comme accent, presque pas de vert | Distinction face aux sites « éco » et cohérence avec la ligne anti-greenwashing |
| 2026-11-26 | Composition sans blocs inspirée de la page Porsche Taycan Turbo GT | Demande de Yanis : texte et images moins « en blocs » ; angles droits conservés (coupe de tailleur) |
| 2026-11-26 | Site découpé en pages cliquables depuis le menu, accueil synthétique | Demande de Yanis : plus de sections dans le menu du haut, accueil plus court |
| 2026-12-03 | Bleu nuit et marine remplacés par du beige (sable, lin, ivoire), texte brun très foncé | Demande de Yanis : « changer le bleu du site par du beige » ; laiton assombri pour rester lisible sur fond clair |
| 2026-12-03 | Combo beige principal + bleu marine secondaire | Demande de Yanis ; le marine revient pour le texte, les boutons, les bandeaux d'alternance et le pied de page, le beige reste dominant |

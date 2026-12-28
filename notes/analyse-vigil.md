# Étude de Vigil (Jiro) et ce que Battant en a repris

> Note interne retirée le 28/12/2026 du dossier publié (`exemple/battant/analyse-vigil.md`) et archivée ici, hors publication. Texte intégral d'origine ci-dessous.

Modèle étudié : **Vigil — smartwatch landing page** (catégorie e-commerce), bibliothèque de prompts Jiro.
- Page du modèle : https://jiro.build/templates/e-commerce/smartwatch-landing-page-vigil
- Aperçu public gratuit : https://jiro.build/preview/template/e-commerce/smartwatch-landing-page-vigil

Rien n'a été acheté ni copié : ni image, ni code, ni composant, ni texte. L'étude a porté sur l'aperçu public
(captures au défilement à 1440 px, relevé du DOM et des styles calculés). Battant est une marque fictive,
ses textes, sa montre et ses chiffres sont inventés.

## Méthode suivie

Le fichier `.claude/skills/studio-cinema-animation/SKILL.md` n'était pas présent dans le dépôt au moment de
cette passe ; la méthode demandée a donc été appliquée telle qu'énoncée :

1. **Phrase d'action** par moment clé (ce que le visiteur doit ressentir, en une phrase).
2. **Plan écrit avant l'image** : croquis de chaque état (position de la montre, de la lumière, du texte).
3. **Principes du mouvement** : anticipation, décalage (stagger), suivi et chevauchement, accélération et
   décélération, mouvement secondaire, continuité (aucun échange d'image).
4. **Point lumineux unique** : la ligne de lumière cyan en haut du verre ; tout le reste s'efface devant elle.
5. **Relecture image par image** : captures à plusieurs instants (voir plus bas) et comparaison pixel par pixel.

## Ce que fait l'aperçu Vigil, relevé au fil du défilement

| Étape (1440 × 900) | Ce qui se voit | Ce qui bouge / durées relevées |
|---|---|---|
| 0 – haut de page | Montre noire photographiée, très grande, sur fond noir profond ; titre condensé majuscule (Oswald) ; navigation fine ; trois cartes-jauges en verre dépoli autour du produit (Charge 81, Sommeil 14.0, Récupération 83). | Les cartes flottent ; le compteur de pas (14 820 → 14 844 → 15 656) monte pendant la descente ; les barres de pas se remplissent segment par segment (11 segments, 300 ms de transition de couleur). |
| 0 → 1 400 px (produit collé) | La montre reste au centre (bloc `position: sticky` sur 100vh) pendant que le texte défile par-dessus. | Le texte et le produit sont pilotés par le défilement : les blocs entrent puis ressortent en continu (`translateY(58vh)` → position → `84vh`), l'opacité suit. Les titres sont découpés **mot par mot** : chaque mot sort d'un masque `overflow:hidden` en glissant de `translateY(112%)` à `0`. Les paragraphes montent de 18 px en fondu. |
| Transition 1 400 → 2 800 px | Le fond passe du noir au gris clair ; la montre devient blanche (Glacier) ; le texte passe en encre foncée. | Changement continu porté par le défilement, pas un basculement : la couleur du fond et l'éclairage du produit suivent la même course. |
| 2 800 → 3 500 px | Bande « Sealed for the deep end » : fond bleu nuit, gros titres empilés, liste de chiffres (100 m, 9 jours, 38 g). | Apparitions sobres, décalées ; la montre blanche reste le point lumineux. |
| Section application | Téléphone noir avec cartes en verre : score 86/100, deux mini-cartes, courbe de nuit en barres. | Les barres et les jauges s'animent à l'entrée dans l'écran ; les chiffres montent. |
| Finitions (fond clair #eceef0) | Quatre cartes produit (Graphite, Glacier, Ion Blue, Fjord Teal), chacune avec sa montre et sa légende, prix `$349` et « 12 months of Vigil Coach included ». | Survol des cartes : la montre se soulève ; bordure plus foncée ; la carte choisie prend un cadre en trait plein. |
| Fin | « Recovery, read nightly. Sleep on it. » sur fond noir, avec une carte de nuit en barres horizontales. | Les barres se remplissent de gauche à droite, décalées. |
| Détails transverses | Grille de filets fins (1 px, blanc à 8 %), accent cyan unique, bandeaux défilants (ticker), reflet qui balaie les boutons (`bannerSheen` : `translate(-140%) → translate(240%)`, `skew(-18deg)`), courbes d'accélération franches (`cubic-bezier(.16,1,.3,1)`), boucle de défilement continu `translateX(-50%)`. | Les durées des micro-interactions tournent autour de 200–300 ms ; les entrées de section sont plus longues (0,6 à 0,9 s) avec sortie rapide. |

## Ce que Battant a repris (et comment)

| Trait de Vigil | Reprise dans Battant |
|---|---|
| Titres condensés géants (Oswald) + texte Inter | Identique dans l'esprit : Oswald 400/500 pour les titres, Inter pour le texte, Lexend pour le logotype. |
| Noir profond, grille de filets, accent cyan unique | Palette `#050608`, filets `rgba(255,255,255,.08)`, une seule couleur d'accent (la ligne de lumière). |
| Produit collé piloté au défilement | Section « récit » de 320vh : la montre reste à l'écran, se rapproche, pivote, grandit puis repart. |
| Fond sombre → clair au fil du défilement | Interpolation continue de la couleur de fond (RGB) sur la course 0,44 → 0,60. En même temps, **la même montre** glisse de la finition choisie vers Glacier, et son cadran s'éteint. |
| Mots de titre qui sortent d'un masque | Chaque titre est découpé en `.mot` masqués (`overflow:hidden`, `translateY(116%) → 0`) avec un décalage de 42 ms par mot. |
| Cartes-jauges en verre flottantes | Trois cartes (Charge 64, Sommeil 87, Récupération 92) qui flottent en boucle (5,8 s / 7,1 s / 6,4 s, phases décalées) et suivent le pointeur en parallaxe (profondeurs 20 / 28 / 16 px). Leurs graduations s'allument une à une et le chiffre monte. |
| Barres qui se remplissent | Courbe de nuit de la carte « Dormez dessus » : `scaleX(0) → 1` en 1 s, décalage 130 ms par ligne. Barres de l'écran téléphone : respiration lente en boucle, décalées. |
| Ticker défilant | Bandeau « Battant One · 9 jours d'autonomie · 100 mètres · 38 grammes · 42 mm · 4 capteurs · 349 € », boucle linéaire de 34 s, pause au survol, mots alternés pleins / contour. |
| Reflet qui balaie les boutons | `::after` incliné à -18°, animation de 0,7 s au survol des boutons pleins. |
| Cartes de finitions sur fond clair | Quatre cartes sur `#eceef0`, montre dessinée pour chaque finition, soulèvement au survol, cadre plein sur la carte choisie. |
| Courbes et durées | `--ease: cubic-bezier(.16,1,.3,1)` partout pour les entrées ; sortie `cubic-bezier(.7,0,.84,0)` ; micro-interactions 200–300 ms ; entrées 0,6–0,9 s ; aucune transition linéaire hors défilements continus (ticker). |

## Ce que Battant ne reprend pas

- Aucune photo, aucun rendu 3D importé, aucun texte, aucun chiffre, aucune marque de Vigil.
- Pas de prix `$349` ni de mention « Vigil Coach » : Battant One est vendu 349 €, coach Battant inclus (univers fictif).
- Les personnes, l'application « Morning, Maya », les noms de finitions (Ion Blue, Fjord Teal) sont remplacés
  (Graphite, Glacier, Azur, Titane).

## Ce que Battant ajoute : une vraie montre animée en continu

Vigil montre un produit photographié (une image par état). Battant dessine sa montre image par image dans un
`<canvas>` 2D (fichier `battant-montre.js`, environ 60 images par seconde) :

- **Phrase d'action** : « la lumière se pose sur une montre qui vit ».
- **Aiguilles** : heure et minute à l'heure réelle ; trotteuse cyan qui balaie en continu (millisecondes).
- **Lumière** : son angle tourne lentement (±0,34 rad sur ~16 s) et suit le pointeur ; le biseau du boîtier,
  l'ombre des aiguilles, l'ombre au sol et le point lumineux du chant glissent tous avec elle.
- **Reflets** : deux bandes de lumière balaient le verre en boucle de 6,4 s (accélération/décélération) ;
  un reflet fixe reste en haut à gauche.
- **Cadran** : allumage progressif à l'arrivée (1,35 s, sortie rapide), anneau de préparation qui se remplit,
  60 index, aiguilles en acier brossé, nom « BATTANT » discret ; la ligne de lumière respire (1,55 rad/s).
- **Finitions** : le changement interpole en 720 ms toutes les couleurs (boîtier, bracelet, lumière, accent)
  et déclenche un éclair de lumière qui balaie le boîtier et le verre. Même montre, transition continue.
- **Récit** : au défilement, la finition glisse vers Glacier (interpolation continue, pas de minuterie),
  le cadran s'éteint (mode veille : il ne reste que la ligne de lumière) et l'anneau se remplit.
- **Scènes 3D** : chaque montre principale tourne en boucle lente (rotateY ±5°, rotateX ±2,4°, flottement ±7 px)
  et s'incline vers le pointeur ; le tout en `transform` CSS 3D sur le canvas.
- **Performance** : rendu suspendu hors écran (IntersectionObserver), résolution plafonnée à 2×, les
  vignettes des cartes de finitions sont dessinées une seule fois.
- **Mouvement réduit** : image fixe (heure figée à 10:09:38), aucune boucle.

## Vérifications

Captures de la montre à plusieurs instants (écart de pixels moyen entre deux images) et captures complètes :
voir le rapport de la passe. Contrôles en ligne à 1440 × 900 et 390 × 844 : 0 erreur console, 0 débordement.

# Étude de Vigil (Jiro) et ce que Battant en a repris

> Note interne déplacée le 28/12/2026 depuis `exemple/battant/analyse-vigil.md` (retiré du site publié).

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
- Les personnes, l'application « Morning, Maya », les noms de finitions (Ion Blue, Fjord Teal) sont remplacés (Graphite, Glacier, Azur, Titane).

## Ce que Battant ajoute : une vraie montre animée en continu

Vigil montre un produit photographié (une image par état). Battant dessine sa montre image par image dans un `<canvas>` 2D (fichier `battant-montre.js`, environ 60 images par seconde) :

- **Phrase d'action** : « la lumière se pose sur une montre qui vit ».
- **Aiguilles** : heure et minute à l'heure réelle ; trotteuse cyan qui balaie en continu (millisecondes).
- **Lumière** : son angle tourne lentement (±0,34 rad sur ~16 s) et suit le pointeur ; le biseau du boîtier, l'ombre des aiguilles, l'ombre au sol et le point lumineux du chant glissent tous avec elle.
- **Reflets** : deux bandes de lumière balaient le verre en boucle de 6,4 s (accélération/décélération) ; un reflet fixe reste en haut à gauche.
- **Cadran** : allumage progressif à l'arrivée (1,35 s, sortie rapide), anneau de préparation qui se remplit, 60 index, aiguilles en acier brossé, nom « BATTANT » discret ; la ligne de lumière respire (1,55 rad/s).
- **Finitions** : le changement interpole en 720 ms toutes les couleurs (boîtier, bracelet, lumière, accent) et déclenche un éclair de lumière qui balaie le boîtier et le verre. Même montre, transition continue.
- **Récit** : au défilement, la finition glisse vers Glacier (interpolation continue, pas de minuterie), le cadran s'éteint (mode veille : il ne reste que la ligne de lumière) et l'anneau se remplit.
- **Scènes 3D** : chaque montre principale tourne en boucle lente (rotateY ±5°, rotateX ±2,4°, flottement ±7 px) et s'incline vers le pointeur ; le tout en `transform` CSS 3D sur le canvas.
- **Performance** : rendu suspendu hors écran (IntersectionObserver), résolution plafonnée à 2×, les vignettes des cartes de finitions sont dessinées une seule fois.
- **Mouvement réduit** : image fixe (heure figée à 10:09:38), aucune boucle.

## Vérifications

Captures de la montre à plusieurs instants (écart de pixels moyen entre deux images) et captures complètes : voir le rapport de la passe. Contrôles en ligne à 1440 × 900 et 390 × 844 : 0 erreur console, 0 débordement.

---
Texte intégral d'origine (version publiée jusqu'au 28/12/2026, détail de l'aperçu Vigil inclus) : copie de travail `work/new3c6/exemple_battant_analyse-vigil.md` et `work/mirror/meldo/exemple/battant/analyse-vigil.md`.

# Sécurité des sites — rapport du 28 décembre 2026

Ce rapport est écrit pour être lu sans connaissance technique.
Il dit ce qui a été vérifié, ce qui a été corrigé, ce qui reste à faire, et les bons réflexes pour les prochains sites.

## 1. Sites vérifiés

- **Meldo.** : https://meldo-studio.pages.dev (accueil, offre, à propos, contact, mentions légales, 6 pages d'exemples avec leurs sous-pages) — hébergé sur Cloudflare Pages.
- **Betty Chupin** : https://betty-chupin-meldo.freebuff.site (+ page /legal) — publié sur Freebuff Sites.
- **La ville** : https://la-ville-u8qdl4.freebuff.site et https://la-ville.pages.dev — sur Freebuff Sites et sur Cloudflare Pages.
- Les fichiers de chaque site en ligne, leurs scripts, leurs liens et leurs données publiques (data.json de La ville).
- Pour mémoire : les autres sites de pôles (valmelie, tramea, egalane, declarane, etc.) tournent sur la même plateforme Cloudflare Pages et ont le même manque d'en-têtes (voir § 5).

## 2. Ce qui va bien (vérifié)

- **Aucun secret ni clé privée** trouvé dans le code en ligne des trois sites. La clé Web3Forms est publique par nature, ce n'est pas un secret.
- **Aucun formulaire n'existe encore** sur les trois sites (celui de Meldo est en cours dans un autre chat). Il n'y a donc rien à pirater côté formulaire pour l'instant.
- **Liens externes** : tous les liens qui ouvrent un nouvel onglet ont `rel="noopener"` (Meldo, Betty, La ville).
- **Pas de page d'administration ni de fichier de brouillon** trouvé sur Betty et sur Meldo (à une exception près, voir § 3).
- **Pas de contenu injecté depuis l'adresse (paramètre d'URL)** : La ville ne lit que `#poles`, `#offres` et `#tarifs` dans l'adresse, et réécrit tout le texte affiché avant de l'insérer. Betty et Meldo n'utilisent pas l'adresse pour afficher du contenu.
- **Mentions légales** présentes sur Meldo et Betty, et adaptées (éditeur, hébergeur, données personnelles).
- **La clé Web3Forms** n'apparaîtra dans aucun fichier de configuration serveur : elle reste dans la page, c'est normal.

## 3. Problèmes trouvés

| # | Constat | Où | Gravité |
|---|---------|-----|---------|
| 1 | **Aucune protection des en-têtes HTTP** : pas de Content-Security-Policy (règle ce que la page a le droit de charger), pas de HSTS (force le HTTPS), pas de X-Frame-Options (empêche d'afficher le site dans une fausse fenêtre), pas de Permissions-Policy. | Meldo, La ville (Cloudflare Pages), Betty et La ville (Freebuff Sites) | Moyenne |
| 2 | Le fichier `_headers` actuel de Meldo **n'est pas appliqué** : il ne contient que des règles de cache, et il a été envoyé seulement dans la liste des fichiers (manifeste). Cloudflare ignore un `_headers` envoyé ainsi : il faut l'envoyer comme fichier à part (c'est ce que fait `wrangler pages deploy` ou le glisser-déposer). | Meldo (Cloudflare Pages) | Moyenne |
| 3 | **Une note interne est en ligne** : `https://meldo-studio.pages.dev/exemple/battant/analyse-vigil.md`. Elle décrit la méthode de travail et cite des outils internes. Elle n'est pas liée depuis les pages, mais elle est lisible par tout le monde. | Meldo | Faible |
| 4 | Les fichiers `_headers` et `_redirects` de Meldo sont eux aussi lisibles en ligne (`/_headers`, `/_redirects`). Ce ne sont pas des secrets, mais c'est inutile. | Meldo | Faible |
| 5 | **Le fichier `data.json` de La ville est public** et contient des données qui ne devraient pas l'être : le journal interne (125 entrées), les agents, le bilan commercial (558 mails envoyés, 0 vente), la liste des répondants avec des noms et des adresses e-mail de prospects, dont des personnes qui ont demandé qu'on arrête de les contacter. | La ville | **Élevée** (données personnelles) |
| 6 | Le service « la-ville-live » (qui met à jour les positions de l'équipe) répond avec `Access-Control-Allow-Origin: *` et annonce accepter `GET, POST, OPTIONS`. Il faut vérifier qu'une écriture (POST) exige bien un mot de passe ou un jeton. Non testé ici pour ne pas modifier de données. | La ville (Cloudflare Worker) | À vérifier |
| 7 | **Freebuff Sites n'envoie aucun en-tête de sécurité** (ni CSP, ni HSTS, ni X-Frame-Options, ni Permissions-Policy) et ne permet pas d'ajouter un fichier `_headers`. Ce n'est pas réglable côté site : il faudrait que la plateforme propose l'option, ou héberger le site sur Cloudflare Pages. | Betty Chupin, La ville (version Freebuff Sites) | Moyenne, non corrigeable ici |
| 8 | Les autres sites de pôles sur `*.pages.dev` n'ont pas non plus ces en-têtes (même plateforme, même défaut). | ~30 sites | Faible (sites vitrines sans formulaire) |

Aucune faille critique (mot de passe exposé, fichier `.env`, base de données ouverte) n'a été trouvée.

## 4. Ce qui a été corrigé / préparé

1. **Fichier `_headers` prêt pour Meldo** (à la racine du dépôt, et copie dans `docs/securite/`). Il ajoute :
   - Content-Security-Policy : autorise uniquement les ressources réellement utilisées (le site, Google Fonts pour les 6 pages d'exemples, et `api.web3forms.com` pour le futur formulaire). Les 3 petits scripts écrits directement dans les pages d'exemples sont autorisés par leur empreinte exacte, pas par une autorisation générale.
   - Strict-Transport-Security, X-Frame-Options, `frame-ancestors 'none'`, Permissions-Policy, Referrer-Policy, nosniff, Cross-Origin-Opener-Policy.
   - Les règles de cache existantes sont conservées.
   - **Testé** : les 18 pages de Meldo ont été chargées avec ces en-têtes (ordinateur 1440 px et mobile 390 px) : 0 erreur, 0 ressource bloquée, polices et animations chargées. Les scripts d'exemples (vidéo, canvas, Worker) fonctionnent.
2. **Fichier `_headers` prêt pour La ville** (`docs/securite/la-ville._headers`), testé de la même façon (0 erreur, carte, catalogue et actualisation en direct OK). Il autorise uniquement le service `la-ville-live` en plus du site.
3. **Un modèle `_headers`** (`docs/securite/modele._headers`) pour les autres sites de pôles.
4. **Ce rapport**, dans `docs/SECURITE.md`.

### Pourquoi les en-têtes ne sont pas encore en ligne

Le site Meldo est en cours de modification par un autre chat (formulaire Web3Forms). Je n'ai pas redéployé Meldo pour ne pas écraser son travail.
Pour La ville, j'ai préparé un déploiement d'essai sur Cloudflare, mais l'outil de déploiement dont je dispose ne sait pas envoyer `_headers` comme fichier à part (il le met seulement dans la liste des fichiers, ce que Cloudflare ignore — c'est le problème n° 2). Je n'ai donc pas pu activer les en-têtes en ligne. Aucun contenu des sites n'a été modifié.

### Comment les activer (5 minutes)

1. Copier le fichier `_headers` à la racine du dossier publié (à côté de `index.html`, du dossier `assets` et du dossier `exemple`).
2. Publier avec `wrangler pages deploy <dossier> --project-name=meldo-studio` (ou le glisser-déposer dans le tableau de bord Cloudflare > Workers & Pages > le projet > Create deployment).
3. Vérifier avec : `curl -I https://meldo-studio.pages.dev/` → les lignes `content-security-policy`, `strict-transport-security`, `x-frame-options` et `permissions-policy` doivent apparaître.

Même chose pour La ville avec `docs/securite/la-ville._headers` (renommé `_headers`), projet `la-ville`.

> Attention pour Meldo : si le chat du formulaire ajoute un script écrit directement dans `index.html` (balise `<script>` sans `src`), la CSP le bloquera. Mettez le code du formulaire dans `assets/app.js` (fichier séparé), ou ajoutez l'empreinte du script dans la CSP. Les envois vers `https://api.web3forms.com` sont déjà autorisés (`form-action` et `connect-src`).

## 5. Ce qui reste à faire

1. **Meldo** : publier le `_headers` (voir ci-dessus) et supprimer `exemple/battant/analyse-vigil.md` du dossier publié.
2. **La ville** : publier `_headers`. **Séparer `data.json`** : garder dans le fichier public seulement ce que le site affiche (nom, description, offre, lien des pôles), et déplacer le journal, le bilan, les agents et les répondants (noms, e-mails, réponses) dans un fichier non publié. Prévenir les personnes qui ont demandé à ne plus être contactées et ne plus les relancer.
3. **La ville (service en direct)** : vérifier qu'un envoi `POST` sans jeton est refusé, et limiter `Access-Control-Allow-Origin` au domaine du site plutôt que `*`.
4. **Betty Chupin et La ville sur Freebuff Sites** : demander à Freebuff si des en-têtes personnalisés sont prévus ; sinon, héberger ces deux sites sur Cloudflare Pages (Betty a déjà son dossier prêt) pour avoir les mêmes protections.
5. **Autres sites de pôles** : ajouter le modèle `_headers` à leur prochain déploiement.
6. **Formulaire Web3Forms (chat 99fa2cf1)** — recommandations :
   - Champ piège anti-robot (honeypot) invisible ; si rempli, ignorer l'envoi.
   - Limiter la taille des messages (par exemple 2 000 caractères) et vérifier les champs obligatoires côté page.
   - Afficher la réponse du visiteur avec `textContent`, jamais avec `innerHTML` (évite l'injection de code).
   - Ajouter une phrase de consentement (« Vos données servent seulement à vous répondre ») et indiquer combien de temps elles sont gardées.
   - Ne jamais mettre d'autre clé que la clé publique Web3Forms dans la page ; ne pas activer de pièce jointe sans limite de taille.
   - Prévoir une page de remerciement et un message d'erreur clair si l'envoi échoue.
   - Garder le code du formulaire dans `assets/app.js` (pas de script en ligne), pour rester compatible avec la CSP.
7. **Boîte e-mail** : le contact publié est `raphaelgoulleret@ikmail.com`. Activer la double authentification sur cette boîte et sur les comptes Cloudflare, GitHub et Freebuff.

## 6. Les 5 bons réflexes pour les prochains sites

1. **Formulaires** : un champ piège contre les robots, une limite de taille, une validation simple, un texte de consentement, et les réponses affichées comme du texte, jamais comme du code. La clé Web3Forms publique reste visible : c'est normal, mais aucune autre clé ne doit apparaître dans la page.
2. **Liens externes** : toujours `target="_blank" rel="noopener noreferrer"`, et ne jamais construire un lien à partir d'un texte tapé par un visiteur.
3. **Données des clients et des prospects** : ce qui est publié est lisible par tous. Séparez toujours le fichier public (catalogue, textes) des fichiers internes (journal, e-mails, réponses, chiffres). Un nom et un e-mail sont des données personnelles : on ne les met en ligne qu'avec l'accord de la personne, et on respecte un « ne plus me contacter ».
4. **Sauvegardes** : avant chaque grosse modification, garder une copie du dossier publié ailleurs (par exemple dans le dépôt GitHub), et vérifier le site après publication (une page, le formulaire, un lien sur mobile et sur ordinateur).
5. **Mots de passe** : un mot de passe différent par service, long (au moins 12 caractères), enregistré dans un gestionnaire de mots de passe, avec la double authentification (code sur le téléphone) sur la messagerie, Cloudflare, GitHub et Freebuff.

## 7. Comment refaire la vérification plus tard

```bash
# En-têtes d'une page
curl -I https://meldo-studio.pages.dev/

# Chercher une note ou un fichier oublié
curl -I https://meldo-studio.pages.dev/exemple/battant/analyse-vigil.md   # doit renvoyer 404
curl -I https://la-ville.pages.dev/data.json                             # ne doit plus contenir d'e-mails de prospects
```

Dans le navigateur : ouvrir chaque page, puis F12 > Console. Une ligne rouge « Content Security Policy » signale un fichier bloqué par les en-têtes : il faut alors l'autoriser ou corriger l'adresse.

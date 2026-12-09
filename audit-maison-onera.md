# Audit UX · Conversion · SEO · GEO — maisononera.com
*Audit réalisé le 9 décembre 2026 — 40 URL analysées (code HTML + rendu mobile iPhone 13 et desktop 1440 px)*

> **Limites de l'audit** : le tunnel jusqu'au paiement (checkout Shopify) n'a pas été testé avec une vraie commande. Certaines images hébergées sur le CDN Shopify (cartes du Journal, visuel de La Perle sur la page Rituel, widget d'avis Judge.me) ne se sont pas chargées depuis mon environnement : les points marqués **(à vérifier)** doivent être contrôlés dans un vrai navigateur.

---

## 1. Synthèse exécutive

**Ce qui est déjà très bon**
- Direction artistique premium cohérente (noir / nude / or, typographie serif, photo lifestyle).
- Preuve média forte : *Les Testeuses — Marie Claire* (vidéos), un atout rare pour une jeune marque.
- Page **Le Rituel** (Prep · Light · Treat · Repair · Seal) : excellente, différenciante, crée un vrai cross-sell logique.
- Journal éditorial de qualité (sources citées, FAQ, tableaux) : un très bon socle SEO et GEO.
- Réassurance PDP visible : livraison offerte, paiement 3x/4x, garantie 2 ans.
- FAQPage en données structurées sur l'accueil et la FAQ.

**Les 10 priorités (impact × effort)**

| # | Action | Pôle | Impact | Effort |
|---|--------|------|--------|--------|
| 1 | **Réparer le robots.txt** (retours à la ligne manquants → tout le bloc `User-agent: *` est ignoré par les robots) | SEO tech | Élevé | 15 min |
| 2 | **Ajouter le schéma `Product`** (prix, stock, avis, marque) sur les 12 fiches produits : il n'y en a **aucun** aujourd'hui | SEO/GEO | Très élevé | 1 h |
| 3 | **Supprimer le compte à rebours « Offre valable encore 15:00 »** de l'upsell post-ajout (fausse urgence, risque DGCCRF, anti-luxe) | Conversion/Légal | Élevé | 10 min |
| 4 | **Encadrer la promo de Noël** : afficher la date de fin, vérifier que 249 € était bien le prix des 30 jours précédents, retirer tous les prix barrés le 25/12 | Marque/Légal | Élevé | 30 min |
| 5 | **Clarifier le positionnement** : le site hésite entre « marque qui crée » et « concept store qui revend ». Assumer la maison qui sélectionne, crée le rituel et distribue en exclusivité en France | Marque | Très élevé | 2 h |
| 6 | **Avis Judge.me + vidéo Marie Claire aussi sur les fiches masques** (6 et 2 avis seulement ; la vidéo n'est que sur l'accueil, alors que beaucoup de visiteurs arrivent directement sur la fiche) | Conversion | Élevé | 2 h |
| 7 | **Barre d'achat collante sur mobile** (sur la fiche produit, le 1er écran mobile n'affiche que la photo : ni prix, ni bouton) | UX mobile | Élevé | 1 h |
| 8 | **Différencier Glam Cat et La Rêveuse** (contenu identique à 99 % → cannibalisation SEO) et **expliquer l'écart de prix par la rareté du Glam Cat** (badge « Édition rare ») | SEO/Conversion | Élevé | 3 h |
| 9 | **Page À propos à reconstruire** (177 mots, aucune image, pas d'histoire) et lien « LA MAISON » du menu qui pointe vers l'accueil | Marque/E-E-A-T | Élevé | 3 h |
| 10 | **Harmoniser les incohérences** : retours gratuits (fiche = FR/BE/CH/LU, CGV = France seule), norme EN 62471 (exigée dans la FAQ, absente de la fiche), longueurs d'onde (460 vs 465 nm, 520 vs 525 nm) | Confiance | Moyen | 1 h |

---

## 2. Constats transverses

### 2.1 Positionnement de marque (le sujet n° 1)
*Mis à jour après vos précisions : Maison Onëra sélectionne et distribue en exclusivité en France des produits fabriqués à l'étranger, dont elle ne peut pas changer les noms.*

Le modèle « maison qui sélectionne » est **légitime et peut être très premium**. Le problème n'est pas le mot « sélection », c'est que **le site hésite entre deux discours** :
- d'un côté « Maison française », « ONËRA **imagine** des rituels », des produits nommés « Masque LED ONËRA », ce qui laisse penser que vous les créez ;
- de l'autre « Haute Sélection Beauté », « Concept store de l'esthétique d'exception », « une sélection experte de technologies bien-être », et une recherche « Produit, marque, actif… » qui évoque une boutique multi-marques.

La cliente ne sait pas si elle achète à une marque ou à un revendeur : ce flou coûte plus de confiance que la vérité.

→ **Assumer clairement le rôle de maison qui sélectionne, crée le rituel et conseille** (sur le modèle d'un éditeur ou d'une parfumerie de niche) :
- Formule de positionnement : « Maison française de rituels de beauté. Nous sélectionnons, testons et distribuons en exclusivité en France des soins et technologies d'exception, réunis dans un seul rituel. »
- **Ce qui est réellement à vous** et doit être mis en avant : le **Rituel Onëra** (Prep · Light · Treat · Repair · Seal), la **sélection** (critères, tests, normes contrôlées), le **conseil**, le **service client en France**, la **garantie 2 ans**, l'**exclusivité France**.
- Faire de l'exclusivité un argument : « Distribution exclusive en France de la gamme Pearl, soins à l'eau thermale de Budapest ».
- Remplacer « Concept store » (qui fait boutique généraliste) par « Maison » ; garder « sélection » mais avec ses critères (« sélectionné pour… »).
- **À éviter absolument** : « conçu en France », « fabriqué en France », « nos créations », « notre laboratoire ». Ce serait trompeur, et les IA comme les journalistes vérifient. « Maison française » reste exact : l'entreprise est française.
- Cette transparence sert aussi le GEO : les IA citent plus volontiers une source claire et factuelle (« Maison Onëra, distributeur exclusif en France de… ») qu'un discours flou.

**Nom de marque incohérent** : ONËRA, Onëra, ONERA, Maison ONËRA, Maison Onëra. Pour Google *et* pour les IA (GEO), une entité = un nom. Recommandation : **« Maison Onëra »** partout (titres, `<title>`, schéma Organization, vendor Shopify), « ONËRA » réservé au logo.

**Édition Homme** (huile à barbe au CBD, mousse au maté) dans le menu principal sous « Les Soins » : dilue le message auprès de la cœur de cible féminine. À garder, mais en entrée secondaire (bloc « Pour lui / À offrir ») plutôt qu'au même niveau que la gamme Pearl.

### 2.2 Prix & promotions
*Mis à jour : les remises sont une opération de Noël, retirées ensuite. Le Glam Cat est plus rare que La Rêveuse.*
- **Une remise temporaire de Noël, c'est très bien.** Pour qu'elle soit légale et serve la marque :
  - le prix barré (249 €) doit être le **prix le plus bas pratiqué dans les 30 jours avant le début de la promotion** (art. L112-1-1 Code conso) : si le masque était bien à 249 € avant le lancement de l'offre, vous êtes en règle ;
  - **affichez la date de fin** : « Offre de Noël jusqu'au 24 décembre ». C'est une urgence réelle et honnête (l'inverse du minuteur de 15 minutes) et cela montre que le prix normal reste 249 € ;
  - **le 25 décembre**, retirez les prix barrés partout : fiches, collections, accueil, et aussi sur les Pearl (-10 % à -20 %), le coffret et le flux Google.
- **Écart de prix Glam Cat / La Rêveuse** : la rareté du Glam Cat l'explique. Il faut maintenant **le dire** : badge « Édition rare » ou « Série limitée » sur le Glam Cat, et une phrase sur la fiche (« Le Glam Cat est produit en petites séries… »). Si le stock est vraiment bas, « Plus que X exemplaires » est permis **à condition que ce soit vrai**.
- Les prix à centimes (174,30 €, 161,85 €) font calcul de remise. Pour une prochaine opération, préférez des prix ronds (179 €, 169 €) ou une mécanique sans pourcentage (coffret Pearl offert).
- Format du prix : **« €174,30 » → « 174,30 € »** (format français, réglage de la langue/devise dans Shopify).

### 2.3 Tunnel de vente
1. **Accueil** : le bouton principal est « Découvrir la technologie LED », pas un produit. Le visiteur doit faire 2 clics de plus pour voir un prix.
2. **Fiche produit** : bonne structure, mais sur mobile le prix et le bouton sont sous la ligne de flottaison → ajouter une **barre d'achat collante** (« Glam Cat · 249 € · Ajouter au panier »).
3. **Ajout au panier** : la fenêtre d'upsell (Coffret Rituel à 56 €) est une bonne idée commerciale, mais le **minuteur « Offre valable encore 15:00 »** est un dark pattern (pratique commerciale trompeuse s'il se relance à chaque visite), et c'est incompatible avec le luxe. Garder l'offre, enlever le minuteur, formuler : « Complétez votre rituel : le coffret Pearl à 56 € au lieu de 65 €, seulement avec votre masque ».
4. **Panier vide** : propose seulement « Découvrir la boutique ». Ajouter les 2 masques + le coffret.
5. **Retours** : la fiche indique « le masque est repris **non ouvert** ». À 249 €, c'est le premier frein à l'achat en ligne. L'exception d'hygiène (art. L221-28) pour un masque LED est juridiquement discutable : à faire valider. Ce point ne gêne pas les robots de Google ; il compte pour la conversion et pour Google Merchant Center, où la politique de retour déclarée doit être identique à celle du site. Option conversion forte : **« Satisfaite ou remboursée 30 jours »** avec un protège-visage jetable fourni.
6. **Sélecteur de pays** : il propose l'Allemagne, l'Espagne, l'Italie, la Pologne, les Pays-Bas, le Portugal et Monaco, alors que la politique de livraison ne couvre que FR/BE/CH/LU et que le site est uniquement en français → soit retirer ces pays, soit préciser délais et frais.
7. **Noël** : le bandeau « Offrez-le pour Noël, expédié sous 24h » est excellent. Ajouter **une date limite** (« Commandez avant le 19/12 pour une livraison avant Noël ») et une option **carte cadeau / emballage cadeau**.

### 2.4 Preuve sociale
*Mis à jour : Judge.me est l'outil retenu (Reviews.io est payant).*
- Seulement **6 avis (Glam Cat) et 2 avis (Rêveuse)**. La section avis n'apparaît pas dans le rendu de la fiche **(à vérifier)** : contrôler que le widget Judge.me « Avis » est bien ajouté au template produit, pas seulement les étoiles.
- **Judge.me** : importer les 4 avis en attente, activer la demande d'avis automatique après livraison (J+21, le temps de voir les premiers effets), et vérifier l'option des **rich snippets Google** dans les réglages Judge.me (étoiles dans Google). Mettre à jour vos notes internes, qui mentionnent encore Reviews.io.
- **Vidéos Marie Claire** : elles sont bien sur l'accueil, c'est très bien. Mais une grande partie des visiteurs arrive **directement sur la fiche produit** (Google, publicités, liens Instagram) sans passer par l'accueil. Réutiliser **une** vidéo courte, ou une vignette « Testé par Les Testeuses — Marie Claire » qui ouvre la vidéo, juste sous le bouton d'achat des deux masques.

- La bande « Vu et testé dans » ne contient que des logos Marie Claire répétés : avec un seul média, mieux vaut un bloc citation unique plutôt qu'un carrousel qui montre le manque.
- Ajouter des **avant/après** (même UGC) et une durée d'usage (« après 6 semaines, 4 séances/semaine »).

### 2.5 Allégations & conformité
- Méta-description de l'accueil : « correction des taches et de l'**acné** », tableau « Réparation en profondeur », bleu « **élimine les bactéries** » (guide) : ce sont des allégations quasi médicales pour un appareil non dispositif médical. À reformuler en bénéfices cosmétiques (« peau plus nette », « aide à réduire l'apparence des imperfections »). À faire valider.
- La FAQ dit qu'un masque est sûr s'il est conforme à **EN 62471**, mais la fiche produit ne mentionne pas cette norme → l'ajouter (si le certificat existe) ou retirer la phrase de la FAQ.
- Meta de la page Contact : « Contactez **l'équipe** ONËRA » → contraire à votre charte (fondatrice solo). Remplacer par « Contactez Maison Onëra ».

---

## 3. SEO technique

| Problème | Où | Correctif |
|---|---|---|
| **robots.txt mal formé** : `User-agent: *Allow: /` et `User-agent: adsbot-googleAllow: /products/` (retour à la ligne manquant). Les robots ne reconnaissent pas ces groupes : toutes les règles Disallow (panier, checkout, filtres, tri) sont ignorées | `/robots.txt` (fichier `robots.txt.liquid` personnalisé) | Remettre un retour à la ligne après chaque `User-agent:` ou supprimer le template personnalisé pour revenir au fichier par défaut de Shopify |
| **Aucun schéma `Product`** (ni `Offer`, ni `AggregateRating`) | 12 fiches produits | Restaurer le bloc JSON-LD Product du thème (ou app type *JSON-LD for SEO*) : étoiles et prix dans Google, Google Shopping gratuit, IA shopping |
| Pas de schéma `BlogPosting` / `Article` (auteur, date) | 8 articles | Ajouter, avec un auteur « Maison Onëra » et une page auteur |
| Pas de `BreadcrumbList` | Partout | Ajouter (le fil d'Ariane visuel existe déjà) |
| **/pages/flux-google indexable** : flux XML de 4 800 mots publié comme page, présent dans le sitemap | `/pages/flux-google` | Le masquer des moteurs (metafield `seo.hidden = 1`) ou passer par l'app Google & YouTube |
| Recherche interne indexable (`/search?q=…`, canonical vers elle-même) | `/search` | `noindex` sur le template search |
| **H1 manquant** | Contact, FAQ | Ajouter un H1 |
| **2 H1** | Cercle Onëra | Garder un seul H1 |
| Méta-descriptions générées automatiquement (320 car., coupées en plein mot) | La Perle, L'Élixir, Lotion tonique, Cercle, 2 articles | Écrire 140-155 car. avec bénéfice et appel à l'action |
| Méta-descriptions absentes | /collections/all, 5 pages de politiques, panier, 404 | Compléter (collections/all en priorité) |
| Méta-description trop longue (214 car.) | Accueil | Raccourcir à environ 155 car. |
| **Contenu dupliqué** Glam Cat / Rêveuse (même méta-description, même texte à 99 %) | 2 fiches masques | Textes, titres et images différenciés (voir §4) |
| Handle `/collections/frontpage` pour « Tech & LED » | Collection masques | Renommer en `/collections/masque-led-visage` + redirection 301 |
| Dates du Journal en anglais (« 20 November 2026 ») | Accueil, blog | Langue du thème / format de date `fr` |
| H1 du blog « Actualités » alors que le titre est « Le Journal Onëra » | `/blogs/actualites` | H1 « Le Journal », intro de 80-120 mots |
| Article pilier « Luminothérapie LED visage : tout ce qu'il faut savoir » **sans aucun H2** | Article | Structurer en H2 (question → réponse) : c'est l'article le plus stratégique |
| Images sans texte alternatif (3 par fiche environ, logo partout) | Global | Alt descriptifs : « Masque LED Glam Cat noir et or posé sur une coiffeuse » |
| Poids de l'accueil : environ 1,1 Mo, 65 requêtes ; plusieurs apps chargées (Judge.me, etc.) | Accueil, fiches | Retirer les apps inutiles, vidéos en `preload="none"`, vérifier dans PageSpeed Insights |

**Mots-clés à couvrir (aujourd'hui sans page dédiée)** : *masque LED visage* (collection), *meilleur masque LED / comparatif*, *masque LED avis*, *masque LED prix*, *masque LED cadeau Noël femme*, *masque LED contre-indications*, *masque LED acné*, *lumière rouge visage*, *masque LED français*.

---

## 4. Audit page par page

### 4.1 Accueil `/`
- **Title** (63) : « Maison Onëra – Masque LED - Luminothérapie & Photobiomodulation » : correct. Suggestion : « Masque LED visage français · Rituel de luminothérapie | Maison Onëra ».
- **Hero** : belle image, mais le H1 « Révélez votre lumière » ne contient aucun mot-clé et le bouton principal « Découvrir la technologie LED » ne vend rien. → H1 visuel conservé + sous-titre en H2 « Le masque LED visage, rituel d'institut chez vous » ; bouton 1 **« Découvrir les masques »** (vers la collection), bouton 2 « Trouver ma lumière ».
- Sur-titre « Haute Sélection Beauté » → « Maison française · Beauté par la lumière ».
- Bloc « Notre signature » : cartes produit sans prix barré visible, sans étoiles, sans différence entre les 2 masques, grands blancs autour des visuels. → Ajouter étoiles, 1 ligne de personnalité (« Glam Cat : l'audacieuse, noir et or » / « La Rêveuse : la douce, parme »), bouton « Ajouter au panier ».
- **Manquent** : un bloc « Comment ça marche en 3 étapes », un bloc « 7 lumières » (lien vers le quiz), un bloc avis clientes, un bloc garanties (livraison, retours, garantie 2 ans, paiement 3x).
- Cartes du Journal sans image **(à vérifier)**.
- Pied de page : le lien « FAQ – Masque LED Visage & Luminothérapie | Maison Onëra » affiche un title SEO comme libellé → « FAQ ». Le lien « Recherche » n'a pas sa place dans « Informations ». « Information de Contact » fait doublon avec « Contact ».

### 4.2 Collection Tech & LED `/collections/frontpage`
- Seulement 2 produits, avec une barre de recherche « Produit, marque, actif… » inutile ici (et qui évoque une boutique multi-marques) → la retirer.
- Pas de texte SEO sous la grille, pas de comparatif → ajouter **un tableau « Glam Cat ou La Rêveuse ? »** (même technologie, deux designs) + 300 à 500 mots + 4 questions de FAQ pour viser « masque LED visage ».
- Visuel de La Rêveuse pixelisé en vignette **(à vérifier)**.

### 4.3 Fiche Glam Cat & fiche La Rêveuse
- **Points forts** : galerie riche, sélecteur de lumière, tableau des 7 programmes, réassurance, bloc Rituel, cross-sell Pearl.
- **Sur-titre** « Masque LED luminotherapie visage - ONËRA » : accent manquant sur « luminothérapie ».
- **« Technologie professionnelle 3 longueurs d'onde + infrarouge »** alors que toute la communication parle de **7 couleurs** : le visiteur peut croire à une contradiction. → « 7 programmes de lumière · 3 longueurs d'onde + infrarouge 850 nm ».
- « Résultats visibles dès 4 semaines » : bon, à rapprocher d'un avis client.
- **Ordre conseillé sous le bouton** : 1) vidéo Marie Claire 30 s, 2) avis clientes, 3) « Pourquoi Onëra » (design, rituel, garantie 2 ans, service client en France, exclusivité France), 4) tableau des lumières, 5) caractéristiques techniques, 6) FAQ produit (5 questions : contre-indications, peau sensible, durée de batterie, yeux, différence avec un institut).
- **Différencier les deux fiches** (anti-duplication) : titre, méta-description, paragraphe d'ouverture, photos et storytelling propres à chacune (Glam Cat = **édition rare**, audace, objet statement noir et or ; La Rêveuse = douceur, floral, cocon parme). Vous ne pouvez pas renommer les produits, mais le texte de la fiche, la méta-description et le title SEO sont à vous.
- Corriger les incohérences de longueurs d'onde (bleu 465 nm vs 460 nm dans les combinaisons ; vert 525 vs 520).
- Ajouter **EN 62471** si certifié, et préciser « Non dispositif médical ».
- Retours : harmoniser avec les CGV et clarifier (ou assouplir) la clause « non ouvert ».
- Ajouter le **schéma Product** (priorité 2).

### 4.4 Collection Les Soins (Pearl) `/collections/soins`
- Title de 83 caractères, tronqué dans Google → « Soins visage à l'eau thermale · Gamme Pearl | Maison Onëra ».
- H1 « Les Soins » trop générique → « Gamme Pearl, soins à l'eau thermale ».
- Ajouter le récit de l'**eau thermale de Budapest** (origine, minéraux), c'est un vrai storytelling différenciant aujourd'hui enfoui dans les fiches.

### 4.5 Fiches Pearl (La Perle, L'Élixir, Lotion tonique, Coffret Rituel)
- Méta-descriptions auto-générées et coupées (sauf Coffret) → les réécrire.
- Remises permanentes (-10 % à -20 %) sur des soins à 20-44 € : même problème que les masques.
- Ajouter INCI, contenance, prix au litre/kg (obligatoire), « sans… », photo texture.
- Coffret Rituel : excellent produit d'upsell, mettre en avant « Économisez 20 € » plutôt que 2 prix barrés successifs (85 → 65 → 56 €) qui brouillent la valeur.

### 4.6 Édition Homme (collection + 6 fiches)
- Fiches les mieux structurées SEO du site (H2 clairs, INCI, certifications COSMOS) : bonne base.
- Title de la collection (21 car.) « Edition Homme - ONËRA » → « Soins visage & barbe homme certifiés bio | Maison Onëra ».
- Angle commercial à travailler : **« À offrir »** (Noël, fête des pères) plutôt que cible directe.

### 4.7 Le Rituel `/pages/le-rituel-onera`
- La meilleure page du site. Garder.
- Le bloc REPAIR a un visuel vide **(à vérifier)**.
- Ajouter un bouton **« Ajouter le rituel complet »** (masque + coffret en 1 clic) : c'est la page où l'intention de panier moyen élevé est la plus forte.
- Ajouter le schéma `HowTo`.

### 4.8 À propos `/pages/a-propos` (page critique)
- 177 mots, aucune image, H1 « A propos » (accent manquant sur le « À »), aucun H2.
- Le lien de menu **« LA MAISON » pointe vers l'accueil**, pas vers cette page.
- Le très bel article « Pourquoi j'ai créé Maison Onëra » n'est pas relié.
- → Reconstruire : manifeste (« La lumière se révèle »), histoire de la création (le voyage, la découverte), les 5 piliers, la méthode de sélection (critères, tests, normes vérifiées, exclusivité France), photos des mains et du rituel, lien vers l'article fondateur. C'est aussi le signal **E-E-A-T** principal pour Google et les IA.

### 4.9 FAQ `/pages/faq`
- 1 544 mots, schéma FAQPage présent : très bien.
- **Pas de H1** → « FAQ masque LED visage : sécurité, résultats, utilisation ».
- Title « FAQ Soin par la lumière LED ONERA – Sécurité & Résultats - ONËRA » : doublon de marque → raccourcir.
- Ajouter les catégories en ancres cliquables en haut de la page.

### 4.10 Contact `/pages/contact`
- 18 mots, pas de H1, formulaire seul.
- Ajouter : H1, délai de réponse (déjà présent, bien), liens directs (suivi de commande, retours, FAQ), Instagram, éventuellement un **« Conseil personnalisé : quelle lumière pour ma peau ? »** (prise de rendez-vous ou email dédié) : c'est un levier de conversion pour la cible 35-50 ans.

### 4.11 Le Cercle Onëra `/pages/cercle-onera`
- 2 H1, méta-description auto-générée.
- Libellé « Partenariat » dans le pied de page → « Devenir ambassadrice ».
- Page à sortir du sitemap si elle ne vise pas le référencement, sinon optimiser pour « devenir ambassadrice marque beauté ».

### 4.12 Le Journal (8 articles)
- **Très bon contenu** (sources, tableaux, FAQ) : c'est le meilleur actif GEO du site.
- À corriger : H1 du blog, dates en anglais, article pilier sans H2, méta-descriptions de 2 articles, image à la une sans alt.
- Ajouter dans **chaque article** un encart produit contextuel (« Le masque utilisé dans ce rituel ») : aujourd'hui le blog convertit peu.
- Ajouter un bloc auteur et `BlogPosting`.
- **Prochains articles prioritaires** : « Masque LED : comparatif des modèles (et comment choisir) », « Masque LED : contre-indications », « Masque LED et acné », « Idée cadeau beauté femme 40 ans : le masque LED » (Noël), « Masque LED ou institut : combien ça coûte vraiment ? ».

### 4.13 Pages techniques
- **Panier vide** : ajouter des recommandations produits.
- **404** : le texte « Cette page a quitté la sélection » est élégant mais réutilise le mot « sélection » ; ajouter des liens vers les masques et le Journal.
- **Politiques** : pas de méta-description ; aligner retours (pays) entre fiche et CGV.
- **Mentions légales** : complètes. Suggestion : « Maison Onëra est une marque de NOVAMEDYS SAS » dans le pied de page, pour clarifier le lien.

---

## 5. GEO : être cité par ChatGPT, Perplexity, Gemini, Google AI Overviews

1. **Données structurées complètes** (Product, Offer, AggregateRating, BlogPosting, Organization avec `sameAs` Instagram / Facebook / article Marie Claire, `founder`, `brand`). Les IA s'appuient massivement sur ces données.
2. **Une entité, un nom** : « Maison Onëra », partout, à l'identique.
3. **Page « Maison Onëra en bref »** (ou section de l'À propos) avec des faits nets et citables : date de création, origine, produits, technologie (nombre de LED, longueurs d'onde, irradiance), normes, prix, garantie, pays de livraison.
4. **`/llms.txt` actuel = fichier générique Shopify** (instructions d'achat pour agents) sans aucune information sur la marque. Aujourd'hui son impact est limité, mais si une app permet de le personnaliser, y résumer la marque et lister les pages clés.
5. **Réponses courtes en tête d'article** (2-3 phrases qui répondent directement à la question du titre), puis le détail : c'est le format que les IA reprennent.
6. **Mentions externes** : Marie Claire est un atout. Obtenir 3 à 5 autres citations (presse beauté, comparatifs, blogs) et des avis Google : les IA recommandent les marques citées ailleurs que sur leur propre site.
7. **Comparatifs honnêtes** (Onëra face aux masques à 400-500 € : irradiance, nombre de LED, prix) : c'est le type de contenu le plus repris pour les requêtes « meilleur masque LED ».

---

## 6. Plan d'action

**Cette semaine (avant Noël)**
- [ ] Corriger robots.txt
- [ ] Retirer le minuteur de l'upsell
- [ ] Ajouter la date limite Noël dans le bandeau + option cadeau
- [ ] Ajouter le schéma Product
- [ ] Vidéo Marie Claire + widget d'avis Judge.me sur les fiches masques ; importer les 4 avis en attente ; date de fin de l'offre de Noël affichée
- [ ] Barre d'achat collante mobile
- [ ] Bouton hero → « Découvrir les masques »
- [ ] Harmoniser retours / EN 62471 / longueurs d'onde ; « l'équipe » → « Maison Onëra »

**Janvier**
- [ ] 25/12 : retirer tous les prix barrés (masques, Pearl, coffret, flux Google)
- [ ] Clarifier le positionnement : maison qui sélectionne + Rituel Onëra + exclusivité France (sans « conçu/fabriqué en France »)
- [ ] Nouvelle page À propos + lien « LA MAISON »
- [ ] Différenciation Glam Cat / Rêveuse + comparatif sur la collection
- [ ] Renommer `/collections/frontpage` (avec redirection 301)
- [ ] Méta-descriptions, H1, alt, dates FR, flux-google masqué, recherche en noindex

**Février-mars**
- [ ] 5 nouveaux articles (comparatif, contre-indications, acné, coût, cadeau)
- [ ] Encarts produits dans le Journal ; schémas BlogPosting, HowTo, BreadcrumbList
- [ ] Clause de retour repensée (satisfaite ou remboursée 30 jours ?)
- [ ] Netlinking / RP pour les citations externes (GEO)
- [ ] Mesurer : taux de conversion des fiches, taux d'ajout au panier, panier moyen (upsell), positions sur « masque LED visage »

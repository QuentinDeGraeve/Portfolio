# Plan â€” DÃ©bordement du texte sur mobile

## Vue d'ensemble

**ProblÃ¨me** : sur mobile, certaines pages du site ont du texte qui dÃ©passe de la fenÃªtre.

**Constat (issu de la lecture du code)** :
- Toutes les pages (`index.html`, `projets/page-*.html`) ont le `<meta viewport>` et partagent [`css/style.css`](css/style.css) et [`css/page-projet.css`](css/page-projet.css) : la cause est donc trÃ¨s probablement dans le CSS partagÃ©.
- Dans [`css/page-projet.css`](css/page-projet.css), Ã  â‰¤ 900 px les grilles `.proj-hero-inner` (l.225) et `.proj-body-grid` (l.227) passent Ã  `1fr`. Un `1fr` seul Ã©quivaut Ã  `minmax(auto, 1fr)` : la colonne s'Ã©largit au `min-content` de son contenu (tableau, mot long, `code`) au lieu de rester dans l'Ã©cran.
- Aucun `overflow-wrap` / `word-break` n'est dÃ©fini sur `.proj-content p, li`, `code`, `td`, `figcaption`, ni sur le titre `.proj-hero h1` (min 42 px, `letter-spacing` nÃ©gatif).
- `.proj-keys` (tableaux des pages 05, 06, 09) n'a aucune rÃ¨gle mobile ; les cellules contiennent des `<code>` et du texte long.
- `.proj-gallery` utilise `minmax(260px, 1fr)` : dÃ©borde si la largeur disponible est < 260 px.
- Le bloc `@media (max-width: 650px)` de `page-projet.css` (l.233) ne contient qu'une rÃ¨gle.
- `.site-root` utilise `overflow: clip` ([`css/style.css`](css/style.css) l.31) : le dÃ©bordement est coupÃ© (texte tronquÃ©) au lieu de provoquer un dÃ©filement horizontal, ce qui correspond au symptÃ´me Â« le texte dÃ©passe Â».
- Non vÃ©rifiÃ© : quelles pages prÃ©cises sont concernÃ©es visuellement (pas de rendu mobile disponible). Les corrections sont donc gÃ©nÃ©riques puis contrÃ´lÃ©es par audit statique des pages.

**Approche** : corriger le CSS partagÃ© (grilles `minmax(0, 1fr)`, `min-width: 0`, cÃ©sure des mots longs, tableaux et galerie adaptatifs), puis ajuster le HTML seulement lÃ  oÃ¹ le CSS ne suffit pas (tableaux, longs mots). Changements minimaux, pas de refonte.

---

## Sub-task 1 â€” Rendre les grilles des pages projet "shrinkables"

- **Intent** : empÃªcher le contenu de forcer la colonne plus large que l'Ã©cran.
- **Expected Outcomes** : Ã  320â€“650 px, le hero et le corps de page ne dÃ©passent plus la largeur de la fenÃªtre.
- **Todo List** :
  1. Dans le bloc `@media (max-width: 900px)` de `page-projet.css`, remplacer `1fr` par `minmax(0, 1fr)` pour `.proj-hero-inner` et `.proj-body-grid`.
  2. Ajouter `min-width: 0` sur `.proj-content` et les enfants directs des grilles (hero texte, `.proj-meta-block`).
  3. Ajouter `overflow-wrap: anywhere` sur `.proj-hero h1` et `.proj-hero-desc`, et rÃ©duire la borne basse du `clamp` du `h1` si un titre long dÃ©borde encore Ã  320 px.
- **Relevant Context** : [`css/page-projet.css`](css/page-projet.css) l.59-65, 77-82, 117-121, 224-232.
- **Status** : [x] done

## Sub-task 2 â€” CÃ©sure du texte, du code et des liens longs

- **Intent** : empÃªcher les mots, URLs et `<code>` longs de dÃ©passer (ex. `http://localhost:11434`, `Permafrost/â€¦`, chemins).
- **Expected Outcomes** : tout le texte des fiches reste dans la fenÃªtre sans dÃ©filement horizontal.
- **Todo List** :
  1. Ajouter `overflow-wrap: anywhere` Ã  `.proj-content p`, `li`, `figcaption`, `.proj-meta-value`, `.proj-tag`.
  2. Ajouter `overflow-wrap: anywhere` Ã  `code` (dans `.proj-content` et `.proj-keys`).
  3. Retirer la contrainte `max-width: 680px` n'est pas nÃ©cessaire (dÃ©jÃ  plafonnÃ©e par la colonne) : ne rien changer sauf si un test montre un souci.
- **Relevant Context** : [`css/page-projet.css`](css/page-projet.css) l.154-158, 193, 216 ; exemple de contenu : [`projets/page-09-frostbite.html`](projets/page-09-frostbite.html) l.152, 187, 194.
- **Status** : [x] done

## Sub-task 3 â€” Tableaux `.proj-keys` et galerie sur petit Ã©cran

- **Intent** : rendre les tableaux et la galerie utilisables Ã  320â€“375 px.
- **Expected Outcomes** : les tableaux (pages 05, 06, 09) restent dans l'Ã©cran, texte lisible ; la galerie passe en une colonne sans dÃ©passer.
- **Todo List** :
  1. `.proj-keys` : `table-layout: fixed` ou cellules avec cÃ©sure (`overflow-wrap: anywhere`) + padding et `font-size` rÃ©duits dans `@media (max-width: 650px)`.
  2. Si un tableau reste trop dense, l'envelopper dans un conteneur `overflow-x: auto` cÃ´tÃ© HTML (pages 05, 06, 09) â€” dÃ©cision Ã  prendre aprÃ¨s contrÃ´le.
  3. `.proj-gallery` : `minmax(min(260px, 100%), 1fr)`.
  4. ComplÃ©ter le bloc `@media (max-width: 650px)` avec ces rÃ¨gles.
- **Relevant Context** : [`css/page-projet.css`](css/page-projet.css) l.190-193, 213-216, 233-235 ; tableaux dans [`projets/page-05-lander.html`](projets/page-05-lander.html) l.100, [`projets/page-06-twin-clash.html`](projets/page-06-twin-clash.html) l.105/115, [`projets/page-09-frostbite.html`](projets/page-09-frostbite.html) l.142/156.
- **Status** : [x] done

## Sub-task 4 â€” Page d'accueil et filet de sÃ©curitÃ© global

- **Intent** : couvrir `index.html` et empÃªcher que du contenu soit tronquÃ© silencieusement.
- **Expected Outcomes** : l'accueil ne dÃ©borde pas Ã  320 px ; plus de texte coupÃ©.
- **Todo List** :
  1. VÃ©rifier `style.css` pour l'accueil : `.hero h1` (`clamp(53px, 15vw, 78px)` Ã  650 px), `.closing h2`, `.approach-quote` (42 px), `.section-head h2` (42 px), `.project-info h3` (31 px) ; ajouter `overflow-wrap: anywhere` ou rÃ©duire les tailles minimales si nÃ©cessaire.
  2. VÃ©rifier `.timeline-item` (colonne 78 px) et `.brand` (`white-space: nowrap`) Ã  320 px.
  3. Ajouter `img, video, iframe, svg { max-width: 100% }` si absent (Ã  vÃ©rifier avant d'ajouter).
  4. Ne pas supprimer `overflow: clip` de `.site-root` sans raison ; l'audit doit confirmer qu'aucun Ã©lÃ©ment ne le dÃ©passe.
- **Relevant Context** : [`css/style.css`](css/style.css) l.31, 58, 105, 170, 223-257.
- **Status** : [x] done

## Sub-task 5 â€” VÃ©rification

- **Intent** : confirmer qu'il n'y a plus de dÃ©bordement.
- **Expected Outcomes** : aucune page ne dÃ©borde Ã  320, 375 et 650 px ; aucune rÃ©gression sur desktop.
- **Todo List** :
  1. ContrÃ´ler chaque page (`index.html`, `projets/page-01` Ã  `page-09`, et `projet-09-frostbite.html`) en Ã©mulation mobile dans le navigateur (DevTools, 320/375/650 px) â€” le CSS seul ne peut pas Ãªtre validÃ© par un build.
  2. Rechercher dans les pages tout autre Ã©lÃ©ment Ã  largeur fixe (`grep` sur `width:`, `<pre>`, iframes).
  3. VÃ©rifier le mode sombre et la largeur desktop (> 900 px) inchangÃ©e.
- **Relevant Context** : toutes les pages de `projets/` ; le dÃ©pÃ´t n'a pas de suite de tests automatisÃ©s identifiÃ©e.
- **Status** : [x] done


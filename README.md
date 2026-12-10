# Atelier Pierre Versace, site web

Site statique (HTML/CSS, aucun framework, aucune étape de build), prêt pour Netlify via GitHub.

## Mise en ligne (prévisualisation client)

1. Crée un dépôt GitHub et pousse **le contenu de ce dossier** à la racine du dépôt.
2. Dans Netlify : *Add new site › Import an existing project › GitHub*, choisis le dépôt.
   - Build command : *(vide)*
   - Publish directory : `.` (déjà défini dans `netlify.toml`)
3. Netlify donne une URL du type `https://nom-du-site.netlify.app` : c'est le lien à envoyer au client.
4. Formulaire : dans Netlify, *Forms* doit afficher le formulaire **contact** après le premier déploiement. Active *Form notifications › Email notification* vers l'adresse du client (ou la tienne pendant la préview).

Pendant la préview, le site est **non indexé** (en-tête `X-Robots-Tag: noindex` dans `netlify.toml`), pour éviter que Google indexe l'URL temporaire.

## Mise à jour d'un site déjà en ligne

Remplace tout le contenu du dépôt par celui de ce dossier (les anciennes images ont été renommées : supprime l'ancien dossier `assets/img/` avant de copier), puis pousse sur GitHub. Netlify redéploie automatiquement.

## Passage en production (vrai nom de domaine)

- [ ] Netlify › *Domain management* : ajouter le domaine, DNS, HTTPS.
- [ ] `netlify.toml` : **supprimer le bloc « PRÉVISUALISATION CLIENT »** (noindex).
- [ ] Vérifier le domaine : les URLs canoniques, `sitemap.xml`, `robots.txt`, `llms.txt` et les données structurées utilisent `https://www.atelierpierreversace.com`. Si le domaine final est différent, me le dire pour régénérer.
- [ ] Google Search Console + Bing Webmaster Tools : valider le domaine, soumettre `/sitemap.xml`.
- [ ] Fiche Google Business Profile : même nom, adresse et téléphone que sur le site.
- [ ] Ajouter les liens des réseaux sociaux de l'atelier (champ `sameAs` des données structurées).
- [ ] **Mentions légales et politique de confidentialité** : obligatoires en France (LCEN / RGPD), à créer avec les informations légales du client (raison sociale, SIRET, hébergeur, responsable de publication).

## Photos

Toutes les photos sont les originaux fournis (version du 10 décembre 2026), placés selon le PDF « Site complet ».

Ces photos ont été reçues en petite taille et peuvent manquer de netteté sur grand écran. Les fichiers d'origine en haute définition amélioreraient le rendu :

| Page | Photo | Taille reçue |
|---|---|---|
| Réalisations | La Colombe d'Or, Saint-Paul de Vence | 564 × 703 px |
| Réalisations | Salle voûtée, tomettes | 597 × 810 px |
| Applications | Salle de bain, carreaux bleus | 750 × 1125 px |
| Applications | Escalier, carreaux arcades (hero) | 672 × 1098 px |
| Matières | Terre cuite, Grès, Céramique émaillée, Lave émaillée | 580 à 930 px de large |
| Réalisations / Accueil | Bassin en bord de mer | 1199 × 815 px |

## Contenu du dossier

- `index.html`, `realisations/`, `applications/`, `matieres/`, `couleurs/`, `atelier/`, `contact/` : les 7 pages (URLs propres)
- `merci/` : page de confirmation du formulaire (non indexée) · `404.html`
- `assets/css/site.css` · `assets/js/main.js` (menu mobile) · `assets/fonts/` (Poppins et Montserrat auto-hébergées, sans Google Fonts : conforme RGPD) · `assets/img/` (WebP responsive aux noms descriptifs, logos)
- SEO / AEO / GEO : `sitemap.xml`, `robots.txt` (moteurs IA autorisés), `llms.txt` (fiche de l'atelier pour les IA), données structurées schema.org sur chaque page (LocalBusiness, WebSite, WebPage, BreadcrumbList), balises Open Graph et image de partage `assets/img/og-atelier-pierre-versace.jpg`
- `favicon.ico`, icônes, `site.webmanifest`
- `netlify.toml` : en-têtes de sécurité, cache, noindex de préview

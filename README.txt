====================================================================
  IA & MÉTIERS — Mini-projet Programmation Web 1 (2026-2027)
====================================================================

THÈME : L'impact de l'Intelligence Artificielle sur les métiers

--------------------------------------------------------------------
STRUCTURE DU PROJET
--------------------------------------------------------------------

projet-ia/
│
├── index.html              → Page principale d'accueil du site
├── disparition.html        → Page : Métiers en voie de disparition
├── transformation.html     → Page : Métiers en transformation
├── emergents.html          → Page : Métiers émergents
│
├── css/
│   ├── style-index.css     → Feuille de style de la page d'accueil
│   └── style-categories.css→ Feuille de style commune aux 3 catégories
│
├── images/                 → Dossier pour les images du site
│   (ajouter ici les images utilisées dans les pages)
│
├── rapport/
│   └── rapport-projet.docx → Rapport universitaire du projet
│
└── README.txt              → Ce fichier

--------------------------------------------------------------------
COMMENT OUVRIR LE SITE
--------------------------------------------------------------------

1. Ouvrir le fichier "index.html" dans un navigateur web
   (double-clic ou clic droit → Ouvrir avec → Navigateur)

2. La page d'accueil s'affiche avec le menu de navigation

3. Cliquer sur les liens du menu pour accéder aux trois catégories

--------------------------------------------------------------------
TECHNOLOGIES UTILISÉES
--------------------------------------------------------------------

- HTML5 (balises sémantiques : header, nav, main, section,
         article, aside, footer)
- CSS3 (Flexbox, media queries, animations @keyframes,
         transitions, variables CSS)
- Aucun JavaScript
- Aucun framework CSS (pas de Bootstrap, pas de Tailwind)
- Aucune base de données

--------------------------------------------------------------------
FONCTIONNALITÉS DU SITE
--------------------------------------------------------------------

PAGE D'ACCUEIL (index.html) :
  - En-tête avec logo et titre animé
  - Menu de navigation vers les 3 catégories
  - 4 articles de présentation de l'IA
  - Tableau récapitulatif des 3 catégories avec liens
  - Footer avec sources officielles

PAGES DE CATÉGORIES (disparition, transformation, emergents) :
  - En-tête coloré par catégorie (rouge / bleu / vert)
  - Menu de navigation avec ancres internes (#)
  - Section Présentation : 2 articles sur les technologies
  - Section Liste des métiers : 4 cartes de métiers détaillées
  - Section Compétences / Reconversion
  - Aside avec vidéo YouTube intégrée (iframe)
  - Footer avec liens spécialisés

--------------------------------------------------------------------
DESIGN ET CSS
--------------------------------------------------------------------

Couleurs principales :
  - Bleu foncé (#1e3a6e) : couleur principale
  - Violet (#7b2d8b) : couleur secondaire
  - Rouge (#c0392b) : catégorie disparition
  - Bleu moyen (#2980b9) : catégorie transformation
  - Vert (#27ae60) : catégorie émergents

Techniques CSS utilisées :
  - Variables CSS (:root)
  - Flexbox (layout principal, navigation, cartes)
  - Media queries (tablettes < 900px, mobiles < 600px)
  - Animations @keyframes (apparition, rotation, pulsation)
  - Transitions (hover sur liens, cartes, boutons)
  - Transformations CSS (translateY, scale au survol)

--------------------------------------------------------------------
VIDÉOS YOUTUBE — NOTE IMPORTANTE
--------------------------------------------------------------------

Les vidéos YouTube intégrées dans l'aside de chaque page peuvent
nécessiter une mise à jour selon leur disponibilité.

Pour remplacer une vidéo :
1. Chercher une vidéo pertinente sur YouTube
2. Cliquer sur "Partager" → "Intégrer"
3. Copier l'ID de la vidéo (les lettres après "embed/")
4. Remplacer l'ID dans le fichier HTML correspondant

--------------------------------------------------------------------
SOURCES ET RÉFÉRENCES
--------------------------------------------------------------------

- Organisation Internationale du Travail (OIT) : www.ilo.org
- World Economic Forum (WEF) : www.weforum.org
- OCDE : www.oecd.org
- France Travail : www.francetravail.fr
- McKinsey Global Institute : www.mckinsey.com
- UNESCO : www.unesco.org/fr/artificial-intelligence
- AI Act (UE) : digital-strategy.ec.europa.eu

--------------------------------------------------------------------
INFORMATIONS SUR LES ÉTUDIANTS
--------------------------------------------------------------------

Nom       : ___________________________
Prénom    : ___________________________
Email     : ___________________________
Groupe    : ___________________________

Date de remise : 6 décembre 2026

====================================================================

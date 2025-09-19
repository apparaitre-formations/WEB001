## Exercice 4 – Cas pratique : blog accessible & responsive

**Sujet :**
À partir des travaux réalisés sur les modules 1 et 2, construire une page de blog complète et accessible. Un point de départ (`site.html`, `site.css`) est fourni : il reprend la structure HTML initiale avec les styles de base. Votre objectif est de finaliser l’habillage en respectant les bonnes pratiques (landmarks, formulaires, contrastes, responsive, interactions clavier).

### Livrable attendu
- Page HTML unique (`site.html`) respectant :
  - Landmarks ARIA cohérents (`header`, `nav`, `main`, `aside`, `footer`, rôles complémentaires si besoin).
  - Formulaire de contact accessible (labels, messages erreurs, focus, feedback success, attributs ARIA).
  - Cartes de recettes enrichies (titres explicites, descriptions, boutons ou liens actionnables).
  - Contenu secondaire clairement identifié (ex. `aria-labelledby`).
- Feuille de styles (`site.css`) :
  - Mise en page responsive : Desktop 2/3–1/3, tablette 1/2–1/2, mobile 1/1.
  - Mise en avant du focus clavier, contrastes AA, animation douce sur interactions.
  - Respect des préférences utilisateur (`prefers-reduced-motion` si animation).
- Un fichier `audit.md` listant au minimum 5 vérifications effectuées (checklist personnelle) + 3 questions type quiz pour valider la compréhension.

### Étapes suggérées
1. Cartographier les zones de la page et poser les landmarks.
2. Reprendre les styles du module 2 et les adapter vers un layout responsive.
3. Tester contrastes et lisibilité (outil Lighthouse ou DevTools).
4. Vérifier le parcours clavier complet (tabulation + shift+tab).
5. Renseigner `audit.md` avec les huit points demandés.

**Compétences visées :**
- Synthèse HTML/CSS + accessibilité
- Mise en page responsive (Flexbox / Grid)
- Application des bonnes pratiques OPQUAST
- Capacité à formaliser un audit qualité

**Évaluation :**
- Respect des contraintes d’accessibilité
- Qualité visuelle et responsive
- Exhaustivité du mini-audit + quiz

**Durée indicative :** 90 minutes

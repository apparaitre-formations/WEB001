## Exercice 2 – Formulaire accessible & UX

**Sujet :**
Reprendre le formulaire de l’exercice 2 des modules précédents (ou le fichier `formulaire.html` fourni) et l’optimiser pour l’accessibilité et l’expérience utilisateur.

### Livrable attendu
- Associer systématiquement chaque champ à un label (`for` / `id`).
- Annoncer les champs obligatoires (`required`, `aria-required`, message d’aide).
- Prévoir un message d’erreur accessible (zone `role="alert"` ou `aria-live`).
- Ajouter des aides contextuelles (`aria-describedby`) lorsque nécessaire.
- Soigner l’ordre de tabulation et les styles focus (fichier `formulaire.css`).

### Étapes suggérées
1. Identifier les manques d’accessibilité dans le formulaire fourni.
2. Ajouter la structure et les attributs ARIA complémentaires.
3. Mettre en forme les états focus/success/error pour guider l’utilisateur.
4. Tester au clavier et avec un lecteur d’écran (NVDA ou VoiceOver).

**Compétences visées :**
- Accessibilité des formulaires HTML5
- Rôles, états et propriétés ARIA (`aria-describedby`, `aria-live`…)
- Design d’interaction (focus visible, messages d’erreur)

**Évaluation :**
- Exhaustivité des associations label/champ
- Pertinence des aides fournies
- Qualité de l’expérience clavier et lecteur d’écran

**Durée indicative :** 35 minutes

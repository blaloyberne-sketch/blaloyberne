# Portfolio — Commercial B2B

Site statique en un seul fichier `index.html` (aucune dépendance) prêt pour GitHub Pages.

## Mettre en ligne avec GitHub Pages

1. Créer un dépôt public sur GitHub, par exemple `portfolio`.
2. Pousser ces fichiers sur la branche `main`.
3. Dans le dépôt : **Settings → Pages → Build and deployment**, choisir
   **Deploy from a branch**, branche `main`, dossier `/ (root)`.
4. Après une minute, le site est en ligne à
   `https://<votre-pseudo>.github.io/portfolio/`.

Astuce : si le dépôt s'appelle `<votre-pseudo>.github.io`, l'adresse devient
simplement `https://<votre-pseudo>.github.io`.

## Recevoir un mail quand un visiteur laisse son e-mail

La page d'accueil propose au visiteur de laisser son e-mail (facultatif).
Pour recevoir une notification à chaque fois :

1. Créer un compte gratuit sur https://formspree.io avec votre adresse e-mail.
2. Cliquer sur **New Form**, lui donner un nom (ex. « Visites portfolio »).
3. Copier l'identifiant du formulaire (l'URL ressemble à `https://formspree.io/f/abcdwxyz`).
4. Dans `index.html`, remplacer `VOTRE_ID` dans la ligne
   `const NOTIFY_URL = "https://formspree.io/f/VOTRE_ID";` par cet identifiant.

Formulaire actuellement branché : `mdegrabd`.

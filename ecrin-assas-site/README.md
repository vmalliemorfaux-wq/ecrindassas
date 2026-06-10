# L'Écrin d'Assas — Site vitrine

Site vitrine **statique** (un seul fichier `index.html`, tout est inclus : CSS, JS, polices et images).
Aucune dépendance, aucune installation, aucun build. Déployable tel quel.

## Voir le site en local

Double-clique simplement sur `index.html` : il s'ouvre dans ton navigateur.

## Mettre en ligne gratuitement avec GitHub Pages

1. Crée un dépôt sur GitHub (ex. `ecrin-assas`).
2. Envoie le contenu de ce dossier dans le dépôt :
   ```bash
   git init
   git add .
   git commit -m "Site L'Écrin d'Assas"
   git branch -M main
   git remote add origin https://github.com/TON-COMPTE/ecrin-assas.git
   git push -u origin main
   ```
3. Sur GitHub : **Settings → Pages → Build and deployment**
   - Source : **Deploy from a branch**
   - Branch : **main** / dossier **/ (root)** → **Save**
4. Au bout d'une minute, le site est en ligne à l'adresse :
   `https://TON-COMPTE.github.io/ecrin-assas/`

> Le fichier `.nojekyll` (vide) est présent pour que GitHub serve le site tel quel,
> sans le traitement Jekyll par défaut.

## Mettre un nom de domaine personnalisé (optionnel)

Dans **Settings → Pages → Custom domain**, saisis ton domaine (ex. `lecrin-assas.fr`),
puis configure chez ton registrar un enregistrement `CNAME` vers `TON-COMPTE.github.io`.

## Modifier le site

Tout est dans `index.html`. Ouvre-le avec un éditeur de texte (VS Code) pour changer
les textes, couleurs ou images.

---

*Réalisation : Valentin Mallié-Morfaux — développeur web freelance, Hérault (34).*

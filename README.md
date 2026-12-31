# Simulation de projet immobilier (page web)

Version web du classeur Excel « Simulation projet immobilier » : paramètres du projet, simulation du prêt
(mensualité, assurance, garantie, TAEG, tableau d'amortissement), comparaison des durées, leviers d'optimisation
et sources à vérifier.

- **Page unique, sans dépendance** : `site/index.html` (HTML + CSS + JavaScript, aucun appel réseau).
- **Aucune donnée envoyée** : les calculs se font dans le navigateur ; les saisies restent dans le stockage local
  du navigateur de chaque visiteur.
- **Valeurs par défaut = exemples génériques**. Modifiez l'objet `DEFAULTS` en haut du script de `site/index.html`
  pour les adapter. Ne publiez pas de données personnelles réelles (revenus, adresse, prix d'un bien identifiable)
  dans un dépôt public.

## Contenu du dépôt

```
site/index.html                    La page (à publier)
site/.nojekyll                     Désactive Jekyll sur GitHub Pages
.github/workflows/pages.yml        Déploiement automatique sur GitHub Pages
.gitignore                         Exclut xlsx, pdf, images, .env (fichiers personnels)
README.md                          Ce fichier
```

## Publier sur GitHub Pages

1. **Créer un dépôt vide** sur GitHub (par exemple `simulation-immobilier`), sans README ni .gitignore.
   - Dépôt **public** : la page est visible par tous (le plus simple, gratuit).
   - Dépôt **privé** : GitHub Pages n'est disponible que sur certaines offres payantes.
2. **Initialiser et pousser** depuis ce dossier :

   ```powershell
   git init -b main
   git add .
   git commit -m "Ajout de la simulation immobilière"
   git remote add origin https://github.com/<votre-compte>/simulation-immobilier.git
   git push -u origin main
   ```

3. **Activer Pages** : dans le dépôt, *Settings → Pages → Build and deployment → Source : GitHub Actions*.
4. **Attendre le déploiement** : onglet *Actions*, workflow « Deploy to GitHub Pages » (environ 1 minute).
5. **Ouvrir la page** : `https://<votre-compte>.github.io/simulation-immobilier/`

Chaque `git push` sur `main` redéploie la page.

## Tester en local

Ouvrez simplement `site/index.html` dans un navigateur (double-clic).

## Limites

- Estimations indicatives : seuls la fiche d'information standardisée (FISE) et l'offre de prêt de la banque font foi.
- Les taux, seuils (HCSF, taux d'usure) et frais changent : vérifiez-les dans l'onglet « Sources ».
- La page contient `noindex, nofollow` pour limiter l'indexation par les moteurs de recherche ; ce n'est pas une
  protection d'accès.

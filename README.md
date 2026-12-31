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

## Application Android (APK)

Le dossier `android/` contient une enveloppe Android (WebView) qui embarque `site/index.html` : la même page,
hors ligne, sans aucune permission (pas d'accès Internet). L'APK est **compilé par GitHub**, rien à installer sur le PC.

- **Compilation** : workflow « Build Android APK » (`.github/workflows/android.yml`), à chaque push sur `main`,
  à la demande (*Actions → Build Android APK → Run workflow*) ou lors d'un tag `v*`.
- **Récupérer l'APK** : *Actions →* dernière exécution *→ Artifacts → simulation-immo-apk* (zip contenant `app-debug.apk`).
  Avec un tag, l'APK est aussi publié dans *Releases* :

  ```powershell
  git tag v1.0
  git push origin v1.0
  ```

- **Installer** : copiez l'APK sur le téléphone, ouvrez-le, autorisez l'installation depuis cette source
  (« sources inconnues » pour l'application qui l'ouvre). Android 8.0 minimum. Play Protect peut afficher un avertissement
  (application hors Play Store).
- **Données** : vos saisies sont conservées dans l'application (sauvegarde Android désactivée) ; désinstaller l'application
  les efface. Les liens de l'onglet « Sources » s'ouvrent dans le navigateur du téléphone.
- **Mises à jour** : l'APK « debug » est signé avec une clé de débogage différente à chaque compilation ; Android refuse alors
  de mettre à jour l'application installée : désinstallez puis installez la nouvelle version (notez vos paramètres avant).
  Pour des mises à jour directes, définissez une clé de signature stable dans *Settings → Secrets and variables → Actions* :
  `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`
  (le workflow produit alors un APK « release » signé). Ne publiez jamais le fichier de clé.
- **Si la compilation échoue** : ouvrez les journaux de l'exécution dans l'onglet *Actions* et transmettez le message d'erreur.

## Limites

- Estimations indicatives : seuls la fiche d'information standardisée (FISE) et l'offre de prêt de la banque font foi.
- Les taux, seuils (HCSF, taux d'usure) et frais changent : vérifiez-les dans l'onglet « Sources ».
- La page contient `noindex, nofollow` pour limiter l'indexation par les moteurs de recherche ; ce n'est pas une
  protection d'accès.

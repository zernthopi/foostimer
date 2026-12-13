# Timer babyfoot

Minuteur d'entraînement de baby-foot, en une seule page web (HTML, CSS et JavaScript, sans dépendance ni build).

- 4 modes : avant (3 barres), demis (5 barres), arrière attaque (2 barres), arrière passe (2 → 5 barres)
- Boucle avec délai de placement de la balle réglable
- Tick sonore et comptage des secondes à voix haute
- Banque de tirs modifiable par mode, avec poids de probabilité
- Distribution temporelle du call dessinée au doigt (ou gaussienne µ / σ)
- Annonce du tir au début ou au moment du call, temps annoncé à l'avance ou non
- Possession limitée à 15 s
- Installable sur l'écran d'accueil et utilisable hors ligne

Les réglages sont enregistrés dans le navigateur (localStorage).

## Mise en ligne sur GitHub Pages

```bash
git init
git add .
git commit -m "Timer babyfoot"
git branch -M main
git remote add origin git@github.com:<utilisateur>/timer-babyfoot.git
git push -u origin main
```

Puis sur GitHub : **Settings → Pages → Build and deployment → Source : Deploy from a branch**, branche `main`, dossier `/ (root)`.
L'appli sera disponible à `https://<utilisateur>.github.io/timer-babyfoot/`.

## Mise à jour

Après une modification de `index.html`, changer `VERSION` dans `sw.js` (par exemple `timer-bf-v2`) pour que les téléphones récupèrent la nouvelle version.

## Test en local

```bash
python3 -m http.server 8000
```

puis ouvrir `http://localhost:8000`.

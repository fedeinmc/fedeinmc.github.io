# Blog de Fede

Blog technique minimaliste propulsé par Jekyll et GitHub Pages.

## Publier un article

1. Créer un fichier dans `_posts/` :

   ```
   _posts/2026-12-02-mon-article.md
   ```

2. Ajouter l'en-tête :

   ```yaml
   ---
   layout: post
   title: "Mon titre"
   date: 2026-12-02
   tags: [python, docker]
   ---
   ```

3. Écrire en Markdown, puis `git push`. C'est tout.

## Photo de profil

Remplacer `assets/img/profile.jpg` par ta photo (carrée de préférence).

## Lancer en local

```bash
bundle install
bundle exec jekyll serve
```

Puis ouvrir `http://localhost:4000`.

## Déployer

1. Créer un repo GitHub (public ou privé)
2. Pousser ce dossier
3. Dans **Settings → Pages**, choisir la branche `main` comme source
4. Le site sera disponible à `https://<ton-user>.github.io/<nom-du-repo>/`

Pour un domaine personnalisé, ajouter un fichier `CNAME` avec le domaine.

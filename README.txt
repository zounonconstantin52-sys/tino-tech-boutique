TINO-TECH V18 — correction stockage Netlify

- Utilise le store Netlify Blobs du site automatiquement, sans dépendre de SITE_ID/NETLIFY_AUTH_TOKEN personnalisés.
- Conserve le nom du store "tino-tech-boutique" pour retrouver les données déjà enregistrées sur ce site.
- Ne réinitialise les produits que si la clé "products" n'existe réellement pas dans le store.
- ADMIN_PASSWORD reste la variable Netlify utilisée pour l'administration.
- Aucun secret n'est inclus dans les fichiers du site.

Important : avant de déployer, vérifier dans Netlify > Project configuration > Environment variables que ADMIN_PASSWORD existe et que sa valeur est celle attendue. Ne pas supprimer le store ni les données Blobs.

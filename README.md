# Fil génératif — projet pédagogique ISEG (cas pratique 2, équipe A)

Blog d'exercice sur l'IA générative en entreprise, réalisé par Besarioni et Mathilde dans le cadre du cours « Être visible dans les résultats des IA génératives ».

Ce site est un bac à sable : il n'est pas destiné à être indexé.

- `public/` : site statique publié sur Vercel (HTML lisible sans JavaScript).
- `vercel.json` : en-tête `X-Robots-Tag: noindex, nofollow` sur toutes les réponses.
- `public/robots.txt` : `Disallow: /` pour tous les robots.
- Chaque page porte aussi `<meta name="robots" content="noindex, nofollow">` et le bandeau « Projet pédagogique ISEG ».
- `automation/` : veille automatisée (flux RSS → modèle Gemini → proposition de brief dans `file_attente.csv`, statut « à valider »). Le journal des exécutions est dans `journal.csv`.
- `.github/workflows/veille.yml` : exécution manuelle ou hebdomadaire de la veille. La clé du modèle est stockée dans le secret `GEMINI_API_KEY`.

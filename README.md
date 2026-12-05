# Chez Nini — hébergement

Ce dépôt ne sert qu'à **héberger** l'appli d'inventaire de Neela, pour l'ouvrir depuis
l'iPhone et l'ajouter à l'écran d'accueil. Ce n'est pas le dépôt de développement.

| Fichier | Rôle |
|---|---|
| `index.html` | L'appli entière : un seul fichier HTML autonome (CSS, JS et icône embarqués). |
| `robots.txt` | Interdit l'indexation par les moteurs de recherche. |
| `.nojekyll` | Demande à GitHub Pages de servir les fichiers tels quels. |
| `.gitignore` | Empêche de publier par mégarde une sauvegarde (`*.json`, `stock-*`, `chez-nini-*`). |

## Source

Le fichier maître versionné (`neela-s-business-vX.Y.html`) vit dans le dossier de travail
local du projet, avec son `CONTEXTE.md`, sa spec et ses versions archivées dans `Old/`.

## Mettre à jour

Depuis le dossier du projet :

```bash
python3 preparer-deploiement.py
cd Deploiement && git add -A && git commit -m "Chez Nini vX.Y" && git push
```

Le script scelle l'empreinte de sécurité (CSP), passe trois contrôles automatiques
(sécurité, règles métier, cohérence de `CONTEXTE.md`) — un seul échec et rien n'est copié —,
puis recopie la dernière version en `index.html`, sans ses commentaires (historique interne, notes de travail). Après le push, vérifier le titre
réellement servi par le site avant d'annoncer la mise en ligne.

## À ne pas faire

**Ne changer ni de compte GitHub, ni le nom du dépôt une fois l'appli installée chez Neela.**
Les données sont stockées par l'iPhone sous l'origine `https://mutehard.github.io` et l'icône
pointe vers `/neela-s-business/` : un autre compte afficherait une appli vide, un autre nom
laisserait une icône morte.

Aucune donnée ni clé API ne se trouve dans ce dépôt : elles restent sur l'iPhone.

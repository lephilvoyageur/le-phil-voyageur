# Site du Phil Voyageur (GitHub Pages, gratuit)

Petit site public exigé par TikTok, Meta et Google pour les applis développeur : présentation, politique de
confidentialité, conditions d'utilisation, et `retour.html`, la page de retour de connexion qui renvoie vers le PC
(`npm run connecter`). Il ne contient aucune clé ni aucun jeton.

| Page | Sert à |
| --- | --- |
| `index.html` | Page d'accueil (« Website URL » ou « Homepage » des applis) |
| `confidentialite.html` | « Privacy Policy URL » (TikTok, Meta, Google) |
| `conditions.html` | « Terms of Service URL » (TikTok, Meta, Google) |
| `retour.html` | « Redirect URI » de TikTok et de Meta (« Valid OAuth Redirect URIs ») |

## Mise en ligne (une fois)

1. Adresse de contact (exigée par les réseaux) : déjà mise dans `index.html`, `confidentialite.html` et
   `conditions.html`.
2. Sur github.com, avec le compte du studio (`lephilvoyageur`) : créer un dépôt **public** nommé `le-phil-voyageur`.
3. Dans le dépôt : « Add file » → « Upload files », déposer tout le contenu de ce dossier (`images/` compris, sans
   ce README si on préfère), puis « Commit changes ».
4. « Settings » → « Pages » → « Deploy from a branch », branche `main`, dossier `/ (root)`, « Save ». Le site
   apparaît en une à deux minutes à `https://lephilvoyageur.github.io/le-phil-voyageur/`.
5. `commun/config.json` → `publication.siteRetour` est déjà rempli avec
   `https://lephilvoyageur.github.io/le-phil-voyageur/retour.html`.
6. Vérifier : `npm run connecter -- meta relations --essai` ne doit plus signaler le site.

## Vérifications demandées par les réseaux

- **TikTok** (vérification d'adresse) : TikTok fournit un fichier `tiktok….txt` ; le déposer à la racine du dépôt,
  puis valider dans la console TikTok.
- **Google** (écran de consentement) : le domaine `lephilvoyageur.github.io` se vérifie dans Google Search Console
  (méthode « fichier HTML » : déposer le fichier fourni à la racine du dépôt).
- **Meta** : indiquer l'adresse de `confidentialite.html` et de `conditions.html` dans les réglages de base de l'appli.

Si le port de retour change (`publication.portRetour`), changer aussi `PORT` dans `retour.html`.

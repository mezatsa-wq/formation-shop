FormaShop

> **La marketplace digitale dédiée à l’apprentissage, aux produits et aux opportunités.**

FormaShop est une plateforme web qui rassemble, au sein d’un même espace, des formations en ligne, des produits proposés par des vendeurs et des ressources/documentations. Elle vise à faciliter l’accès aux contenus, la découverte des offres, les achats et la gestion des activités des apprenants, formateurs et vendeurs.

🌐 Plateforme : https://formashop.pythonanywhere.com/

────────

✨ Présentation

FormaShop dépasse le modèle d’un simple site vitrine. Il s’agit d’une marketplace numérique multi-services, avec des espaces et des fonctionnalités conçus pour différents profils d’utilisateurs :

• Apprenants et clients : découvrir des formations et des produits, gérer leurs commandes et accéder à leurs contenus.
• Formateurs : proposer des formations et gérer leur activité de formation.
• Vendeurs : mettre en ligne leurs produits et suivre leur activité commerciale.
• Administration : gérer et superviser les utilisateurs, contenus et activités de la plateforme.

🚀 Fonctionnalités

🎓 Formation en ligne

• Catalogue de formations.
• Consultation des détails d’une formation.
• Espace de suivi des formations et d’apprentissage.
• Parcours dédié aux formateurs et création de formations, selon les permissions disponibles.

🛍️ Marketplace de produits

• Catalogue et découverte de produits.
• Pages détaillées des produits.
• Espace vendeur pour publier et gérer les offres.
• Mise en avant de certains produits.

🛒 Commandes et achats

• Panier et parcours de commande.
• Suivi des commandes.
• Pages de confirmation et de gestion des états de paiement.
• Historique et espaces de gestion des commandes.

👤 Comptes et profils

• Gestion de compte et profil utilisateur.
• Formulaires et processus de candidature pour devenir formateur ou vendeur.
• Espaces dédiés selon le rôle de l’utilisateur.

🪙 Système de tokens

• Portefeuille de tokens et fonctionnalités associées.
• Mécanismes de récompense quotidienne et d’utilisation des tokens pour certains contenus ou services, selon les règles de la plateforme.

🔔 Notifications

• Notifications liées à l’activité et aux commandes.
• Notifications web push sur les appareils compatibles, lorsque l’utilisateur les active.

📱 Expérience mobile et PWA

• Interface responsive pensée pour les téléphones, tablettes et ordinateurs.
• Expérience de navigation adaptée aux usages mobiles.
• Fonctionnalités PWA et notifications push selon la compatibilité du navigateur et de l’appareil.

🧰 Technologies

|Technologie            |Utilisation                                                                         |
|-----------------------|------------------------------------------------------------------------------------|
|Python                 |Langage principal                                                                   |
|Django                 |Framework web et logique applicative                                                |
|HTML / CSS / JavaScript|Interface utilisateur                                                               |
|SQLite                 |Base de données utilisée dans l’environnement de développement (selon configuration)|
|WhiteNoise             |Gestion et distribution des fichiers statiques                                      |
|Web Push / `pywebpush` |Notifications push web                                                              |
|Gunicorn               |Serveur WSGI                                                                        |
|PythonAnywhere         |Hébergement actuel                                                                  |

> La configuration de base de données et des services peut varier selon l’environnement.

🗂️ Organisation du projet

La structure générale repose sur des applications Django séparées par domaines fonctionnels, notamment :

• accounts/ — comptes, profils, candidatures, portefeuilles et notifications.
• products/ — gestion des produits et fonctions associées aux vendeurs.
• config/ — configuration Django, routes globales, templates et ressources statiques.
• courses/, orders/, cart/, documents/ — domaines fonctionnels présents selon l’organisation du projet.

Les templates, migrations et ressources statiques sont organisés autour des applications et du dossier de configuration.

⚙️ Installation en local

1. Prérequis

• Python 3.10+ (version à adapter à votre environnement)
• Git
• pip

2. Cloner le dépôt

git clone https://github.com/mezatsa-wq/formation-shop.git
cd formation-shop

3. Créer un environnement virtuel

Windows PowerShell :

python -m venv .venv
.\.venv\Scripts\Activate.ps1

Linux / macOS :

python3 -m venv .venv
source .venv/bin/activate

4. Installer les dépendances

pip install -r requirements.txt

5. Configurer l’environnement

Avant de lancer le projet, vérifiez les paramètres dans config/settings.py.

En production, ne placez pas de secrets (clé Django, identifiants, clés de paiement ou secrets push) dans le dépôt. Utilisez des variables d’environnement et configurez les paramètres propres à votre hébergement.

6. Appliquer les migrations

python manage.py migrate

7. Créer un compte administrateur

python manage.py createsuperuser

8. Lancer le serveur de développement

python manage.py runserver

Ouvrez ensuite :

http://127.0.0.1:8000/

📦 Fichiers statiques

En production, si la configuration utilise collectstatic et WhiteNoise :

python manage.py collectstatic --noinput

Vérifiez la configuration des fichiers statiques (STATIC_URL, STATIC_ROOT, STORAGES ou les paramètres de stockage utilisés) avant le déploiement.

🌍 Déploiement

FormaShop est actuellement hébergé sur PythonAnywhere.

Une mise à jour classique doit être effectuée avec précaution :

1. Sauvegarder les fichiers importants et la base de données de production.
2. Récupérer les changements du dépôt.
3. Installer les éventuelles dépendances.
4. Appliquer les migrations uniquement si elles sont nécessaires.
5. Collecter les fichiers statiques.
6. Vérifier les logs et effectuer des tests fonctionnels.
7. Recharger l’application.

Exemple de commandes (à adapter à la configuration réelle du serveur) :

git pull origin main
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic --noinput

> **Important :** ne remplacez jamais la base de données de production par une copie issue d’un environnement local ou d’une archive sans procédure de sauvegarde et de migration adaptée.

🔐 Sécurité et bonnes pratiques

• Garder les secrets et clés privées hors du dépôt Git.
• Utiliser DEBUG=False en production.
• Configurer correctement ALLOWED_HOSTS, HTTPS et les cookies sécurisés.
• Sauvegarder régulièrement la base de données et les médias.
• Vérifier les permissions et les accès aux espaces vendeurs, formateurs et administrateurs.
• Tester les migrations et les changements avant leur mise en production.

🧭 Vision

FormaShop ambitionne de créer un écosystème numérique accessible dans lequel l’apprentissage, la vente de produits et les services numériques peuvent coexister. La plateforme évolue progressivement vers une expérience mobile, moderne, sécurisée et adaptée aux besoins de sa communauté.

📬 Contact et contribution

Pour les retours, suggestions et contributions, veuillez ouvrir une issue ou une pull request sur le dépôt GitHub :

GitHub : https://github.com/mezatsa-wq/formation-shop

────────

<p align="center">
  <strong>FormaShop — Apprendre. Découvrir. Évoluer.</strong>
</p>

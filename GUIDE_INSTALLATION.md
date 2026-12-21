# GestionNotes — Guide d'installation (avoir le même rendu)

Le projet est une application **Laravel** qui utilise une base de données **MySQL** (`gestion_notes_uahb`).
La base n'est pas incluse dans le dossier du projet : il faut la recréer sur ton poste, puis la relier au projet via le fichier `.env`.

**Tu dois avoir reçu :**
1. le dossier `GestionNotes` (le projet) ;
2. le fichier **`gestion_notes_uahb.sql`** (export de la base, avec toutes les données) ;
3. le dossier **`storage/app/private`** s'il y a des feuilles de notes scannées ou des photos de profil (déjà dans le projet si copié tel quel).

---

## 1. Prérequis

- **PHP 8.3 ou plus** avec les extensions `pdo_mysql`, `mbstring`, `zip`, `openssl`, `fileinfo`
- **Composer**
- **MySQL ou MariaDB** (le plus simple : installer **XAMPP** ou **Laragon**, qui incluent PHP + MySQL + phpMyAdmin)
- **Une connexion internet** : les styles (Tailwind), les polices et les icônes sont chargés depuis internet. Sans connexion, la mise en page sera cassée.

> Il n'y a **pas besoin de `npm`** : rien à compiler côté front.

Vérifier : `php -v` (doit afficher 8.3+) puis `composer -V`.

## 2. Mettre le projet en place

1. Copie le dossier `GestionNotes` à un endroit simple, par ex. `C:\projets\GestionNotes` (évite les accents et espaces dans le chemin).
2. Ouvre un terminal **dans ce dossier**, puis :

```bash
composer install
```

## 3. Créer la base de données

1. Démarre **MySQL** (panneau XAMPP ou Laragon → *Start*).
2. Ouvre **phpMyAdmin** (`http://localhost/phpmyadmin`) → *Nouvelle base de données*.
3. Nom : **`gestion_notes_uahb`**, interclassement : **`utf8mb4_unicode_ci`** → *Créer*.

## 4. Relier le projet à la base (fichier `.env`)

À la racine du projet, le fichier `.env` doit contenir ces lignes. Si le fichier n'existe pas, copie `.env.example` en `.env` puis modifie-le.

```env
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=gestion_notes_uahb
DB_USERNAME=root
DB_PASSWORD=
```

- `DB_PASSWORD` est vide par défaut avec XAMPP/Laragon. Mets ton mot de passe MySQL si tu en as un.
- ⚠️ Dans `.env.example`, `DB_CONNECTION` vaut `sqlite` : si tu ne le changes pas en `mysql`, l'application sera vide et affichera des erreurs « no such table ».
- **`APP_KEY` :** garde celle du `.env` que tu as reçu. Elle sert à déchiffrer la double authentification (2FA) des comptes. Si le `.env` n'a pas de `APP_KEY`, demande-la à l'expéditeur (ne lance `php artisan key:generate` que si tu n'as pas besoin des comptes existants avec 2FA).

## 5. Importer les données

**Avec phpMyAdmin :** clique sur la base `gestion_notes_uahb` → onglet *Importer* → choisis `gestion_notes_uahb.sql` → *Importer*.

**Ou en ligne de commande :**

```bash
mysql -u root -p gestion_notes_uahb < gestion_notes_uahb.sql
```

Ensuite, mets la base à jour. Cette commande est sans danger : elle n'ajoute que les tables manquantes, comme la table `journal_audits` du journal d'audit, sans toucher aux données.

```bash
php artisan migrate
php artisan migrate:status
```

> ⛔ Ne lance **jamais** `php artisan migrate:fresh` ni `php artisan db:seed` après l'import : cela effacerait ou écraserait les données.

## 6. Fichiers téléversés (scans et avatars)

Les feuilles de notes scannées et les photos de profil ne sont pas dans la base : elles sont dans `storage/app/private/`. Vérifie que ce dossier a été copié avec le projet (sous-dossiers `feuilles-notes` et `avatars`). Sinon les scans et les avatars apparaîtront comme introuvables.

## 7. Lancer l'application

```bash
php artisan config:clear
php artisan view:clear
php artisan cache:clear
php artisan serve
```

Ouvre **http://localhost:8000** et connecte-toi avec les identifiants fournis par l'expéditeur.

---

## Variante : démarrer avec une base vide (sans le fichier .sql)

À utiliser seulement si tu n'as pas reçu le `.sql`. Tu n'auras **pas** les mêmes données.

```bash
php artisan migrate
php artisan db:seed
```

- Le seeder ne crée que les **départements** et les **filières**.
- Les modules, niveaux, étudiants et notes sont à ajouter toi-même (les modules peuvent s'importer en CSV depuis la page *Modules*).
- Crée un compte sur `/inscription` : **le tout premier compte créé devient Administrateur**.

---

## Problèmes fréquents

| Message / symptôme | Solution |
|---|---|
| `could not find driver` | Active `extension=pdo_mysql` dans `php.ini`, puis relance le terminal. |
| `Class "ZipArchive" not found` | Active `extension=zip` dans `php.ini` (nécessaire pour l'exportation). |
| `SQLSTATE[HY000] [2002] Connection refused` | MySQL n'est pas démarré, ou le port n'est pas 3306. |
| `SQLSTATE[HY000] [1049] Unknown database` | La base `gestion_notes_uahb` n'a pas été créée (étape 3). |
| `Access denied for user 'root'` | Mets le bon mot de passe dans `DB_PASSWORD`. |
| `no such table: …` | `.env` est encore en `sqlite` → mets `DB_CONNECTION=mysql`, puis `php artisan config:clear`. |
| `vendor/autoload.php` introuvable | Lance `composer install`. |
| `DecryptException` / erreur à la connexion d'un compte avec 2FA | `APP_KEY` différente de celle de l'expéditeur. |
| Page sans style ni icônes | Pas de connexion internet (Tailwind, polices et icônes viennent de CDN). |
| `419 Page Expired` | Vide les cookies du site, puis réessaie. |
| Les modifs du `.env` ne sont pas prises en compte | `php artisan config:clear`. |

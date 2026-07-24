# SoutenancePro

**Auteur : GNANSA PAPISSI Essosssolam BRUNO**

Application web de gestion des soutenances de fin d'études, développée avec **Symfony 8** (PHP 8.4+).

SoutenancePro permet de centraliser la planification des soutenances : gestion des étudiants, des enseignants, des salles, constitution des jurys (président, rapporteur, examinateur) et suivi via des tableaux de bord adaptés à chaque rôle (administrateur / enseignant).

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Stack technique](#stack-technique)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Configuration](#configuration)
- [Lancer le projet](#lancer-le-projet)
- [Comptes de test](#comptes-de-test)
- [Structure du projet](#structure-du-projet)

---

## Fonctionnalités

**Espace public**
- Page d'accueil, page "À propos", formulaire de contact (avec carte de localisation)
- Authentification (connexion / déconnexion)

**Espace administrateur**
- Gestion des étudiants, enseignants et salles (CRUD complet)
- Planification des soutenances (date, heure, salle, jury)
- Tableau de bord avec statistiques globales
- Consultation des messages reçus via le formulaire de contact

**Espace enseignant**
- Tableau de bord personnel listant les soutenances où il intervient
- Visualisation de son rôle dans chaque soutenance (président / rapporteur / examinateur)

---

## Stack technique

| Composant | Technologie |
|---|---|
| Framework | Symfony 8.1 |
| Langage | PHP 8.4+ |
| Base de données | PostgreSQL |
| ORM | Doctrine ORM / Doctrine Migrations |
| Templating | Twig |
| Authentification | Symfony Security Bundle |
| Emails | Symfony Mailer |
| Frontend public | Template Skwela (Bootstrap 4) |
| Frontend admin | Bootstrap 5 + Bootstrap Icons |

---

## Prérequis

- PHP >= 8.4 avec les extensions `ctype`, `iconv`
- Composer
- PostgreSQL (>= 13)
- Symfony CLI (recommandé) — [symfony.com/download](https://symfony.com/download)

---

## Installation

1. **Cloner le dépôt**

```bash
git clone https://github.com/<ton-compte>/SoutenancePro.git
cd SoutenancePro
```

2. **Installer les dépendances PHP**

```bash
composer install
```

3. **Configurer les variables d'environnement**

Crée un fichier `.env.local` à la racine du projet (non versionné) en t'inspirant de `.env`, et renseigne tes propres valeurs :

```dotenv
DATABASE_URL="postgresql://USER:PASSWORD@127.0.0.1:5432/soutenancepro?serverVersion=16&charset=utf8"

# Optionnel : pour l'envoi d'emails depuis le formulaire de contact
MAILER_DSN=smtp://TON_EMAIL%40gmail.com:MOT_DE_PASSE_APPLICATION@smtp.gmail.com:587
```

> Pour Gmail, le mot de passe doit être un **mot de passe d'application** généré depuis ton compte Google (Sécurité → Mots de passe des applications), pas ton mot de passe habituel.

4. **Créer la base de données et exécuter les migrations**

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

---

## Lancer le projet

Avec le Symfony CLI :

```bash
symfony server:start
```

Ou avec le serveur PHP intégré :

```bash
php -S 127.0.0.1:8000 -t public
```

L'application est accessible sur **http://localhost:8000**.

---

## Comptes de test

Pour créer un compte administrateur ou enseignant, utilise la console Symfony ou l'interface d'inscription des utilisateurs (`/admin/users`) une fois connecté avec un premier compte créé manuellement en base.

---

## Structure du projet

```
src/
 ├── Controller/      Contrôleurs (Home, Dashboard, Etudiant, Enseignant, Salle, Soutenance, Message, Security...)
 ├── Entity/           Entités Doctrine (User, Etudiant, Enseignant, Salle, Soutenance, Message)
 └── Repository/       Repositories Doctrine

templates/
 ├── base.html.twig            Layout de l'espace authentifié (sidebar admin)
 ├── base_skwela.html.twig     Layout de l'espace public (template Skwela)
 ├── home/                     Pages publiques (accueil, à propos, contact)
 ├── dashboard/                Tableaux de bord (admin, enseignant)
 ├── etudiant/ enseignant/ salle/ soutenance/ message/   Vues CRUD
 └── security/                 Page de connexion

docs/
 ├── documentation-technique.md          Documentation technique (Markdown)
 ├── Documentation_Technique_SoutenancePro.docx   Documentation technique (Word)
 └── diagramme-classes.mmd               Diagramme de classes UML (Mermaid)
```

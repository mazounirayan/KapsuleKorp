# Projet KapsuleKorp : Automatisation d'Infrastructure avec Ansible

Ce projet a été réalisé dans le cadre du cours d'Infrastructure as Code (IaC). L'objectif est d'automatiser le déploiement et la configuration d'une infrastructure web pour la startup fictive "KapsuleKorp" en utilisant Ansible.

## 1. Contexte

KapsuleKorp est une startup technologique en pleine croissance qui a besoin de standardiser et d'automatiser son infrastructure pour supporter son expansion. Ce projet met en place une solution d'Infrastructure as Code pour automatiser le déploiement d'une application web sur une pile LEMP (Linux, Nginx, MySQL, PHP).

## 2. Architecture de l'Infrastructure

Le projet déploie deux environnements distincts :

-   **Staging** : Un environnement de pré-production pour les tests.
    -   1 serveurs web (Nginx + PHP)
    -   1 serveur de base de données (MySQL)
-   **Production** : L'environnement live pour les utilisateurs finaux.
    -   1 serveurs web (Nginx + PHP)
    -   1 serveur de base de données (MySQL)

### Technologie

-   **OS** : Ubuntu 24.04 LTS (IMPORTANT)
-   **Serveur Web** : Nginx
-   **Base de Données** : MySQL 8.0
-   **Langage** : PHP 8.3 (avec PHP-FPM)

## 3. Structure du Projet Ansible

Le projet suit les bonnes pratiques d'Ansible, avec une structure basée sur les rôles pour une meilleure modularité et réutilisabilité.

```
/
├── inventory.ini             # Fichier d'inventaire définissant les hôtes staging/production
├── site.yml                  # Playbook principal qui orchestre les rôles
├── group_vars/
│   └── all/
│       └── vault.yml         # Fichier chiffré contenant les secrets (ex: mot de passe DB)
└── roles/
    ├── common/               # Tâches communes à tous les serveurs (ex: mise à jour, installation de paquets de base)
    ├── mysql/                # Rôle pour l'installation et la configuration de MySQL
    ├── nginx/                # Rôle pour l'installation et la configuration de Nginx (vhost)
    └── php/                  # Rôle pour l'installation et la configuration de PHP-FPM
```

## 4. Prérequis

Avant de lancer le déploiement, assurez-vous que les outils suivants sont installés sur votre machine de contrôle :

-   **Ansible**
-   **Accès SSH** : Une clé SSH configurée pour un accès sans mot de passe aux serveurs cibles.

## 5. Guide d'Installation et de Déploiement

Suivez ces étapes pour déployer l'infrastructure KapsuleKorp.

### Étape 1 : Cloner le Dépôt

```bash
git clone https://github.com/mazounirayan/KapsuleKorp.git
cd KapsuleKorp
```

### Étape 2 : Configurer l'Inventaire

Modifiez le fichier `inventory.ini` pour y ajouter les adresses IP de vos serveurs cibles dans les groupes `[staging]`, et `[production]`.

### Étape 3 : Gérer les Secrets

1.  Personnaliser au besoin les variables des fichiers suivants:
- `group_vars/all/vault.yml`. (RECOMMANDE) -> mettre des mots de passe + robustes.
- ``vars\become.yml`` (IMPORTANT) -> mots de passes root des VMs cibles.

2.  Chiffrez les fichiers à l'aide d'Ansible Vault. Vous devrez choisir un mot de passe pour le coffre-fort.

```bash
ansible-vault encrypt vars/become.yml group_vars/all/vault.yml
```

### Étape 4 : Lancer le Déploiement

Exécutez le playbook principal. Ansible vous demandera le mot de passe du coffre-fort (Vault) que vous avez défini à l'étape précédente.

```bash
ansible-playbook -i inventory.ini site.yml
```

Le playbook appliquera les rôles aux serveurs définis dans l'inventaire, configurant ainsi toute l'infrastructure.

## Auteurs

Ce projet a été réalisé par :

-   Ryan MAZOUNI
-   Raphaël GOISQUE
-   Tristan BERDRIN

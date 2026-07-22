# KapsuleKorp Infrastructure

Projet DevOps d'Infrastructure as Code (IaC) pour automatiser le déploiement sécurisé d'une stack LEMP complète (Linux, Nginx, MySQL, PHP-FPM) sur serveurs Ubuntu 24.

## 🛠 Stack Technique
- **Outil IaC** : Ansible
- **OS Cible** : Ubuntu 24.04 LTS
- **Stack Web** : Nginx, PHP-FPM
- **Base de données** : MySQL
- **Sécurité** : Ansible Vault pour la gestion des secrets

## 📊 Statut
**Statut actuel :** Terminé

## 🚀 Getting Started

1. Prérequis : Avoir `ansible` installé sur la machine de contrôle.
2. Cloner le dépôt.
3. Configuration de l'inventaire :
   - Éditez `inventory.ini` pour ajouter les adresses IP / Hostnames de vos serveurs cibles.
4. Gérer les secrets :
   - Assurez-vous d'avoir accès au mot de passe Ansible Vault pour décrypter/utiliser les variables sensibles (mots de passe DB, etc.).
5. Lancer le déploiement complet :
   ```bash
   ansible-playbook -i inventory.ini site.yml --ask-become-pass
   ```

## 📝 Architecture des rôles
- **common** : Configuration de base (mises à jour, paquets essentiels, utilisateurs).
- **nginx** : Installation et configuration du serveur web.
- **php** : Installation de PHP-FPM et ses extensions.
- **mysql** : Installation et sécurisation de MySQL, création de la base de données.

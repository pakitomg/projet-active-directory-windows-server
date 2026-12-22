# Projet Windows Server 2022 — Administration système et services d'infrastructure

## Présentation du projet

Ce projet consiste à mettre en place et administrer un environnement Windows Server 2022 autour d'un domaine Active Directory, de services réseau, du partage de fichiers, de la sauvegarde et du durcissement de la sécurité.

L'objectif est de centraliser la gestion des utilisateurs et des ordinateurs, contrôler les accès aux ressources partagées et mettre en place des mécanismes de sauvegarde et de sécurité dans un environnement de laboratoire.

## Architecture de l'infrastructure

L'environnement documenté s'appuie sur plusieurs rôles et services Windows Server :

- **Contrôleur de domaine** : Active Directory Domain Services pour gérer le domaine `cfc.local`, les utilisateurs, les groupes et les unités d'organisation.
- **DNS** : résolution des noms du domaine et zone de recherche inversée.
- **DHCP** : attribution automatique des paramètres IP aux clients, avec une étendue et des exclusions.
- **Serveur de fichiers** : stockage des données sur un volume dédié, partages réseau et permissions NTFS.
- **NAS / sauvegarde** : espace de stockage destiné aux sauvegardes et test de restauration.
- **GPO** : application centralisée de paramètres et de restrictions de sécurité.

## Technologies utilisées

- Windows Server 2022
- Active Directory Domain Services (AD DS)
- DNS
- DHCP
- Group Policy Objects (GPO)
- Serveur de fichiers et permissions NTFS
- Stockage NAS et sauvegardes
- Machines virtuelles (environnement de laboratoire)

## Fonctionnalités mises en place

- Création du domaine `cfc.local`.
- Création d'unités d'organisation, d'utilisateurs et de groupes de sécurité.
- Gestion des appartenances aux groupes.
- Configuration DNS et vérification de la résolution.
- Configuration d'une étendue DHCP et de plages d'exclusion.
- Création de partages de fichiers et gestion des autorisations.
- Déploiement de lecteurs réseau par GPO.
- Déploiement d'un logiciel par stratégie de groupe.
- Mise en place d'une sauvegarde planifiée et test de restauration.
- Configuration de paramètres de durcissement et de restrictions utilisateurs.

## Tests et validations

Les opérations de validation documentées comprennent notamment :

- Vérification DNS avec `nslookup`.
- Vérification de la présence des utilisateurs et groupes dans Active Directory.
- Vérification de l'application des stratégies de groupe.
- Vérification de l'accès aux dossiers partagés selon les droits attribués.
- Vérification du déploiement des lecteurs réseau.
- Test de sauvegarde suivi de la restauration d'un fichier supprimé.
- Vérification des restrictions de sécurité configurées.

## Fichiers du projet

- `ANALYSE-TECHNIQUE.md` : analyse de l'architecture, des choix et des points de vigilance.
- `documentation/` : documents détaillant les manipulations réalisées.
- `captures/` : captures extraites des documents, classées par thème.
- `configurations/` : emplacement pour ajouter les exports et configurations réellement utilisés.

## Améliorations possibles

- Ajouter un schéma réseau et une vue logique des machines virtuelles.
- Ajouter des exports de GPO et des commandes de vérification.
- Documenter les tests avec le contexte, le résultat attendu et le résultat obtenu.
- Ajouter une procédure de restauration complète et des tests périodiques.
- Renforcer la sécurité des comptes d'administration et documenter le principe du moindre privilège.
- Ajouter une supervision et une centralisation des journaux.

## Conclusion

Ce projet permet de mettre en pratique l'administration d'un environnement Windows Server : gestion centralisée des identités, services DNS et DHCP, contrôle des accès aux fichiers, sauvegarde et stratégies de sécurité. Il met également l'accent sur la validation des configurations par des tests.

# ANALYSE TECHNIQUE — Infrastructure Windows Server 2022

## 1. Objectif

L'environnement vise à centraliser l'administration d'un domaine Windows et à fournir des services essentiels aux utilisateurs : résolution de noms, attribution d'adresses IP, gestion des comptes, accès aux fichiers et sauvegarde des données.

Le domaine utilisé dans les documents est `cfc.local`. Il s'agit d'un nom interne de laboratoire.

## 2. Organisation logique des services

| Service | Rôle dans l'infrastructure |
|---|---|
| AD DS | Centraliser les comptes, groupes, ordinateurs et unités d'organisation |
| DNS | Permettre la résolution des noms du domaine |
| DHCP | Attribuer automatiquement les paramètres réseau aux clients |
| GPO | Appliquer des paramètres de configuration et de sécurité |
| Serveur de fichiers | Mettre à disposition des dossiers partagés avec des droits contrôlés |
| NAS / sauvegarde | Conserver des copies des données et permettre leur restauration |

Les documents fournis décrivent ces fonctions, mais ne donnent pas un inventaire complet des adresses IP, des noms de toutes les machines ou des ressources matérielles. Ces informations ne sont donc pas supposées ici.

## 3. Gestion des identités et des accès

L'annuaire est organisé avec des unités d'organisation et des groupes de sécurité. Les utilisateurs sont associés à des groupes correspondant à leurs fonctions.

Cette organisation facilite l'attribution des droits : les permissions peuvent être accordées aux groupes plutôt qu'individuellement à chaque utilisateur. Lorsqu'un utilisateur change de service, son appartenance aux groupes peut être ajustée sans reconstruire les permissions des dossiers.

Les accès aux ressources doivent être vérifiés à la fois au niveau du partage et au niveau NTFS. L'accès effectif dépend de la combinaison de ces autorisations.

## 4. Services réseau

Le DNS est nécessaire au fonctionnement du domaine et à la résolution des noms. Les vérifications avec `nslookup` permettent de contrôler que les enregistrements attendus sont résolus.

Le DHCP automatise la configuration IP des clients. Les exclusions permettent de réserver certaines plages à des équipements configurés statiquement. Il faut vérifier qu'une seule source DHCP autorisée distribue les paramètres sur le réseau du laboratoire.

## 5. Stratégies de groupe

Les GPO permettent d'appliquer des paramètres de manière centralisée. Les documents présentent notamment des stratégies liées à l'accès RDP, au mappage de lecteurs réseau, au déploiement d'un logiciel et aux restrictions de sécurité.

Une GPO doit être testée avec un compte et un ordinateur concernés. Il faut contrôler son périmètre, son lien à l'unité d'organisation et le résultat de son application sur le poste client.

## 6. Partage de fichiers

Le serveur de fichiers utilise un volume de données dédié et des dossiers organisés par service. Les autorisations de partage et les permissions NTFS doivent être cohérentes.

Bonnes pratiques à conserver :
- attribuer les droits à des groupes plutôt qu'à des utilisateurs isolés ;
- éviter d'accorder des droits excessifs ;
- tester les accès avec un compte autorisé puis avec un compte non autorisé ;
- documenter les droits attendus pour chaque dossier.

## 7. Sauvegarde et restauration

La présence d'une sauvegarde ne suffit pas à démontrer que les données sont récupérables. Le test décrit dans les documents consiste à créer un fichier de test, lancer une sauvegarde, supprimer le fichier puis le restaurer.

Ce test valide le processus sur un fichier. Pour aller plus loin, il serait utile de tester régulièrement plusieurs types de fichiers et de documenter la fréquence, la rétention, l'emplacement des copies et le temps de restauration.

## 8. Sécurité et points de vigilance

Les documents abordent la politique de mot de passe, les restrictions d'accès à certains paramètres Windows et un message d'avertissement.

Pour renforcer l'environnement :
- appliquer le principe du moindre privilège ;
- séparer les comptes d'administration des comptes utilisateurs courants ;
- limiter les accès RDP aux groupes nécessaires ;
- vérifier régulièrement les membres des groupes privilégiés ;
- protéger les sauvegardes contre les suppressions ou modifications non autorisées ;
- ne jamais publier de mots de passe, secrets ou données personnelles dans le dépôt GitHub.

## 9. Limites et améliorations

Le projet est documenté comme un environnement de laboratoire. Les documents ne suffisent pas à confirmer une architecture de production, une haute disponibilité ou une stratégie complète de reprise après sinistre.

Les améliorations prioritaires sont :
1. ajouter un schéma logique avec les noms et adresses IP réellement utilisés ;
2. ajouter les exports de configuration et les commandes de vérification ;
3. compléter les preuves de tests avec les résultats observés ;
4. définir et tester une politique de rétention des sauvegardes ;
5. documenter les incidents rencontrés et leur résolution.

## 10. Conclusion

L'architecture regroupe les principaux services nécessaires à un environnement Windows de domaine. La cohérence entre Active Directory, DNS, DHCP, GPO et les permissions du serveur de fichiers est essentielle. Les tests d'accès et de restauration permettent de vérifier que les services ne sont pas seulement installés, mais qu'ils remplissent effectivement leur fonction.

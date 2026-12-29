# Projet 5 : Système de gestion de restaurant

Base de données relationnelle qui gère l'activité d'un restaurant : réservations, commandes, préparation en cuisine, paiements, stock et approvisionnements.

Projet du module Base de données, à remettre le 15 janvier 2027. SGBD : MySQL 8.

## Équipe

| Membre | Conception | Scripts SQL | Rapport et soutenance |
|---|---|---|---|
| ADONSOU | Analyse des besoins, dictionnaire (moitié 1) | 10, 12 | Diapositives |
| DJOSSOU | MCD, organisation du dépôt | 06, 08 | Exécution complète des scripts, remise |
| KPELOU | Entités et associations, MLD | 01, 07 | Contrôle de cohérence |
| SILIADIN | DFD, dictionnaire (moitié 2) | 02, 09, 11 | Scénario de la démo |
| TSIGBE | Normalisation | 03, 05 | Assemblage du rapport |

Le script 04 est commun : 4 requêtes par personne.

## Contenu du dépôt

| Dossier | Contenu |
|---|---|
| `sql/` | Les scripts, numérotés dans l'ordre d'exécution |
| `diagrammes/` | DFD, MCD et MLD : image PNG et fichier source |
| `captures/` | Captures d'écran des résultats, nommées d'après le script (`02_check_capacite.png`) |
| `rapport/` | Analyse des besoins, rapport et diapositives |
| `sauvegarde/` | Sauvegarde finale de la base |

## Scripts

À exécuter dans l'ordre, en partant d'une base vide.

| Fichier | Contenu | Auteur |
|---|---|---|
| `01_creation_bd.sql` | Base, tables et clés primaires | KPELOU |
| `02_contraintes.sql` | Clés étrangères, UNIQUE, CHECK, ALTER TABLE | SILIADIN |
| `03_donnees.sql` | Jeu de données | TSIGBE |
| `04_requetes.sql` | 20 requêtes commentées | Tous |
| `05_fonctions.sql` | Fonctions | TSIGBE |
| `06_vues.sql` | Vues (elles utilisent les fonctions du script 05) | DJOSSOU |
| `07_procedures.sql` | Procédures stockées | KPELOU |
| `08_transactions.sql` | COMMIT, ROLLBACK, SAVEPOINT | DJOSSOU |
| `09_curseurs_exceptions.sql` | Curseurs et gestion des erreurs | SILIADIN |
| `10_utilisateurs_droits.sql` | Rôles, utilisateurs et droits | ADONSOU |
| `11_concurrence_verrous.sql` | Verrous et isolation, à dérouler à la main dans deux sessions | SILIADIN |
| `12_sauvegarde_restauration.bat` | Sauvegarde automatique, à lancer sous Windows (hors MySQL) | ADONSOU |

## Conventions

- Noms en minuscules avec soulignement : `ligne_commande`.
- Clé primaire : `id_` suivi du nom de l'entité, par exemple `id_client`.
- Préfixes : `v_` pour les vues, `fn_` pour les fonctions, `sp_` pour les procédures, `r_` pour les rôles.
- Chaque script commence par un commentaire : objectif, auteur, date.
- Aucun mot de passe réel dans le dépôt.

## Travailler sur le dépôt

1. `git pull` avant de commencer.
2. Modifier seulement ses propres fichiers. Pour ceux d'un autre membre, lui envoyer une remarque.
3. Message de commit court et clair : `Ajout du MCD v1`.
4. `git push` dès que la tâche est finie, puis prévenir la personne qui relit.

Relecture : KPELOU relit DJOSSOU, DJOSSOU relit KPELOU, ADONSOU relit TSIGBE, TSIGBE relit SILIADIN, SILIADIN relit ADONSOU.

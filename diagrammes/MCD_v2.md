# MCD v2

Établi à partir de l'analyse des besoins (ADONSOU), de la liste des entités et associations (KPELOU) et des dépendances fonctionnelles (TSIGBE). Fichier modifiable : `MCD_v2.drawio` (à ouvrir sur app.diagrams.net).

![MCD v2](MCD_v2.png)

11 entités et 12 associations. Les identifiants sont soulignés. Les clés étrangères n'apparaissent pas : elles arrivent avec le MLD.

## Cardinalités

| Association | Lecture | Règle |
|---|---|---|
| EFFECTUER | Un client effectue 0 à n réservations ; une réservation est faite par 1 seul client | RG01, RG02 |
| CONCERNER | Une réservation concerne 1 seule table ; une table a 0 à n réservations | RG02 |
| PASSER | Un client passe 0 à n commandes ; une commande a 0 ou 1 client connu | À ajouter à l'analyse |
| SERVIR | Une commande a 0 ou 1 table (aucune si elle est à emporter) ; une table reçoit 0 à n commandes | RG03 |
| ENREGISTRER | Une commande est enregistrée par 1 seul employé (serveur) ; un employé en enregistre 0 à n | RG03 |
| CONTENIR | Une commande contient 1 à n plats ; un plat figure dans 0 à n commandes | RG04, RG05, RG06 |
| REGLER | Une commande reçoit 0 à n paiements ; un paiement règle 1 seule commande | RG08 |
| ENCAISSER | Un paiement est encaissé par 1 seul employé (caissier) ; un employé en encaisse 0 à n | À ajouter à l'analyse |
| APPARTENIR | Un plat appartient à 1 seule catégorie ; une catégorie regroupe 0 à n plats | RG07 |
| COMPOSER | Un plat est composé de 1 à n ingrédients ; un ingrédient entre dans 0 à n plats | RG07 |
| COMPORTER | Un approvisionnement comporte 1 à n ingrédients ; un ingrédient figure dans 0 à n approvisionnements | RG09 |
| FOURNIR | Un approvisionnement vient de 1 seul fournisseur ; un fournisseur en livre 0 à n | RG09 |

- **REGLER est en 0,n** du côté de la commande, car une commande existe avant d'être payée.
- **`prix_unitaire` est porté par CONTENIR** : c'est le prix au moment de la commande, qui ne change pas si le menu change (RG06).
- **EMPLOYE a deux associations** avec des rôles différents : le serveur enregistre la commande, le caissier encaisse le paiement.

## Passage au MLD

Le MCD donne 14 relations : une par entité, plus une pour chacune des trois associations plusieurs-à-plusieurs.

| Association | Relation | Clé |
|---|---|---|
| CONTENIR | LIGNE_COMMANDE | (id_commande, id_plat) |
| COMPOSER | COMPOSITION | (id_plat, id_ingredient) |
| COMPORTER | LIGNE_APPRO | (id_appro, id_ingredient) |

Ces 14 relations ont les mêmes clés et les mêmes attributs que les 14 dépendances fonctionnelles de la normalisation.

Dans le MLD, ENREGISTRER donne la clé étrangère `id_serveur` dans COMMANDE, et ENCAISSER donne `id_caissier` dans PAIEMENT. Les attributs de même nom prennent le complément choisi dans la normalisation (`date_commande`, `etat_reservation`).

## Règles que le MCD ne peut pas montrer

Elles seront écrites dans les scripts SQL :

- une commande sur place a une table, une commande à emporter n'en a pas ;
- l'heure de fin d'une réservation suit l'heure de début, et deux réservations actives ne se chevauchent pas sur une même table ;
- le nombre de personnes ne dépasse pas la capacité de la table (1 à 12) ;
- la somme des paiements ne dépasse pas le total de la commande ;
- le stock n'est jamais négatif.

Le total d'une commande et le reste à payer sont calculés, donc absents du MCD.

## À confirmer en revue

1. Une réservation se termine au plus tard à minuit. Sinon, `heure_fin` serait plus petite que `heure_debut` et il faudrait stocker la date avec chaque heure.
2. `disponibilite` indique que le gérant propose ou retire le plat. Le manque d'ingrédients se calcule à partir du stock.
3. Points de fidélité : gardés ou abandonnés. Le MCD reste le même dans les deux cas, car le solde est calculé.

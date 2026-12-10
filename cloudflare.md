# Cloudflare

Si votre site passe par Cloudflare, Pulsamet peut importer ses statistiques réseau, cache et sécurité et les afficher à côté de vos visites et de vos moniteurs. L'intégration lit seulement : elle ne modifie jamais votre configuration Cloudflare.

Elle est facultative. Un site non connecté ne fait aucun appel à Cloudflare.

## Ce que vous obtenez

- **Une page Cloudflare** dans le menu du site : requêtes, données servies, taux de cache, codes HTTP, pays et événements de sécurité, sur la période choisie.
- **Le contexte d'une panne** : sur la page d'impact d'un incident, ce que Cloudflare a vu pendant la panne (erreurs 5xx, erreurs 52x, blocages).
- **Un historique plus long** : Cloudflare garde ces statistiques au moins 31 jours. Pulsamet les conserve aussi longtemps que les visites (voir [Rétention](operations.md#rétention)).
- **Le temps de réponse réel** : sur la page d'un moniteur, le temps de réponse de votre serveur pour les vrais visiteurs (médiane), à côté de celui de la sonde.
- **Les pannes et maintenances** sur les graphiques Cloudflare, et les pics d'erreurs Cloudflare sur la courbe des visites.
- **La couverture du script** sur la vue d'ensemble : la part des visites Cloudflare que le script Pulsamet a aussi vues.
- **Deux alertes croisées** (voir [Alertes croisées](#alertes-croisées)) et une alerte si le token cesse de fonctionner.

## Créer le token

Pulsamet a besoin d'un token d'API Cloudflare en lecture seule. N'utilisez jamais votre Global API Key.

1. Ouvrez [la page des tokens d'API](https://dash.cloudflare.com/profile/api-tokens) de Cloudflare, puis cliquez sur « Créer un jeton » (Create Token).
2. Donnez-lui un nom, par exemple « Pulsamet ».
3. Dans « Politiques », choisissez « Commencer de zéro », puis « Commencer avec une politique de zone ».
4. Remplacez « Toutes les zones » par « Zone spécifique » et choisissez la zone de votre site.
5. Cherchez et cochez « Lu » (Read) sur ces deux permissions, et rien d'autre :
   - `Zone`, qui permet à Pulsamet de retrouver la zone de votre site ;
   - `Analytique` (Analytics), qui donne accès aux statistiques.
6. Cliquez sur « Continuer vers le résumé », vérifiez qu'il indique `Zone: Lu` et `Analytique: Lu`, puis « Créer un jeton ».
7. Copiez le token : Cloudflare ne l'affiche qu'une fois.

Pulsamet n'envoie que des requêtes de lecture. Cloudflare ne permet pas à Pulsamet de vérifier qu'un token n'a aucun droit d'écriture : contrôlez vous-même ses permissions dans la liste des tokens.

## Connecter un site

Ouvrez les paramètres du site, section « Cloudflare ». Il faut être administrateur ou gestionnaire du site.

1. Collez le token. Pulsamet retrouve la zone à partir du domaine du site ; s'il n'y arrive pas, il vous demande le Zone ID (visible sur la page d'accueil de la zone dans Cloudflare).
2. Cliquez sur « Tester la connexion ». Pulsamet affiche la zone, les domaines qui seront suivis et les statistiques disponibles avec votre forfait. Rien n'est enregistré à cette étape.
3. Si un sous-domaine de la zone a son propre site dans Pulsamet et que vos domaines l'incluent (par exemple avec `*.exemple.fr`), le test le signale : indiquez-le dans « Hostnames à exclure ».
4. Cliquez sur « Connecter ». Les dernières 24 heures sont importées tout de suite, puis l'historique est rattrapé jusqu'à 30 jours en arrière-plan.

Votre token est chiffré et n'est jamais réaffiché : seuls ses 4 derniers caractères le sont, pour le reconnaître.

## Sous-domaines

Une zone Cloudflare couvre un domaine et tous ses sous-domaines. Pulsamet ne garde que le trafic des domaines du site, avec les mêmes règles que le suivi des visites :

| Domaine du site | Trafic importé |
|---|---|
| `blog.exemple.fr` | `blog.exemple.fr` et `www.blog.exemple.fr` |
| `exemple.fr` | `exemple.fr` et `www.exemple.fr`, sans les autres sous-domaines |
| `*.exemple.fr` (domaine accepté) | `exemple.fr` et tous ses sous-domaines |

Les domaines acceptés qui ne font pas partie de la zone (`localhost`, une préproduction hébergée ailleurs) sont ignorés pour Cloudflare. Si vous ajoutez un domaine au site, il est pris en compte aux importations suivantes, sans modifier les données déjà importées.

## Ce qui est importé

| Statistique | Détail |
|---|---|
| Requêtes | Toutes les requêtes servies par Cloudflare pour vos domaines, ressources et robots compris. Ce ne sont pas des visites. |
| Visites | Visites comptées par Cloudflare (page vue arrivant d'un autre site ou d'un accès direct), filtrées sur les domaines du site uniquement, comme les requêtes. Cloudflare ne fournit les visiteurs uniques que pour la zone entière, tous les sous-domaines mélangés : Pulsamet ne les affiche donc pas. L'écart avec les visites Pulsamet vient des visiteurs que le script ne voit pas et des robots non reconnus. Absentes si le forfait Cloudflare n'expose pas ce champ. |
| Données servies | Octets envoyés aux visiteurs. |
| Cache | Requêtes par statut de cache (hit, miss, dynamic...). Le taux de cache est calculé sur les requêtes qui ont atteint le cache : les blocages, les défis (statut « none ») et les statuts inconnus sont exclus. |
| Codes HTTP | Par classe (2xx à 5xx), avec le détail des erreurs 520 à 527. |
| Pays | Requêtes par pays, par heure. |
| Temps de réponse de l'origine | Médiane et 95e centile du temps de réponse de votre serveur, par tranche de 5 minutes, sur les seules requêtes qui l'ont atteint (hors cache). Sur plusieurs tranches, Pulsamet fait une moyenne pondérée par le nombre de requêtes : c'est une approximation. |
| Sécurité | Événements de sécurité par action (block, challenge, log...). L'indicateur « Événements bloqués » ne compte que l'action block. Un événement n'est pas une requête unique. |

Ce qui dépend de votre forfait Cloudflare est indiqué au test de connexion. Une statistique indisponible n'est pas affichée, et une période sans donnée apparaît comme un trou, jamais comme un zéro.

Les erreurs 52x signifient que Cloudflare n'a pas réussi à joindre votre serveur : 521 (serveur injoignable), 522 (délai de connexion dépassé), 524 (réponse trop lente), etc.

### Estimations

En cas de fort trafic, Cloudflare calcule ces statistiques à partir d'un échantillon. Les valeurs restent fiables mais sont des estimations : la page le signale.

### Fraîcheur

Pulsamet interroge Cloudflare toutes les 5 minutes et relit les 15 dernières minutes à chaque fois, car Cloudflare complète ses chiffres avec un peu de retard. Les données ont donc quelques minutes de décalage : ce n'est pas du temps réel.

Un compte Cloudflare peut faire 300 requêtes d'analytique par 5 minutes. Chaque site connecté en consomme 3 ou 4 par synchronisation : au-delà d'environ 75 sites sur le même compte, les importations ralentissent d'elles-mêmes.

## États

| État | Sens |
|---|---|
| Synchronisation | Premier import en cours. |
| Actif | Les données sont à jour. |
| En retard | Aucune importation réussie depuis 30 minutes. La dernière erreur est affichée. Pulsamet réessaie seul. |
| À reconnecter | Cloudflare refuse le token : révoqué, expiré ou sans la bonne permission. Les importations s'arrêtent et une alerte part sur les canaux des moniteurs du site. Remplacez le token. |

## Remplacer le token ou déconnecter

- **Remplacer le token** : collez le nouveau token, Pulsamet le teste avant de l'enregistrer. L'historique est conservé.
- **Synchroniser maintenant** : lance une importation sans attendre la suivante.
- **Déconnecter** : efface le token et arrête les importations. Les données déjà importées restent visibles.
- **Supprimer les données importées** : efface tout l'historique Cloudflare du site, après confirmation.

Pulsamet ne révoque pas le token chez Cloudflare : après une déconnexion, supprimez-le dans la liste des tokens de Cloudflare.

## Alertes croisées

Avec Cloudflare connecté, Pulsamet compare ce que voient Cloudflare, le script et vos moniteurs. Deux alertes en découlent. Elles partent sur les canaux des moniteurs du site, une fois à l'ouverture et une fois au retour à la normale :

- **Script de suivi cassé** : sur les 2 dernières heures, Cloudflare compte des visites (au moins 50), mais le script Pulsamet en reçoit moins d'un quart de sa proportion habituelle (calculée sur les 7 jours précédents). Cause fréquente : le script a disparu des pages après une mise en production, ou une règle de sécurité (CSP) le bloque. L'alerte se referme quand la proportion revient à la moitié de l'habitude. Elle n'est pas évaluée pendant une panne ou une maintenance d'un moniteur du site, ni tant que l'historique est trop court.
- **Erreurs vues par les visiteurs** : sur les 15 dernières minutes, Cloudflare a renvoyé au moins 20 erreurs 5xx, soit au moins 5 % des requêtes et trois fois plus que d'habitude. L'alerte indique le code 52x dominant et sa cause probable, et précise si vos moniteurs ont vu la panne. Un moniteur ne teste qu'une adresse à intervalle régulier : cette alerte couvre toutes les pages, pour les vrais visiteurs. Elle se referme quand les erreurs passent sous 1 %.

Les alertes de panne des moniteurs sont aussi enrichies : le nombre de visiteurs actifs au moment de la panne, puis au retour les visites perdues estimées et les erreurs que Cloudflare a renvoyées pendant l'incident.

## Moniteurs derrière Cloudflare

Quand un moniteur HTTP reçoit une réponse servie par Cloudflare, la liste de contrôle du site le signale : une page servie depuis le cache peut masquer une panne de votre serveur. Si votre site n'est pas encore connecté, elle propose de le faire.


Une règle de pare-feu ou le mode « Under Attack » de Cloudflare peut bloquer les vérifications de Pulsamet et faire croire à une panne (codes 403 ou 503 renvoyés par Cloudflare). Si un moniteur tombe alors que le site répond dans votre navigateur, autorisez l'adresse IP de votre serveur Pulsamet dans Cloudflare (Security > WAF > Tools > IP Access Rules, action « Allow »).

## Confidentialité

Pulsamet n'importe que des totaux par tranche de 5 minutes ou d'une heure. Aucune adresse IP, aucun chemin de page ni aucun user-agent n'est importé ni conservé, même quand Cloudflare doit les lire pour compter les événements de sécurité. Voir [Confidentialité](privacy.md).

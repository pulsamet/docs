# Monitoring

Le Monitoring vérifie à intervalle régulier que vos sites et services répondent, et vous prévient quand l'un d'eux tombe, ralentit, ou quand un certificat ou un nom de domaine approche de son expiration. Il fonctionne indépendamment du suivi des visites : un moniteur peut surveiller une cible sans script Pulsamet.

Tout se pilote aussi par programme : voir l'[API Monitoring](monitoring-api.md).

## Types de moniteur

| Type | Ce qui est vérifié |
|---|---|
| HTTP | Une adresse `http://` ou `https://` : code de statut, et au besoin contenu de la réponse, valeurs JSON, certificat et nom de domaine. |
| TCP | L'ouverture d'un port sur un hôte. |
| Ping | La réponse de l'hôte à un ping (ICMP). |
| DNS | La résolution d'un nom (A, AAAA, CNAME, MX, TXT ou NS), et au besoin la valeur obtenue. |
| Tâche planifiée | Rien n'est contrôlé depuis Pulsamet : c'est votre tâche (cron, sauvegarde, script) qui appelle une adresse à chaque exécution. Sans appel dans le délai prévu, le moniteur passe en panne. |

Le type ne se change plus après la création.

## Créer un moniteur

Dans Monitoring, cliquez sur « Créer un moniteur ».

- **Site** : rattacher le moniteur à un site fixe qui peut le voir et le modifier (voir [Qui peut faire quoi](#qui-peut-faire-quoi)) et relie ses pannes aux statistiques du site. Choisir un site remplit l'adresse à surveiller avec celle du site tant que vous n'avez rien saisi. À l'inverse, saisir une adresse dont le domaine est celui d'un site sélectionne ce site.
- **Nom** : laissé vide, il reprend le nom de domaine de la cible.
- **Fréquence des vérifications** : 20 s, 30 s, 1 min, 5 min ou 10 min. Pour une tâche planifiée, c'est le rythme attendu de la tâche, de 5 minutes à 1 semaine.
- **Canaux d'alerte** : sans canal coché, le moniteur enregistre ses pannes mais ne prévient personne.

### Tentatives avant une panne

Un échec isolé ne déclenche pas d'alerte. Après un premier échec, le moniteur passe à l'état « Suspect » et Pulsamet relance la vérification :

| Réglage | Rôle | Valeurs |
|---|---|---|
| Temps d'attente maximum | Au-delà, la vérification est comptée comme un échec. | 1 à 60 s |
| Nouvelles tentatives avant panne | Nombre d'échecs supplémentaires nécessaires pour confirmer la panne. `0` déclare la panne dès le premier échec. | 0 à 10 (2 par défaut) |
| Délai entre deux tentatives | Attente entre deux tentatives pendant le doute. | 5 à 600 s |

La panne n'est déclarée, et l'alerte envoyée, qu'une fois toutes les tentatives épuisées. Une seule vérification réussie suffit ensuite à clore la panne.

### Options d'un moniteur HTTP

- **Requête** : méthode, corps, codes de statut attendus (par exemple `200-299, 301`), nombre de redirections suivies (`0` pour ne pas les suivre).
- **Contenu de la réponse** : exiger qu'un texte soit présent ou absent dans la page.
- **Authentification** : Basic, Bearer, clé d'API ou header personnalisé. Le secret est chiffré et n'est jamais réaffiché.
- **En-têtes** : en-têtes ajoutés à la requête. Un en-tête marqué sensible est chiffré lui aussi.
- **Vérifications JSON** : contrôle d'une valeur de la réponse par son chemin (existe, est égal à, est supérieur à...).
- **Domaine et certificat** : voir [Certificats et noms de domaine](#certificats-et-noms-de-domaine).

### Alerte de lenteur

Renseignez « Alerter si le temps de réponse dépasse » (de 50 à 60 000 ms) pour être prévenu quand la cible répond mais trop lentement. L'alerte part après 3 vérifications lentes d'affilée, et le retour à la normale est signalé après 3 vérifications rapides d'affilée : un pic isolé ne déclenche rien. Laissez le champ vide pour ne pas surveiller la lenteur.

### Tâches planifiées

Après la création, la fiche du moniteur affiche l'« Adresse à appeler ». Ajoutez cet appel à la fin de votre tâche, de façon qu'il n'ait lieu qu'en cas de réussite. Le « Délai de grâce » (1 à 1 440 minutes) est le retard toléré avant de déclarer la panne. Les exemples d'appel sont dans l'[API Monitoring](monitoring-api.md#signaler-une-tâche-planifiée).

## États

| État | Sens |
|---|---|
| Opérationnel | La dernière vérification a réussi. |
| Suspect | Un échec vient d'avoir lieu, les nouvelles tentatives sont en cours. Aucune alerte n'est encore partie. |
| En panne | La panne est confirmée, un incident est ouvert. |
| En pause | Les vérifications sont arrêtées. |
| Maintenance | Une maintenance planifiée couvre le moniteur en ce moment. |
| Inconnu | Aucune vérification n'a encore abouti. |

La fiche d'un moniteur montre la disponibilité et le temps de réponse sur 24 h, 7, 30 ou 90 jours, les incidents, les dernières vérifications, l'état du certificat et du nom de domaine. « Tester maintenant » lance une vérification manuelle qui ne change ni l'état ni les statistiques.

## Certificats et noms de domaine

### Certificat SSL

Tout moniteur HTTP dont l'adresse commence par `https://` relève la date d'expiration du certificat à chaque vérification, sans réglage à faire. Une alerte part quand il reste 21, 14, 7 puis 1 jour.

Le premier seuil est à 21 jours parce que les certificats de 90 jours (Let's Encrypt, Cloudflare, Caddy) sont renouvelés automatiquement environ 30 jours avant leur fin : à 21 jours, un certificat qui n'a pas été remplacé signale un renouvellement en échec. Un certificat renouvelé repart de zéro, et la fiche le montre de nouveau comme valide.

### Nom de domaine

Dans l'onglet « Domaine et certificat », cochez « Surveiller l'expiration du nom de domaine et du certificat SSL ». Pulsamet interroge alors le registre du domaine (RDAP) et vous prévient selon les « Seuils d'alerte », en jours avant l'expiration : `30, 15, 7, 3, 1` par défaut, modifiables pour chaque moniteur. Une alerte part aussi si le domaine a expiré.

Certaines extensions ne publient pas leur date d'expiration : l'état du domaine reste alors inconnu sur la fiche, et aucune alerte de domaine ne part.

## Canaux d'alerte

L'onglet « Canaux » du Monitoring liste les destinations des alertes. Un canal ne reçoit que les alertes des moniteurs où il est coché.

| Canal | À fournir |
|---|---|
| E-mail | Les adresses des destinataires. L'envoi d'e-mails doit être configuré (voir [Installation](installation.md)). |
| Discord | L'adresse du webhook du salon. |
| Slack | L'adresse du webhook entrant. |
| Microsoft Teams | L'adresse du webhook du canal. |
| Telegram | Le jeton du bot et l'identifiant de la conversation. |
| ntfy | L'adresse du sujet, par exemple `https://ntfy.sh/mon-sujet`, et un jeton si le sujet est protégé. |
| Gotify | L'adresse du serveur et le jeton de l'application. |
| Pushover | Le jeton de l'application et la clé de l'utilisateur. |
| Webhook | Une adresse HTTPS de votre choix, qui reçoit l'alerte en JSON, signée. |

Les secrets sont chiffrés et ne sont jamais réaffichés. Les serveurs ntfy et Gotify auto-hébergés doivent être joignables en HTTPS. Le bouton « Tester » envoie un message d'essai pour valider le canal.

Ce qui déclenche une alerte :

- une panne confirmée, puis le rétablissement, avec la durée de la panne ;
- une réponse trop lente, puis le retour à la normale, si un seuil est réglé ;
- un certificat ou un nom de domaine proche de son expiration.

Sur Discord, chaque alerte arrive dans un encart coloré (rouge pour une panne, vert pour un rétablissement, orange pour une lenteur, jaune pour une expiration) avec la cause, la cible et les heures affichées dans le fuseau de chaque lecteur. Sur ntfy, Gotify et Pushover, une panne part en priorité haute.

Si l'envoi échoue, Pulsamet fait jusqu'à 6 essais, de plus en plus espacés (de 30 secondes à 8 minutes).

### Résumé hebdomadaire

Les canaux e-mail et Discord proposent la case « Recevoir le résumé hebdomadaire ». Chaque lundi à 8 h (heure du serveur), le canal reçoit le rapport de la semaine écoulée, site par site :

- **Visites** : total, évolution par rapport à la semaine précédente, pages les plus vues et première source ;
- **Disponibilité** : disponibilité, temps de réponse moyen et pannes de chaque moniteur actif, et les visites perdues estimées pendant les pannes ;
- **Cloudflare**, si le site est connecté : requêtes, visites, taux de cache, événements bloqués et erreurs 5xx.

Les moniteurs sans site sont regroupés à part, et le rapport se termine par les certificats et noms de domaine à renouveler dans les 30 jours. La case est décochée par défaut.

## Pause et maintenance

Les deux évitent les fausses alertes pendant une intervention, mais ne font pas la même chose.

| | Pause | Maintenance planifiée |
|---|---|---|
| Vérifications | Arrêtées | Continuent |
| Alertes | Aucune | Retenues pendant le créneau |
| Disponibilité | Aucune mesure sur la période | Le créneau ne compte pas comme une panne |
| Usage | Un déploiement, tout de suite | Un créneau prévu ou qui revient chaque semaine |

### Mettre en pause

Depuis la liste des moniteurs, la pause dure 30 minutes, 1 heure, 4 heures, 24 heures, ou « Jusqu'à la reprise manuelle ». Une pause temporaire se termine seule.

Pour agir sur tout un site, filtrez la liste sur ce site : le bouton « Tout le site » met en pause tous ses moniteurs actifs pour la durée choisie, et « Reprendre » relance ceux qui sont en pause temporaire. Un moniteur arrêté à la main, sans limite, reste arrêté.

### Planifier une maintenance

Dans l'onglet « Maintenances », une maintenance a lieu une fois (début et fin) ou chaque semaine (jours et heures, une fin avant le début couvre la nuit), dans le fuseau que vous indiquez, pour les moniteurs cochés. Depuis « Tout le site », « Planifier une maintenance » ouvre le formulaire avec les moniteurs du site déjà cochés.

Pendant le créneau, les moniteurs affichent « Maintenance », et une panne ne marque pas le site en rouge dans les statistiques. Si une panne est toujours en cours à la fin du créneau, l'alerte part à ce moment-là, une seule fois.

## Pages de statut

Une page de statut est une page publique, à l'adresse `/status/{adresse}`, qui montre l'état de vos services à vos visiteurs sans leur donner accès à Pulsamet.

Dans l'onglet « Pages de statut », donnez-lui un titre, une description, un logo, puis choisissez les « Services affichés » : chaque moniteur peut y porter un autre nom (« Nom affiché ») et être rangé dans un groupe. La page n'est visible qu'une fois publiée.

Elle affiche l'état global, la disponibilité de chaque service sur 90 jours, les incidents des 14 derniers jours et les maintenances. Vous pouvez y publier des annonces (Information, Maintenance, Incident, Résolu). La page est mise en cache 30 secondes.

## Impact sur les visites

Quand un moniteur est rattaché à un site, chaque incident de sa fiche mène à une estimation des « Visites potentiellement perdues ». Pulsamet compare les visites reçues pendant la panne à celles des mêmes heures sur les quatre semaines précédentes, hors pannes et maintenances. C'est un ordre de grandeur, et l'estimation peut être indisponible, par exemple quand l'historique est trop court.

Dans les statistiques du site, un bandeau signale une panne en cours, et la courbe des visites montre les pannes et les maintenances.

L'alerte de panne indique combien de visiteurs étaient actifs sur le site, et l'alerte de retour donne les visites perdues estimées. Avec [Cloudflare](cloudflare.md) connecté, elle donne aussi les erreurs renvoyées aux visiteurs pendant la panne, et la page du moniteur affiche le temps de réponse réel de votre serveur.

## Qui peut faire quoi

| Rôle | Droits |
|---|---|
| Administrateur | Tout : tous les moniteurs, y compris ceux sans site, les canaux d'alerte, les maintenances, les pages de statut et l'import. |
| Gestionnaire d'un site | Créer, modifier, mettre en pause et supprimer les moniteurs de ses sites. |
| Lecteur d'un site | Consulter les moniteurs de ses sites. |

## Importer depuis Uptime Kuma

Le bouton « Importer depuis Uptime Kuma » de la liste des moniteurs lit une sauvegarde Uptime Kuma (50 Mo au maximum), en présente l'analyse, puis importe ce que vous choisissez : moniteurs, canaux, maintenances, pages de statut, et au besoin l'historique des vérifications. L'analyse d'un fichier expire au bout de 24 heures. Un import terminé peut être annulé depuis sa page.

Les canaux ntfy, Gotify, Microsoft Teams et Pushover d'Uptime Kuma ne sont pas repris : recréez-les dans Pulsamet.

## Réglages du serveur

Variables du fichier `.env`, à appliquer avec `docker compose up -d` :

| Variable | Rôle | Défaut |
|---|---|---|
| `PULSAMET_MONITOR_ALLOWED_NETWORKS` | Réseaux privés que les moniteurs peuvent joindre, séparés par des virgules (par exemple `10.0.0.0/8,192.168.1.0/24`). | aucun |
| `PULSAMET_MONITOR_ALLOWED_PORTS` | Ports permis pour les moniteurs TCP et HTTP, séparés par des virgules. | tous |
| `PULSAMET_MONITOR_CUSTOM_RESOLVERS` | `true` permet de choisir un résolveur DNS par moniteur. | `false` |
| `PULSAMET_MONITOR_CONCURRENCY` | Nombre de vérifications menées en même temps. | `50` |
| `PULSAMET_MONITOR_RETENTION_DAYS` | Conservation de l'historique des vérifications, en jours. `0` pour ne jamais supprimer. | `90` |

Par défaut, un moniteur refuse toute cible non publique (réseau privé, `localhost`, métadonnées cloud), pour qu'un compte ne puisse pas sonder votre réseau interne. Les webhooks et les serveurs ntfy, Gotify et Teams suivent la même règle. Pour surveiller un service interne, autorisez son réseau avec `PULSAMET_MONITOR_ALLOWED_NETWORKS`.

Si votre site passe par Cloudflare, une règle de pare-feu peut bloquer les vérifications et créer de fausses pannes : voir [Moniteurs derrière Cloudflare](cloudflare.md#moniteurs-derrière-cloudflare).

Les moniteurs Ping ont besoin du réglage `net.ipv4.ping_group_range`, déjà présent dans le `compose.yaml` fourni. Sans lui, un moniteur Ping reste à l'état « Inconnu ».

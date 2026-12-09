# API Monitoring

L'API Monitoring permet de piloter la surveillance depuis un script ou un outil externe : créer et modifier des moniteurs, les mettre en pause pendant un déploiement, lire leur disponibilité et leurs incidents, gérer les canaux d'alerte, les maintenances et les pages de statut.

Le fonctionnement du module (états, tentatives, seuils d'alerte, pause et maintenance) est décrit dans la page [Monitoring](monitoring.md).

## Jeton d'accès

Dans l'interface, ouvrez Monitoring, puis le bloc « Accès API » en bas de la liste des moniteurs, et cliquez sur « Générer un jeton ». Le jeton (`pmt_…`) n'est affiché qu'une fois : Pulsamet n'en garde qu'une empreinte. Rangez-le dans la configuration de votre outil, jamais dans du code envoyé au navigateur.

« Régénérer » remplace le jeton et « Révoquer » le supprime : l'ancien jeton cesse de fonctionner immédiatement.

Le jeton agit avec les droits de son propriétaire. Un gestionnaire de site ne voit et ne modifie que les moniteurs de ses sites. Les canaux d'alerte, les maintenances, les pages de statut et l'import sont réservés aux administrateurs.

Envoyez le jeton dans chaque requête :

```http
Authorization: Bearer pmt_...
Content-Type: application/json
```

Toutes les adresses commencent par `/api/v1`. Les réponses sont en JSON et placent le résultat dans `data`.

Réponses communes :

- `401` : jeton absent, invalide ou révoqué.
- `403` : le propriétaire du jeton n'a pas le droit d'agir sur cette ressource.
- `404` : ressource introuvable.
- `422` : champ invalide, avec le détail par champ dans `errors`.
- `429` : plus de 300 requêtes par minute.

## Moniteurs

| Méthode | Adresse | Rôle |
|---|---|---|
| `GET` | `/api/v1/monitors` | Liste des moniteurs visibles, avec leur état et leur disponibilité sur 24 h et 30 jours. |
| `POST` | `/api/v1/monitors` | Crée un moniteur. Réponse `201`. |
| `GET` | `/api/v1/monitors/{id}` | État et configuration d'un moniteur. |
| `PUT` ou `PATCH` | `/api/v1/monitors/{id}` | Remplace la configuration. Envoyez tous les champs, comme à la création. |
| `DELETE` | `/api/v1/monitors/{id}` | Supprime le moniteur et son historique. Réponse `204`. |
| `POST` | `/api/v1/monitors/{id}/pause` | Met le moniteur en pause, sans limite de durée ou pour `minutes` minutes. |
| `POST` | `/api/v1/monitors/{id}/resume` | Reprend les vérifications. |
| `POST` | `/api/v1/monitors/{id}/test` | Lance une vérification manuelle. Réponse `202`. Le résultat apparaît dans les vérifications, sans changer l'état du moniteur. |

`GET /api/v1/monitors/{id}` renvoie deux objets :

- `status` : état courant (`displayState` vaut `up`, `down`, `suspect`, `unknown`, `paused` ou `maintenance`), dernière vérification, dernier temps de réponse, cause de la dernière panne en clair (`lastError`).
- `config` : la configuration, dans le format attendu par `PUT`. Les secrets (mot de passe, jeton, en-têtes sensibles) ne sont jamais renvoyés : seule leur présence est signalée.

### Créer un moniteur

Champs communs :

| Champ | Obligatoire | Rôle |
|---|---|---|
| `name` | oui | Nom affiché dans l'interface et les alertes, 255 caractères au maximum. |
| `type` | oui | `http`, `tcp`, `icmp`, `dns` ou `heartbeat` (tâche planifiée). |
| `site_id` | non | Site auquel rattacher le moniteur. Obligatoire pour un gestionnaire de site. |
| `interval_seconds` | oui | Fréquence : `20`, `30`, `60`, `300` ou `600`. Pour `heartbeat` : `300`, `600`, `1800`, `3600`, `21600`, `43200`, `86400` ou `604800`. |
| `timeout_seconds` | oui | Temps d'attente d'une réponse, de 1 à 60. |
| `max_retries` | oui | Nouvelles tentatives avant de déclarer la panne, de 0 à 10. Ignoré pour `heartbeat`. |
| `retry_interval_seconds` | oui | Délai entre deux tentatives, de 5 à 600. |
| `slow_threshold_ms` | non | Alerte de lenteur : au-delà de ce temps de réponse 3 fois de suite, une alerte part. De 50 à 60 000. |
| `channel_ids` | non | Canaux d'alerte à prévenir. Sans canal, personne n'est prévenu. |
| `domain_check_enabled` | non | Surveille l'expiration du nom de domaine. |
| `domain_thresholds` | non | Jours avant expiration où alerter, par exemple `"30, 15, 7, 3, 1"` (10 valeurs au maximum, de 1 à 365). |

Pour `http` :

| Champ | Rôle |
|---|---|
| `url` | Adresse à contrôler (obligatoire). Une adresse IP privée est refusée, sauf si l'administrateur l'autorise. |
| `method` | `GET` par défaut. `POST`, `PUT`, `PATCH` et `DELETE` demandent `accept_side_effects: true`, car la requête est répétée à chaque vérification. |
| `expected_status` | Codes acceptés, par exemple `"200-299, 301"`. `200-299` par défaut. |
| `headers` | Liste de `{ "name", "value", "sensitive" }`. Un en-tête sensible est chiffré et jamais renvoyé : lors d'une modification, laissez `value` vide pour garder la valeur enregistrée. |
| `body` | Corps de la requête, 64 Kio au maximum. |
| `auth_mode` | `none`, `basic` (`auth_username`, `auth_password`), `bearer` (`auth_token`) ou `api_key` (`auth_header`, `auth_value`). Refusé sur une adresse `http://`. Lors d'une modification, un secret laissé vide garde la valeur enregistrée. |
| `content_match_mode` | `present` ou `absent`, avec `content_match_text` : le texte qui doit être présent ou absent de la page. |
| `assertions` | Vérifications sur une réponse JSON : liste de `{ "path", "operator", "value" }`. Opérateurs : `exists`, `not_exists`, `equals`, `not_equals`, `greater_than`, `greater_or_equal`, `less_than`, `less_or_equal`. |
| `max_redirects` | Redirections suivies, de 0 à 10. 5 par défaut. |

Pour `tcp` : `host` et `port`. Pour `icmp` : `host`.

Pour `dns` : `dns_name`, `dns_record_type` (`A`, `AAAA`, `CNAME`, `MX`, `TXT` ou `NS`), `dns_expected` (valeur attendue, facultative) et `dns_resolver` (résolveur à interroger, si l'instance l'autorise).

Pour `heartbeat` : `heartbeat_grace_minutes`, le temps laissé à la tâche avant de la considérer en retard (de 1 à 1440, 5 par défaut). L'adresse à appeler est affichée sur la fiche du moniteur, voir [Signaler une tâche planifiée](#signaler-une-tache-planifiee).

```bash
curl -X POST https://analytics.example.com/api/v1/monitors \
  -H "Authorization: Bearer pmt_..." \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Site vitrine",
    "type": "http",
    "url": "https://www.example.com/",
    "interval_seconds": 60,
    "timeout_seconds": 10,
    "max_retries": 2,
    "retry_interval_seconds": 15,
    "channel_ids": [1]
  }'
```

### Statistiques et historique

| Méthode | Adresse | Rôle |
|---|---|---|
| `GET` | `/api/v1/monitors/{id}/stats?range=7d` | Disponibilité, temps de réponse, incidents et frise par jour sur la période : `24h`, `7d` (par défaut), `30d` ou `90d`. |
| `GET` | `/api/v1/monitors/{id}/checks?page=1` | Vérifications, de la plus récente à la plus ancienne, 50 par page, avec `page`, `perPage` et `total`. |
| `GET` | `/api/v1/monitors/{id}/incidents` | Les 200 derniers incidents. |
| `GET` | `/api/v1/monitors/{id}/incidents/{incident}/impact` | Estimation des visites perdues pendant la panne, comparées aux semaines précédentes. |

Les jours de `stats` sont calculés en UTC.

### Mettre en pause pendant un déploiement

```bash
curl -X POST https://analytics.example.com/api/v1/monitors/$MONITOR_ID/pause \
  -H "Authorization: Bearer pmt_..."

# ... déploiement ...

curl -X POST https://analytics.example.com/api/v1/monitors/$MONITOR_ID/resume \
  -H "Authorization: Bearer pmt_..."
```

Pour reprendre tout seul après un délai, envoyez `minutes` (de 1 à 10080, soit une semaine). Le moniteur reprend même si le script de déploiement échoue avant l'appel à `resume` :

```bash
curl -X POST https://analytics.example.com/api/v1/monitors/$MONITOR_ID/pause \
  -H "Authorization: Bearer pmt_..." \
  -H "Content-Type: application/json" \
  -d '{"minutes": 15}'
```

`status.pausedUntil` indique alors la date de reprise ; il vaut `null` pour une pause sans limite.

Pour mettre en pause tous les moniteurs d'un site d'un coup, utilisez les adresses du site. La durée est obligatoire : une pause de site est toujours temporaire.

```bash
curl -X POST https://analytics.example.com/api/v1/sites/$SITE_ID/monitors/pause \
  -H "Authorization: Bearer pmt_..." \
  -H "Content-Type: application/json" \
  -d '{"minutes": 15}'

# ... déploiement ...

curl -X POST https://analytics.example.com/api/v1/sites/$SITE_ID/monitors/resume \
  -H "Authorization: Bearer pmt_..."
```

La réponse donne le nombre de moniteurs concernés (`paused` ou `resumed`). Seuls les moniteurs actifs sont mis en pause, et la reprise ne réveille que les pauses temporaires : un moniteur arrêté à la main, sans limite, reste arrêté.

Pour couvrir plusieurs moniteurs ou un créneau qui revient chaque semaine, préférez une [maintenance](#maintenances) : les vérifications continuent, mais aucune alerte ne part et la disponibilité n'est pas pénalisée.

## Signaler une tâche planifiée

Un moniteur de type `heartbeat` ne contrôle rien lui-même : c'est votre tâche (cron, sauvegarde, script) qui appelle son adresse à chaque exécution. Si l'appel n'arrive plus dans la période prévue, augmentée du délai de grâce, le moniteur passe en panne et les alertes partent.

```http
GET /heartbeat/{jeton}
POST /heartbeat/{jeton}
```

Cette adresse ne demande pas de jeton d'API : le jeton qu'elle contient suffit. Elle ne commence pas par `/api`. Copiez-la depuis la fiche du moniteur, visible de ceux qui peuvent le modifier.

Ajoutez l'appel après la commande de la tâche, pour qu'il n'ait lieu qu'en cas de réussite :

```bash
0 3 * * * /opt/scripts/sauvegarde.sh && curl -fsS https://analytics.example.com/heartbeat/... > /dev/null
```

Réponses :

- `200` avec `OK` : signal enregistré. C'est aussi la réponse pour un moniteur en pause, sans effet sur son état.
- `404` : jeton inconnu.
- `429` : plus de 120 appels par minute.

Un moniteur qui vient d'être créé ou repris attend une période complète, plus le délai de grâce, avant de pouvoir être déclaré en panne. Un appel reçu pendant une panne le rétablit dans les secondes qui suivent.

## Canaux d'alerte

| Méthode | Adresse | Rôle |
|---|---|---|
| `GET` | `/api/v1/monitor-notification-channels` | Liste des canaux. |
| `POST` | `/api/v1/monitor-notification-channels` | Crée un canal. Réponse `201`. |
| `GET` | `/api/v1/monitor-notification-channels/{id}` | Un canal. |
| `PUT` | `/api/v1/monitor-notification-channels/{id}` | Modifie un canal. |
| `DELETE` | `/api/v1/monitor-notification-channels/{id}` | Supprime un canal. Réponse `204`. |
| `POST` | `/api/v1/monitor-notification-channels/{id}/test` | Envoie une alerte de test. |

| Champ | Rôle |
|---|---|
| `name` | Nom du canal (obligatoire). |
| `type` | `email`, `discord`, `telegram`, `slack`, `teams`, `ntfy`, `gotify`, `pushover` ou `webhook`. |
| `recipients` | Pour `email` : jusqu'à 20 adresses, séparées par des virgules. |
| `webhook_url` | Pour `discord`, `slack`, `teams` et `webhook` : l'adresse HTTPS qui reçoit les alertes. Pour `ntfy` : l'adresse complète du sujet, par exemple `https://ntfy.sh/mon-sujet`. Pour `gotify` : l'adresse du serveur. |
| `bot_token` | Pour `telegram` : le jeton du bot. Pour `gotify` et `pushover` : le jeton d'application. Pour `ntfy` : le jeton d'accès, seulement si le sujet est protégé. |
| `chat_id` | Pour `telegram` : l'identifiant du chat. Pour `pushover` : la clé d'utilisateur ou de groupe. |
| `enabled` | Active le canal. |
| `is_default` | Coche le canal par défaut sur les nouveaux moniteurs. |
| `weekly_digest` | Pour `email` et `discord` : envoie le résumé hebdomadaire, chaque lundi. Absent, la valeur actuelle est conservée. |
| `regenerate_secret` | Pour `webhook` : génère un nouveau secret de signature. |

Sur Discord, chaque alerte arrive sous forme d'encart coloré (rouge pour une panne, vert pour un rétablissement, orange pour une lenteur), avec la cause, la cible et les heures affichées dans le fuseau de chaque lecteur. Une panne part en priorité haute sur `ntfy`, `gotify` et `pushover`.

Pour un canal `webhook`, la réponse à la création contient `signing_secret` : le secret qui signe chaque envoi. Il n'est renvoyé qu'à la création et lors d'un `regenerate_secret`.

## Maintenances

| Méthode | Adresse | Rôle |
|---|---|---|
| `GET` | `/api/v1/maintenance-windows` | Liste des maintenances. |
| `POST` | `/api/v1/maintenance-windows` | Crée une maintenance. Réponse `201`. |
| `GET` | `/api/v1/maintenance-windows/{id}` | Une maintenance. |
| `PUT` | `/api/v1/maintenance-windows/{id}` | Modifie une maintenance. |
| `DELETE` | `/api/v1/maintenance-windows/{id}` | Supprime une maintenance. Réponse `204`. |

| Champ | Rôle |
|---|---|
| `title` | Titre (obligatoire). |
| `reason` | Explication, affichée sur les pages de statut. |
| `kind` | `once` (une fois) ou `weekly` (chaque semaine). |
| `timezone` | Fuseau des heures indiquées, par exemple `Europe/Paris`. |
| `starts_at`, `ends_at` | Pour `once` : début et fin, au format `2026-12-20T22:00`. |
| `weekdays`, `start_time`, `end_time` | Pour `weekly` : jours de 1 (lundi) à 7 (dimanche), heures au format `HH:MM`. Une fin avant le début couvre la nuit. |
| `monitor_ids` | Moniteurs concernés. |
| `active` | Active la maintenance. |

## Pages de statut

| Méthode | Adresse | Rôle |
|---|---|---|
| `GET` | `/api/v1/status-pages` | Liste des pages. |
| `POST` | `/api/v1/status-pages` | Crée une page. Réponse `201`. |
| `GET` | `/api/v1/status-pages/{id}` | Une page. |
| `PUT` | `/api/v1/status-pages/{id}` | Modifie une page. |
| `DELETE` | `/api/v1/status-pages/{id}` | Supprime une page. Réponse `204`. |

| Champ | Rôle |
|---|---|
| `slug` | Adresse de la page, `/status/{slug}` : lettres, chiffres, `-` et `_`, de 2 à 64 caractères (obligatoire). |
| `title` | Titre (obligatoire). |
| `description` | Texte d'introduction. |
| `logo_url` | Adresse HTTPS du logo. |
| `published` | Rend la page publique. |
| `monitors` | Liste de `{ "monitor_id", "group_name", "display_name" }`, dans l'ordre d'affichage. `display_name` remplace le nom du moniteur sur la page. |

## Import depuis Uptime Kuma

| Méthode | Adresse | Rôle |
|---|---|---|
| `POST` | `/api/v1/monitor-imports` | Envoie une sauvegarde Uptime Kuma (champ `backup`, en `multipart/form-data`, 50 Mo au maximum) et renvoie son analyse. |
| `GET` | `/api/v1/monitor-imports/{id}` | Analyse et résultats d'un import. |
| `POST` | `/api/v1/monitor-imports/{id}/confirm` | Importe les éléments choisis. |
| `POST` | `/api/v1/monitor-imports/{id}/rollback` | Annule l'import. `409` s'il n'est plus annulable. |

La confirmation reçoit les identifiants choisis dans l'analyse (`monitors`, `channels`, `maintenances`, `status_pages`) et `history: true` pour reprendre l'historique des vérifications. Elle répond `409` si l'analyse a expiré : envoyez de nouveau le fichier.

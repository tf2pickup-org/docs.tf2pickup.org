---
title: Migration
---

:::tip

Before doing any migration **back up your database** in case the whole process goes south.

:::

## Version 5

Version 5 lets one instance run several queues, e.g. 6v6 and 9v9 side by side. Each queue lives at `/q/<name>` and admins manage them in the **Admin panel → Queues** section.

### Docker image

Until 5.0 is released, the `latest` image tag still points at version 4: version 5 betas and release candidates are published only under their exact version. To upgrade to one, set the `image` of the `tf2pickup` service in your `docker-compose.yml` to that tag, for example `ghcr.io/tf2pickup-org/tf2pickup:5.0.0-beta.1` (see the [releases](https://github.com/tf2pickup-org/tf2pickup/releases)), then pull and start it.

### Queues

On the first start, version 5 migrates your database:

- `QUEUE_CONFIG` becomes your instance's only enabled queue, e.g. `auto-6v6`. It takes over your map pool and the queue settings from the admin panel.
- All your past games, player skills and stats are tagged with that gamemode.

The other queues are created too, but disabled. `QUEUE_CONFIG` is read only by these upgrade migrations. It defaults to `6v6`, so **a 9v9 or ultiduo instance must set it in `.env` before the first start of version 5**; otherwise its games, skills and stats are tagged as 6v6 and its map pool goes to the 6v6 queue. After the first start it isn't used anymore and queues are managed in the admin panel.

### Whitelists

The global whitelist (**Admin panel → Server configuration**) stays. On top of it, every queue can have a whitelist of its own; see [Managing queues](/docs/website-settings#managing-queues).

If you ran a 5.0 pre-release that had per-gamemode whitelists, each of them moves to the queues of its gamemode that have no whitelist of their own. Per-gamemode whitelists are gone after that.

### Admin panel

The admin panel was reorganized. Old addresses redirect to the new ones, but update your bookmarks:

| Old address | New address |
|-------------|-------------|
| `/admin` | `/admin/queues` |
| `/admin/map-pool`, `/admin/scramble-maps` | the default queue's **Maps** tab, `/admin/queues/<slug>/maps` |
| `/admin/player-restrictions`, `/admin/bypass-registration-restrictions` | `/admin/registration` |
| `/admin/miscellaneous` | `/admin/discord` (the Discord invite link lives there now) |

The separate tf2-quick-server page (`/admin/game-servers/tf2-quick-server`) was removed. Its settings are in the **TF2 QuickServer** section of **Admin panel → Game servers**, see [tf2-quick-server integration](/docs/final-touches#tf2-quick-server-integration).

Join and rejoin gameserver timeouts moved from the Games page to **Admin panel → Match rules**.

### Merging two instances

With multiple queues, one instance can host several gamemodes. If you run two instances today (for example `tf2pickup.eu` for 6v6 and `hl.tf2pickup.eu` for 9v9), you can merge one into the other with a script that ships in the Docker image.

The instance you keep is the **primary** one. The one you fold into it is the **incoming** one.

#### What gets merged

- **Queues** are matched by their slug (`auto-9v9`, `auto-6v6`, …). An enabled incoming queue whose counterpart on the primary is disabled brings its settings and map pool over, and the primary's queue gets enabled. If the primary's queue is already enabled, it keeps its own settings and map pool, and the incoming games are simply added to it. An incoming queue the primary doesn't have is added, if it is enabled or has games.
- **Games** keep the primary's numbering: the incoming games are renumbered to continue after the primary's last game. Old game links can be redirected to the new numbers (see [Keep old game links working](#keep-old-game-links-working)).
- **Players** are matched by their Steam ID. Their game counts from both instances add up. Skill and ELO are kept per gamemode; where both instances have them for the same gamemode, the primary's values win. Their bans, chat mutes and history from both instances are kept. Player verification and rule acceptance carry over too: a player known only to the incoming instance keeps its flags, and a player on both counts as verified, or as having accepted the rules, if they were on either instance. Such players can join the primary's queues that require verification without being verified there, and they aren't asked to accept the primary's rules.
- **Game logs, logs.tf links, chat and the activity log** come along too.
- **Player action logs** come along as well, including the players' IP addresses and browser user agents. After the merge, the primary instance's super-users can see all of them, so the admins of both instances should agree to this before merging.
- The incoming **games** carry the RCON passwords of the game servers they were played on, so the primary instance's operators can read them after the merge.
- **Admin panel settings**: the incoming instance's default player skill carries over only for the gamemodes of the queues the merge adds or enables, and only where the primary has no default skill of its own for that gamemode. If the incoming instance has a global whitelist that differs from the primary's, the queues the merge adds or enables that have no whitelist of their own get it as their queue whitelist. Everything else is the primary's.

What does **not** come over:

- **Roles.** A player known only to the incoming instance arrives without roles. A player on both keeps their primary roles. Re-grant admin roles to the incoming instance's staff after the merge.
- **Game servers**, Discord, Twitch, rules, privacy policy and other admin panel settings of the incoming instance. Set up anything you still need on the primary.

#### Before you start

- **Rehearse first.** Restore both pre-upgrade backups (see [Backups and restore](#backups-and-restore)) into a spare MongoDB and run the whole procedure there, including `--dry-run`, before you touch production.
- Plan for **downtime** on both instances.
- **Back up both databases** before you upgrade them, and the primary again after its upgrade, see [Backups and restore](#backups-and-restore).

#### Database commands

The commands below assume the MongoDB service in `docker-compose.yml` is called `mongodb`, as in the [current templates](/docs/site-components-deployment#docker-composeyml-for-the-website-only). If you followed the [Version 4](#version-4) migration, it is probably called `mongo`: replace `mongodb` with your service name both in the `docker compose exec` commands and in the MongoDB URIs, where it is the database's hostname. Run the commands from each instance's Compose project directory (the one with `docker-compose.yml` and `.env`).

They use a MongoDB user that can read and write every database, such as the `root` user the Bitnami image creates from `MONGODB_ROOT_PASSWORD`. The app user from `MONGODB_URI` isn't enough: it only has access to its own database. So that the password never shows up in the process list or your shell history, the MongoDB tools read it from a config file. On each host, set `umask 077` (so that the files you create below are readable only by you), then create `~/merge-root.yaml` with a text editor, containing one line; URL-encode the password if it has special characters:

```yaml
uri: mongodb://root:<root password>@mongodb/?authSource=admin
```

Each command that needs it copies it into the MongoDB container first, and deletes it there afterwards.

#### Backups and restore

Take each backup into its own file, so a later backup never overwrites an earlier one:

```sh
umask 077
mkdir -p ~/merge-backups
docker compose exec -T mongodb sh -c 'umask 077 && cat > /tmp/merge.yaml' < ~/merge-root.yaml
docker compose exec -T mongodb mongodump --config=/tmp/merge.yaml --db=tf2pickup --archive --gzip \
  > ~/merge-backups/primary-before-upgrade.dump.gz
docker compose exec -T mongodb rm /tmp/merge.yaml
```

Replace `tf2pickup` with the database name from the instance's `MONGODB_URI`. Name the files after the instance and the step: `primary-before-upgrade`, `incoming-before-upgrade` (on the incoming instance's host) and `primary-after-upgrade` (see [step 1](#1-upgrade-both-instances-to-the-same-version)).

To restore a backup, drop the database and restore the archive into it. The MongoDB shell reads the login from a file too: create `~/merge-drop.js` with a text editor, with your root password and database name:

```js
db.getSiblingDB('admin').auth('root', '<root password>'); db.getSiblingDB('tf2pickup').dropDatabase()
```

Then, with the instance stopped:

```sh
docker compose exec -T mongodb mongo --quiet < ~/merge-drop.js
docker compose exec -T mongodb sh -c 'umask 077 && cat > /tmp/merge.yaml' < ~/merge-root.yaml
docker compose exec -T mongodb mongorestore --config=/tmp/merge.yaml --archive --gzip \
  < ~/merge-backups/primary-after-upgrade.dump.gz
docker compose exec -T mongodb rm /tmp/merge.yaml
```

On MongoDB 6 and newer, the shell is `mongosh` instead of `mongo`.

#### 1. Upgrade both instances to the same version

The script refuses to run unless both databases are on the same version, and that version must include database migration `033-move-gamemode-whitelists-to-queues` (early 5.0 alphas are refused even when both instances run the same one). Set both instances' `image` to the same version 5 tag (see [Docker image](#docker-image); `latest` still means version 4 before 5.0 is out), start each one once so it migrates its database, and then stop them:

```sh
docker compose pull tf2pickup
docker compose up -d tf2pickup
# wait until the site is up, then:
docker compose stop tf2pickup
```

Then back up the primary's database again, into `~/merge-backups/primary-after-upgrade.dump.gz` (see [Backups and restore](#backups-and-restore)). If the merge fails, this post-upgrade backup is the one you restore before you retry: the pre-upgrade backup brings the primary back to version 4, and the script refuses to merge it with the version 5 copy of the incoming database.

:::caution

The first start on version 5 turns `QUEUE_CONFIG` into that instance's queue and tags all its past games with that gamemode. Make sure `QUEUE_CONFIG` is set correctly on **each** instance (e.g. `6v6` on the primary, `9v9` on the incoming one) before this step.

:::

Both instances must also have **no game in progress**. The script checks this and refuses to run otherwise.

#### 2. Copy the incoming database next to the primary

The script needs to reach both databases. The simplest way is to restore the incoming database into the primary's MongoDB under a different name.

The copy leaves out the incoming instance's static game servers, signing keys, secrets and certificates, which the merge doesn't use. It still contains everything the merge reads, so make sure the admins of both instances agree before you hand it over:

- the player action logs, with players' IP addresses and browser user agents,
- the games, which record each game server's RCON password; the merge copies them, so the primary instance's operators can read the incoming game servers' RCON passwords,
- the admin panel settings, including the Mumble server password; the merge doesn't copy those, and the copy is dropped after the merge (see [step 5](#5-start-the-primary)).

On the incoming instance's host:

```sh
umask 077
docker compose exec -T mongodb sh -c 'umask 077 && cat > /tmp/merge.yaml' < ~/merge-root.yaml
docker compose exec -T mongodb mongodump --config=/tmp/merge.yaml --db=tf2pickup --archive --gzip \
  --excludeCollection=staticgameservers --excludeCollection=keys --excludeCollection=secrets \
  --excludeCollection=certificates --excludeCollection=mumble.verificationcodes \
  > ~/incoming.dump.gz
docker compose exec -T mongodb rm /tmp/merge.yaml

# copy the archive to your home directory on the primary instance's host
scp -p ~/incoming.dump.gz primary.example.com:incoming.dump.gz
```

On the primary instance's host, restore it as `tf2pickup-hl`:

```sh
umask 077
docker compose exec -T mongodb sh -c 'umask 077 && cat > /tmp/merge.yaml' < ~/merge-root.yaml
docker compose exec -T mongodb mongorestore --config=/tmp/merge.yaml --archive --gzip \
  --nsFrom='tf2pickup.*' --nsTo='tf2pickup-hl.*' < ~/incoming.dump.gz
docker compose exec -T mongodb rm /tmp/merge.yaml
```

Replace `tf2pickup` in `--db` and `--nsFrom` with the database name from the incoming instance's `MONGODB_URI`.

#### 3. Do a dry run

Run the script from the primary's image, pointing it at both databases and at the incoming instance's domain. Type the two URIs at the prompts, so they stay out of your shell history and the process list, e.g. `mongodb://root:<root password>@mongodb/tf2pickup?authSource=admin` and `mongodb://root:<root password>@mongodb/tf2pickup-hl?authSource=admin` (with your MongoDB service name as the hostname, see [Database commands](#database-commands)). `-e NAME` without a value passes the variable from your shell. `--dry-run` only reports what it would do:

```sh
read -rs -p 'MERGE_PRIMARY_URI: ' MERGE_PRIMARY_URI && echo && export MERGE_PRIMARY_URI
read -rs -p 'MERGE_INCOMING_URI: ' MERGE_INCOMING_URI && echo && export MERGE_INCOMING_URI

docker compose run --rm \
  -e MERGE_PRIMARY_URI \
  -e MERGE_INCOMING_URI \
  -e MERGE_SOURCE_HOST=hl.tf2pickup.eu \
  tf2pickup node dist/src/merge-instances/run.js --dry-run
```

| Variable | Description |
|----------|-------------|
| `MERGE_PRIMARY_URI` | MongoDB URI of the primary instance's database. Its user must be able to read and write that database. |
| `MERGE_INCOMING_URI` | MongoDB URI of the copy of the incoming instance's database. Its user must be able to read it. |
| `MERGE_SOURCE_HOST` | The incoming instance's domain, without `https://`. Old game links are redirected by it. |

Each URI names its own authentication database with `authSource`. The primary's app user from its `MONGODB_URI` has no access to `tf2pickup-hl`, so the example uses the `root` user for both.

The output looks like this:

```
[merge] (dry run) queue auto-9v9: takes the incoming settings and maps, and gets enabled
[merge] (dry run) games: 5034 + 2815, the incoming ones renumbered from 5035
[merge] (dry run) games.roundprogress: 0 incoming
[merge] (dry run) games.substituterequests: 0 incoming
[merge] (dry run) games.deferredkicks: 0 incoming
[merge] (dry run) logstf.logs: 2660 incoming
[merge] (dry run) activitylog: 3005 incoming
[merge] (dry run) players: 529 merged, 710 added
[merge] (dry run) configuration: games.default_player_skill
[merge] (dry run) no changes made
```

Check that the queues, game numbers and player counts are what you expect.

#### 4. Merge

Run the same command without `--dry-run`. It should end with `[merge] done`. On a real-world pair of instances (~7,800 games, ~2,200 players) it takes well under a minute.

The script refuses to merge a `MERGE_SOURCE_HOST` again once it has merged games from it. An incoming instance without games leaves no such mark, so a second run would copy its chat and history again. Don't rely on the check: if a run fails, or you aren't sure it finished, restore the primary from `~/merge-backups/primary-after-upgrade.dump.gz` (see [Backups and restore](#backups-and-restore)) before you run the script again, even if the script would accept the domain.

#### 5. Start the primary

```sh
docker compose up -d tf2pickup
```

If the two instances ran different queues (e.g. `auto-6v6` and `auto-9v9`), both should now appear at the top of the queue page. Then:

- re-grant admin roles to the incoming instance's staff,
- add the incoming instance's game servers, if you still want to use them,
- once you're done, drop the `tf2pickup-hl` database from the primary's MongoDB, delete `~/incoming.dump.gz`, `~/merge-root.yaml` and `~/merge-drop.js` on both hosts, and shut the incoming instance down. Keep or delete `~/merge-backups` as you would any other database backup.

#### Keep old game links working

The primary redirects `https://tf2pickup.eu/games/42?i=hl.tf2pickup.eu` to the new number of the incoming instance's game 42. Use it to rewrite old links, e.g. from your Discord.

To keep links like `https://hl.tf2pickup.eu/games/42` working, keep the old domain and its certificate, and redirect it to the primary's domain with the `i` parameter in your [reverse proxy](#reverse-proxy):

```nginx
server {
    listen 443 ssl;
    server_name hl.tf2pickup.eu;

    ssl_certificate /etc/letsencrypt/live/hl.tf2pickup.eu/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/hl.tf2pickup.eu/privkey.pem;

    location ~ ^/games/(\d+)$ {
        return 301 https://tf2pickup.eu/games/$1?i=hl.tf2pickup.eu;
    }
}
```

Don't add the old domain to the primary's `server_name` instead: the primary would redirect `https://hl.tf2pickup.eu/games/42` to the new number on the same old domain, where it would be taken for another old number and redirected again, to the wrong game.

## Version 4

Version 4 is a complete rewrite of tf2pickup.org. The previously separate [client](https://github.com/tf2pickup-org/client) and [server](https://github.com/tf2pickup-org/server) repositories have been merged into a single [monolith](https://github.com/tf2pickup-org/tf2pickup). This simplifies deployment significantly — there is now only one Docker image and one application port.

### New Docker image

The separate frontend and backend containers are replaced by a single image:

```
ghcr.io/tf2pickup-org/tf2pickup:latest
```

The application serves both the UI and the API on **port 3000**. Remove the old `frontend` and `backend` containers from your `docker-compose.yml` and replace them with a single service:

```yaml
services:
  tf2pickup:
    image: ghcr.io/tf2pickup-org/tf2pickup:latest
    restart: always
    env_file: .env
    ports:
      - '3000:3000'    # HTTP
      - '9871:9871/udp' # Log relay
    depends_on:
      - mongo
```

### Redis is no longer needed

Version 4 does not use Redis. You can remove the Redis container from your `docker-compose.yml` and delete `REDIS_PASSWORD` and `REDIS_URL` from your `.env` file.

### Environment variables

Several environment variables have changed:

#### Removed

| Variable | Notes |
|----------|-------|
| `API_URL` | Replaced by `WEBSITE_URL` |
| `CLIENT_URL` | Replaced by `WEBSITE_URL` |
| `BOT_NAME` | No longer needed |
| `REDIS_PASSWORD` | Redis is no longer used |
| `REDIS_URL` | Redis is no longer used |

#### New

| Variable | Description |
|----------|-------------|
| `WEBSITE_URL` | Full URL where the instance is accessed (e.g. `https://tf2pickup.eu`). Replaces both `API_URL` and `CLIENT_URL`. |
| `WEBSITE_BRANDING` | _(optional)_ Name of the branding profile to use for logos and favicons. See [custom branding](custom-branding) for details. |
| `NODE_ENV` | Set to `production` for production deployments. |
| `LOG_LEVEL` | Logging level. Possible values: `fatal`, `error`, `warn`, `info`, `debug`, `trace`. Defaults to `info`. |
| `THUMBNAIL_SERVICE_URL` | Map thumbnail service URL. Defaults to `https://mapthumbnails.tf2pickup.org`. |
| `UMAMI_SCRIPT_SRC` | _(optional)_ Umami analytics script URL. |
| `UMAMI_WEBSITE_ID` | _(optional)_ Umami analytics website ID. |

#### Changed

| Variable | What changed |
|----------|-------------|
| `LOG_RELAY_ADDRESS` | Was the API hostname (e.g. `api.tf2pickup.eu`). Now should be set to your public hostname, without the port (e.g. `tf2pickup.eu`); the port is taken from `LOG_RELAY_PORT`. |

#### Unchanged

These variables work the same as before: `TZ`, `WEBSITE_NAME`, `MONGODB_URI`, `STEAM_API_KEY`, `LOGS_TF_API_KEY`, `KEY_STORE_PASSPHRASE`, `SUPER_USER`, `GAME_SERVER_SECRET`, `LOG_RELAY_PORT`, `DISCORD_BOT_TOKEN`, `TWITCH_CLIENT_ID`, `TWITCH_CLIENT_SECRET`, `SERVEME_TF_API_ENDPOINT`, `SERVEME_TF_API_KEY`.

### Reverse proxy

Since the application now serves everything on a single port, you no longer need a separate `api.` subdomain. Update your Nginx configuration to proxy all traffic to port 3000:

```nginx
server {
    listen 443 ssl;
    server_name tf2pickup.eu;

    ssl_certificate /etc/letsencrypt/live/tf2pickup.eu/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/tf2pickup.eu/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

You can remove the old `api.tf2pickup.eu` server block and DNS record.

### Database migration

Version 4 runs database migrations automatically on startup using [umzug](https://github.com/sequelize/umzug). No manual migration steps are needed — just start the new container and it will migrate your data.

### Twitch OAuth redirect URL

If you use Twitch integration, update the OAuth redirect URL in the [Twitch Developer Console](https://dev.twitch.tv/console) from:

```
https://api.tf2pickup.eu/twitch/auth/return
```

to:

```
https://tf2pickup.eu/twitch/auth/return
```

### Game server connector

If your game servers use the [connector](https://github.com/tf2pickup-org/connector) plugin, update the `sm_tf2pickuporg_api_address` cvar to point to your new single-domain URL instead of the old `api.` subdomain. For example:

```
sm_tf2pickuporg_api_address "https://tf2pickup.eu"
```

### Discord invite link

The Discord invite link is no longer part of the website branding. After upgrading, go to the **Admin panel → Miscellaneous** section and fill in your Discord invite link there.

---

## Version 10

:::info
The sections below describe migrating from older v3 versions (v9 → v10). If you are already on version 4, you can skip this entire section.
:::

### Website name

We introduced a new environment variable, `WEBSITE_NAME`. It identifies your _tf2pickup.org_ instance uniquely; for now, it will be used by the new [logs.tf](https://logs.tf/) uploader, but more use-cases are surely coming.

```env
WEBSITE_NAME=tf2pickup.eu
```

We also added support for expansion of environment variables, so now you can re-use your `WEBSITE_NAME`, for example:

```env
BOT_NAME=${WEBSITE_NAME}
```

### Redis

The new version requires a [Redis](https://redis.io/) database; it is used to cache some data and store game logs. Follow [site components deployment](site-components-deployment#docker-composeyml-for-the-website-only) documentation to learn how to set it up.

```env
REDIS_URL=redis://tf2pickup-eu-redis:6379
```

### logs.tf

Version 10 comes with an integrated [logs.tf](https://logs.tf/) uploader that captures in-game logs and uploads them when a match ends. It also lets you
access game server logs directly via the webpage.

For the integration to work, you need to grab your API key [here](https://logs.tf/uploader) and put it in your .env file:

```env
LOGS_TF_API_KEY=your_logs_tf_api_key
```

Uploading logs via the backend means that you need to disable log upload on your gameservers; otherwise all the logs are going to be doubled.
To disable uploading logs to logs.tf on your gameservers empty the `LOGS_TF_APIKEY` env variable:

```env
# gameserver.env
LOGS_TF_APIKEY=
```

### KEY_STORE_PASSPHRASE typo

In older versions of the tf2pickup.org project there was a typo in the environment file that we have fixed in version 9. However, the typo was still allowed alongside the correct variable name. We got rid of the typo in version 10, so make sure you take care of it in your .env file.

```env
# Old variable name, wrong
# KEY_STORE_PASSPHARE=

# New variable name, typo fixed
KEY_STORE_PASSPHRASE=
```

### Review privacy policy

To be compliant with the [GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation) we added a new document - privacy policy. It is stored on the server and can be edited via your admin panel. It is short and contains only necessary information, so please take a look at it and **update the link to your website**, as it defaults to [tf2pickup.pl](https://tf2pickup.pl/).

![edit-privacy-policy](/img/content/final-touches/edit-privacy-policy.png)

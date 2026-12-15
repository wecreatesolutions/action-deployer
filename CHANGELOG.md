# v2.0.17
* no data to Deployer's servers: `DO_NOT_TRACK=true` turns off the usage stats Deployer posts at the start of every run
  (deployer.org/api/stats: Deployer/PHP version, recipe names, host count, sha1 of the repository url) and
  `DO_NOT_SHOW_BANNER=true` the text it fetches from deployer.medv.io after a successful run (e.g. a Christmas message
  in the deploy log). The update check (deployer.org/check-updates/<version>) remains: it has no switch and sends only
  the version
* Makefile: builds, tests and pushes a `linux/amd64` image (the platform of the GitHub runners), also on an arm64 machine
  (`PLATFORM=…` to override)

# v2.0.16
* wcs: new task `deploy:node-cleanup` after `deploy:cleanup`: `nvm install 22` (or a major in .nvmrc) added every new
  patch release next to the old ones (up to 14 node versions, 2.7 GB, on one server). Each deploy with a frontend build
  now writes the exact node version it used to `~/.nvm/wcs-node-in-use/<deploy path>`, and uninstalls every installed
  version that no app on the host has written there; files of apps whose `current` is gone are dropped. Hosts with
  several apps (keyplan + service-engine) keep the version of each app. Skipped with a warning while an app next to this
  one (`<parent of deploy_path>/<app>/current` with a package.json) has not written its version yet, e.g. before its
  first deploy with this image. A failure only gives a warning. Option `node_cleanup` (default true) turns it off; an
  app with it off (or with `frontend_build` off, e.g. a custom build task) writes no version and drops the one it
  wrote earlier, so the cleanup then stays skipped for every other app on that host (an old file would protect a
  version the app no longer uses and expose the one it uses now)

# v2.0.15
* waf: new task `deploy:migrate-after` for expand/contract migrations (e.g. dropping a table the previous release still
  writes to): `waf:migration:migrate --after` (waf-framework >= 7.15.0) after the symlink, the php-fpm reload and the
  messenger restart, so the previous release no longer serves requests or consumes messages. Only when the release has
  `application/utils/migration/migrations-after.php`, not on batch hosts. Option `migrate_after_delay` (default 5 s)
  lets running requests of the previous release finish first. A failure leaves the new release live and fails the
  deploy; the next deploy runs the after-migrations again, so they must be idempotent (service-engine, keyplan)

# v2.0.14
* `keep_releases` per stage: a staging host keeps only the current release (`keep_releases_staging`, default 1), a
  production host keeps 5 (`keep_releases_production`, default 5). A rollback on staging is a re-run of the workflow run
  of the previous deploy. A project or host can set either option, or `keep_releases` itself for a fixed number.
  Staging hosts remove their older (Deployer 8) releases at their next deploy

# v2.0.13
* php 8.4.28 (was 8.4.27): base image `php:8.4.28-cli-alpine`

# v2.0.12
* `node_version` also reads the `.node-version` of the release (after `.nvmrc`, before the default `'22'`): Vite+ /
  platform-tooling pin node there, nvm does not read it, so such a project was built with node 22 (keyplan)
* `npm_install_command` defaults to `npm ci` when the release has a `package-lock.json` (else `npm install`): the deploy
  installs exactly the locked tree that QA tested and fails when the lock and package.json are out of sync, instead of
  rewriting the lock on the server. Checked with `npm ci --dry-run`: agileview, automation, bouwmeester and
  service-engine are in sync; yarn projects (keyplan) set their own command

# v2.0.11
* waf: `messenger_setup_transports` defaults to true when `messenger_systemd_unit` is set for the project (or the host),
  no longer only on the host itself. A web host with `->set('messenger_systemd_unit', null)` (no consumers) next to a
  batch host (no migration) ran setup-transports nowhere (keyplan)

# v2.0.10
* symfony: option `asset_map_compile` (default: true when the release has an `importmap.php`, AssetMapper) runs
  `asset-map:compile` in the new task `deploy:asset-map-compile`, after the frontend build and before the symlink, not on
  batch hosts; the cache is cleared afterwards (`deploy:cache:clear-after-build` now also runs when the assets were
  compiled). Replaces an own task `after('deploy', 'asset-map:compile')`, which ran after the symlink (automation)

# v2.0.9
* messenger for symfony too: the options `messenger_systemd_unit`, `messenger_restart_roles`,
  `messenger_setup_transports` and the tasks `deploy:messenger-restart` (after deploy:symlink) and
  `deploy:messenger-setup-transports` moved from waf.php to the shared recipes/wcs.php, so a Symfony project only needs
  `set('messenger_systemd_unit', '<app>-messenger@*');` (agileview-api, kaart #95)
* waf: unchanged behaviour, `messenger_setup_transports` stays true when a unit is set; setup-transports is now its own
  task after deploy:migrate (still skipped on batch hosts)
* symfony: `messenger_setup_transports` defaults to false (transport table via a doctrine migration), when true it runs
  after database:migrate
* docs: user units of the deploy user need lingering (`loginctl enable-linger <user>`)

# v2.0.8
* symfony: the cache is cleared (and warmed up) again after `deploy:build-frontend`. The `cache:clear` of the composer
  scripts runs during deploy:vendors, before the build, so e.g. the vite entrypoints (pentatrion_vite `cache: true`) were
  cached from a missing build; Deployer's own `deploy:cache:clear` only runs with `--no-scripts` (agileview-api, QA #246)
* `node_version` defaults to the `.nvmrc` of the release when it has one, `'22'` otherwise (bluebricks: v22.18.0,
  beleidsportaal and agileview-api: v24)
* `bin/composer` defaults to the first of `/usr/local/bin/composer2`, `/usr/bin/composer`, `/usr/local/bin/composer`,
  `command -v composer`, so a host override for composer2 is no longer needed
* not added: `chmod +x node_modules/.bin/*`. It was needed in 1.x because copy_dirs took node_modules from the previous
  release and the permission step set every file to 0644; 2.x copies only vendor and skips node_modules

# v2.0.7
* waf: `dotenv_dump` passes the APP_ENV of `shared/.env.local` to `dotenv:dump` (`dotenv:dump staging`). Since 2.0.4 it
  ran without an env, so the command used its default (prod in sef-core): the `.env.local.php` it writes wins over the
  `.env.local`, so a staging host ran with APP_ENV=prod (found on bouwmeester-bouwcloud staging, QA #246). The deploy
  stops when `shared/.env.local` has no valid APP_ENV, instead of dumping a wrong env

# v2.0.6
* waf: `deploy:messenger-restart` no longer warns "messenger:stop-workers failed" on every deploy: Deployer's `test()`
  compares the whole output with its marker, so the `[OK]` line of stop-workers counted as a failure. stop-workers and
  the systemctl restart now use `run()`; a real failure still gives a warning, with the error output (found on the first
  bouwmeester-bouwcloud staging deploy, QA #246)

# v2.0.5
* waf: no `deploy:assets-install` (and no assets_install options) anymore: the composer scripts of the project run
  `assets:install` during deploy:vendors, with `--install-new-ui` for the projects with the new ui

# v2.0.4
* no `app_env` anymore: APP_ENV comes from the shared .env.local on the server (like Symfony), the deploy log shows
  it; writable_dirs `var/cache` + `var/log`, cache clear `var/cache/*`, `dotenv:dump` without env
* acl only: a host without setfacl stops the deploy instead of falling back to chmod 0777
* NODE_AUTH_TOKEN only for `npm install`, as a deployer secret (no longer in the env of every server command)
* GITHUB_TOKEN via stdin to curl (not in the process list of the server), curl -f, REVISION file in the release
* keep_releases 5 (deployer 8 default 10), release name continues after the highest of latest_release and the release
  dirs, no default deploy_path
* github release: tagged on the deployed commit, a missing app version or failing api call is a warning
* php_fpm_service from bin/php (e.g. php8.4-fpm), no second deploy:writable (the default acl covers new files)
* waf: options assets_install / assets_install_options (default --install-new-ui --always-copy-assets) and
  messenger_setup_transports, warnings when the messenger restart fails
* symfony: database:migrate skips batch hosts; docs: use `{{bin/console}}` without `{{bin/php}}`
* setup-permissions skips vendor and node_modules, no double output (writeln(run())), slack only with a non-empty
  SLACK_WEBHOOK_TOKEN, a warning for unsupported COMPOSER_AUTH_JSON keys
* ProjectUtils: typed, QA cards in the changelog (`\#QA-123` / `\QA-#123`), no symfony/yaml: the image has no
  composer and vendor anymore
* deploy.sh: StrictHostKeyChecking accept-new, no google dns override, curl -f; deployer.phar checked against its
  sha256; removed entrypoint.sh, action.yaml, composer.json/lock and the unused apk packages
* Makefile: no ECR, `release` pushes the version tag only, `release-latest` also latest
* README rewritten

# v2.0.3
* writable dirs with acl (www-data + the deploy user, default acl for files created later) when the host has
  setfacl, chmod 0777 with a warning otherwise; http_user www-data (acl tested on the test server, keyplan-platform,
  keyplan-batch, bouwmeester.bouwcloud.org and admin.bluebricks.nl)
* new `recipes/symfony.php` (deployer 8, replaces wab-symfony.php): deployer's recipe/symfony.php + the shared wcs
  config, app version from config/packages/app.yaml, database:migrate before the symlink, copy_dirs vendor only
* shared config of waf.php and symfony.php in `recipes/wcs.php`: server env (composer superuser, NODE_AUTH_TOKEN),
  writable acl, frontend build (`node_version` null uses .nvmrc), php-fpm reload, hostHasRole()
* hosts with role label `batch` get no frontend build (`frontend_build_skip_roles`), the php-fpm reload is skipped
  when the service does not run on the host (warning when it does run on a batch host); the waf migration already
  skipped batch hosts
* removed the deployer 6 recipes sef.php, wab-symfony.php, wab-react.php, wab-reactV2.php and their bootstrap; the
  deployer 8 bootstrap is now `recipes/bootstrap_github_action.php` (projects on these recipes keep image 1.1.20)

# v2.0.2
* waf: `sef_env` is now `app_env` (host config `->set('app_env', 'staging')`, `{{app_env}}`), info line "using APP
  environment"
* deploy.sh: verbose (-v) by default again, every task stays folded in the GitHub log

# v2.0.1
* deploy.sh: `--ansi` (colors in the GitHub log), normal verbosity unless INPUT_VERBOSELEVEL is set (deployer 8 prints
  every command with -v)
* waf: tar without -v, slack shows the host again ({{hostname}}), duration of the whole deploy (deployer 8 runs tasks
  in worker processes)

# v2.0.0
* image `ghcr.io/wecreatesolutions/action-deployer:2.0.0-8.4.27-cli-alpine` (was `wimwinterberg/action-deployer`)
* php 8.4.27, deployer 8.0.5 (was 6.8.0), deprecation notices hidden in the deploy log
* new recipe `recipes/waf.php` (deployer 8) with its bootstrap `recipes/bootstrap_github_action_v8.php`: everything of
  sef.php plus the config the waf projects shared in their deploy.php
  * hosts use labels: `->setLabels(['stage' => 'staging'])`, batch hosts `'role' => 'batch'`
  * COMPOSER_ALLOW_SUPERUSER and NODE_AUTH_TOKEN (from the workflow env) on the server
  * var/log writable, deploy:writable again before deploy:symlink
  * waf:migration:migrate, frontend build (nvm install/use, npm install, assets:install, build), optional dotenv:dump
  * optional messenger (setup-transports, consumer restart per systemd unit), php-fpm reload for the opcache
  * releases continue after the highest deployer 6 release
  * composer http-basic password no longer in the deploy log
* sef.php and wab-*.php stay deployer 6 recipes: use image 1.1.20 for those
* removed deployer/recipes (php ~7.0), symfony/yaml 7.4

v1.1.20
* using php 7.4
* using google dns server

# v1.1.7
* added ScriptHandler SEF logic to deployer
* composer install, cache:clear, migration, init cache
* update deployer to version 6.8.0
 
# v1.0.2
* added shared logic for sef projects

# v1.0.0
* removed node, npm, yarn
* added make for building docker image
* added duration in slack message
* should use pre build docker image

# v0.0.14
* Added node, npm and yarn to docker

# v0.0.13
* Add verbose level

# v0.0.12
* Added custom tasks for sf - crobjob scanning and encore build

# v0.0.11
* Sym-linking the build directory instead of copying

# v0.0.10
* Added shared .env.local file used for building
* Added symlink for private_html (used for https)

# v0.0.9
* Altered build process. Also copying build files instead of symlinking

# v0.0.8
* Added wab-react. Used for apps and react websites 

# v0.0.7
* Added setup permissions
* Added deploy additional info
* Added slack notification when deployment starts
* Display task info when creating github release

# v0.0.6
* Support for WAB SF4 projects
* Moved shared tasks from SEF to bootstrap
* Set write mode to chmod since ACL is enabled default for IPS containers
* Copy vendor directory for SF

# v0.0.5
* Added functionality to create a release
* Added functionality to set composer authentication

# v0.0.4
* Added failure slack message
* Added supported role batch - will not run migration
* Forces annsicon for coloring support in github

# v0.0.3
* download deploy configuration from repo

# v0.0.2
* fixed typo in var
* adjusted slack message

# v0.0.1
* Initial version

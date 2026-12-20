# libreav.org site configuration

Public export of the Drupal configuration for [libreav.org](https://libreav.org),
a catalogue of free/libre audio software for Linux.

## Scope

- Drupal 11 config-sync export (`drush cex`), refreshed nightly by cron.
- Config only - no code, content, or database. See the
  [project page](https://libreav.org) for the site itself.

## Excluded

- `settings.php` and anything containing credentials. Secrets are stored as
  empty strings in the DB and provided at runtime via an untracked
  `settings.secrets.php` include, so exports are clean by construction.
- `captcha_questions.settings.yml`, `autoban.*.yml`, `advban.*.yml` -
  antispam/defense configuration, withheld (see `.gitignore`). Publishing
  captcha answers and ban logic would render them ineffective.
- `rename_admin_paths.settings.yml` and `social_auth.settings.yml` - the
  renamed admin/user paths are intentional security-through-obscurity.
  Excluded material is versioned in a separate private repository.

## Notes

This repository is publish-only; it is not used for imports (`drush cim`) and
the sync directory is not the deployment path for the live site.

Every commit is preceded by a credential scan; the export pipeline refuses to
commit if a password, secret, key or token-shaped value is non-empty.

The Google OAuth client ID in the YouTube feed type is a public identifier,
not a credential. The client secret and developer key are empty in the export
and injected at runtime.

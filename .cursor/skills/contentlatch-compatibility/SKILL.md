---
name: contentlatch-compatibility
description: >-
  Evaluates ContentLatch against explicitly requested WordPress, PHP, and
  optional integration versions. Uses isolated environments and reports an
  executed, documentation-based, and untested matrix. Use only when the user
  explicitly requests the contentlatch-compatibility skill.
disable-model-invocation: true
---

# ContentLatch compatibility

Compare the plugin with the versions the user names. Do not invent extra versions to install.

## Declared requirements

Read these from the current revision. Do not copy numbers from this skill.

- Plugin header and `readme.txt`: `Requires at least`, `Requires PHP`, `Tested up to`
- `ContentLatch\Plugin::MIN_PHP`, `MIN_WP`, and `MIN_ACF`
- `composer.json` `require.php`
- `.github/workflows/tests.yml` `php-version`
- Readme statements of which editors and ACF field types are supported, optional, or Pro-only

If the user did not name a version, report that declared set and stop. Do not upgrade anything "to be thorough."

## Limits

Never upgrade or replace the saved site at `/opt/contentlatch-dev/wordpress`, its PHP, or its plugins. That site may appear in the matrix only as the runtime it already is.

Do not edit `Tested up to`, `Requires at least`, `Requires PHP`, or `Plugin::MIN_*` unless this run executed that version and the user explicitly approves the declaration change. Do not commit that change unless the user also authorizes the commit.

Use a new id (`clcompat` plus 12 hex characters) for every alternate environment: directory, database, database user, and port. The database name and user must differ from the saved site. Do not bind port 8080. Delete only that run's directory, database, and user.

## What to run

For each requested version, pick one evidence type:

- **Executed.** That exact WordPress, PHP, or integration version ran `composer test` when the PHP binary exists, and the relevant plugin flow when a disposable WordPress of that version was installed. Relevant means the behavior that version can affect: activation on a WordPress request, PHPUnit on a PHP request, and an editor or ACF save when that integration was requested and installed in the disposable site.
- **Documentation-based.** The declaration or upstream requirement was read, but this run did not boot that version. Say what was read.
- **Untested.** The user asked for it and it was not run. Say why.

Search the disposable site's debug log and PHPUnit output for deprecation notices from ContentLatch. A deprecation is a finding, not an automatic failure, unless the plugin breaks.

Do not install a second PHP over the system PHP. If the requested PHP binary is absent, that row stays untested. Do not apt-install a new PHP unless the user explicitly asks, and then only in a way that leaves the saved site's PHP in place.

## Report

A matrix with columns for configuration, evidence type, version actually used, and result. Then deprecations, regressions, and whether any declaration change is justified. Justification is not approval to edit the headers.

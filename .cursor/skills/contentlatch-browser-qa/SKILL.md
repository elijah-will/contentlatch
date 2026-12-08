---
name: contentlatch-browser-qa
description: >-
  Runs ContentLatch browser regression against the local WordPress site:
  rules, blocking and warning validation, editors, audit CSV export,
  permissions, responsive admin, and error checks. Use only when the user
  explicitly requests the contentlatch-browser-qa skill.
disable-model-invocation: true
---

# ContentLatch browser QA

Exercise the plugin in a browser. Report what ran and what was not available. Do not invent a pass.

The saved site is `/opt/contentlatch-dev/wordpress` at `http://127.0.0.1:8080` when that install exists. The startup log is `/tmp/cursor/start-user/start-user.log`. Bring the site up with its startup script if port 8080 is down. Do not edit `wp-config.php`. Read the admin user from the startup script and do not print the password.

If that site is missing, say the browser pass could not use the saved environment. Do not create a replacement at that path.

## Limits

Never uninstall, delete, or replace the symlinked plugin. Never drop the saved database or install extra plugins into that site.

Create data with a run id (`clqa` plus 12 hex characters). Record every post, rule, and user id. Delete only those ids when finished. Do not delete another run's `clqa-` or `cl-release-` data.

Derive screens from `RulesPage::SLUG` and `AuditPage::SLUG`. Derive supported editors, Core fields, and ACF behavior from the current readme and the integrations registered in `includes/Plugin.php`. Do not test an editor or field type that is not installed. Mark it untested.

## Scope

Run every item below unless the user names a smaller set. For a targeted run, run only the named items and list the rest as not run.

- Create, edit, delete, and reload a rule. Confirm the saved rule matches what was entered.
- Blocking validation prevents the publish or update outcome the readme describes. Warning validation allows publish and shows the warning the readme describes.
- Publish one valid post and attempt one invalid post for an active rule.
- Exercise each installed editor and field integration. Block editor is in scope when it is the site default.
- Run an audit, confirm findings, and download the CSV for that run as an administrator. Confirm a logged-out request does not return the CSV.
- Confirm a user without the management capability cannot manage rules, run an audit, or export. Create that user with the run id and delete it afterward.
- Submit an incomplete rule and confirm the form reports an error without saving a broken rule.
- At a wide layout and a narrow admin layout, confirm the rules and audit screens remain usable.

## Evidence

After the flow works, save a short screen recording and the few screenshots that show the result. Prefer 1920x1080 when the display allows it, and record the actual size. Check the browser console and new lines in `wp-content/debug.log`.

Do not present a recording of a failed attempt as a pass. Do not include the password, nonce, or debug output in screenshots. Store artifacts outside the repository.

## Report

For each item: pass, fail, or not run, with the URL and what was observed. Include console and PHP log results, cleanup ids, and the paths of any recordings. A failure is a failure. An editor that is not installed is untested, not a failure.

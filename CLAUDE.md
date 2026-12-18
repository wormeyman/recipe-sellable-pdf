# Recipe Sellable PDF - project notes

This file briefs AI coding agents working in this repo. Read it before editing.
`AGENTS.md` only points here, so this is the one copy to keep current.

## What this plugin is

A small WordPress plugin that generates styled, sellable-quality PDFs from
WP Recipe Maker (WPRM) recipes - server-side, no HTTP scraping. It was built
because the original Python scraper kept tripping rate limits on the site
owner's residential IP; running inside WordPress sidesteps that entirely.

Owner uses it to produce Etsy-ready PDFs of her own recipes on three
WPRM-powered sites.

## How it works

- Recipe data is pulled via `WPRM_Recipe_Manager::get_recipe( $id )` and the
  `WPRM_Recipe` object's public methods (`name()`, `summary()`, `ingredients()`,
  `instructions()`, `prep_time()`, `tags('course', true)`, etc.).
- HTML is rendered from `templates/recipe.php` with the recipe data exposed as
  `$rspdf` (an array, not the WPRM object). All other template locals are
  prefixed `$rspdf_` to satisfy Plugin Check.
- PDF is rendered via **Dompdf**, a Composer package. `composer.lock` holds
  the exact version. `vendor/` is not in git; run `composer install` to get it.
- Recipe image is loaded from local uploads (no HTTP), resized via
  `wp_get_image_editor()`, and embedded as a `data:` URI.
- Installed sites update themselves from this repo's GitHub releases through
  **Plugin Update Checker** (PUC), also a Composer package. See
  "Updates and releases" below.

## Sanitization contract

`rspdf_build_view()` in `includes/renderer.php` is responsible for ALL
sanitization. The template just renders. Two categories:

- **Plain-text fields** (title, author, course, cuisine, group names,
  ingredient text, time/serving labels, nutrition strings) are pre-stripped
  with `wp_strip_all_tags()`. The template uses `esc_html()` to render.
- **Rich-text fields** (`summary`, `notes`, instruction step text) are
  pre-sanitized with `wp_kses_post()`. The template echoes them directly,
  with a `// phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped`
  comment explaining why escaping would break the HTML.

If you add a new field, decide which category it belongs to and route it
through the same machinery. Never let raw WPRM strings reach the template.

## Author resolution

The renderer resolves the author in priority order (see `rspdf_build_view()`):

1. **This plugin's `rspdf_author_name` option** - set on the Sellable PDF admin
   page ("PDF author name" field). This is the reliable cross-site control.
2. **`$recipe->author()`** - WPRM's resolved author string. Note
   `author_display()` returns a SETTING value (`'same'`, `'custom'`,
   `'post_author'`, `'default'`), NOT a name; `author()` resolves it.
3. **`$recipe->post_author_name()`** - the WordPress post author, so the field
   never reads blank.

Why the plugin setting exists: WPRM's own "Same name for all recipes" option
(WP Recipe Maker → Settings → Recipe) is **not exposed on every site/tier** -
it's present on AWD but not on EAW/ATN. The plugin setting sidesteps that so the
author can be set uniformly on any site without depending on WPRM's UI.

## Nutrition

`rspdf_build_nutrition()` reads `$recipe->nutrition()` (nutrient => float) and
formats each value using WPRM's own field config via
`WPRM_Nutrition::get_fields()` (labels, units, ordering). Output is a flat array
of plain-text "Label: value+unit" strings; the template joins them with " | "
and renders with `esc_html()`. Empty/zero values are skipped. Guarded with
`method_exists`/`class_exists` so it no-ops if WPRM nutrition is unavailable.

## File map

- `recipe-sellable-pdf.php` - plugin header (including `Update URI`), brand
  constants, Composer autoload, the PUC update checker, bootstrap.
- `includes/admin.php` - `WP Recipe Maker → Sellable PDF` submenu (recipe list +
  the `rspdf_author_name` settings-save form) and the
  `admin-post.php?action=rspdf_download` download handler. The handler does a
  nonce check, the page-level capability check (`rspdf_capability()`), AND an
  object-level `current_user_can( 'edit_post', $recipe->id() )` check.
- `includes/cli.php` - `wp recipe-pdf generate <id> [--output=path]`.
- `includes/renderer.php` - `rspdf_resolve_recipe()`, `rspdf_build_view()`,
  `rspdf_build_nutrition()`, `rspdf_image_data_uri()`, `rspdf_render_html()`,
  `rspdf_generate()`, and small helpers (`rspdf_format_time()`, `rspdf_slug()`).
  No hooks. Note `rspdf_build_view()` is not side-effect-free: it reads the
  `rspdf_author_name` option and `rspdf_image_data_uri()` touches the filesystem.
- `templates/recipe.php` - Dompdf HTML/CSS template.
- `.github/workflows/release.yml` - builds and publishes the release zip when a
  `v*` tag is pushed.
- `.github/workflows/plugin-check.yml` - runs Plugin Check on every PR and
  push to `main`.

## Constraints to respect

1. **WPRM hides the standard `wprm_recipe` post type UI.** The `post_row_actions`
   filter and `add_meta_boxes` hook do NOT fire for these posts. WPRM's own
   "Manage" page is React-based with no PHP filter for adding row actions.
   That's why this plugin has its own custom admin submenu instead. Don't try
   to reintroduce row actions or meta boxes - they won't render.

2. **Plugin Check (PCP) rules.** This plugin must keep passing Plugin Check
   on every change:
   - All `$_GET`/`$_POST` reads need either a nonce check or a `phpcs:ignore
     WordPress.Security.NonceVerification.Recommended` with a comment
     explaining why the order is forced.
   - Use `wp_delete_file()` not `unlink()`.
   - Prefix every plugin-scope function and variable with `rspdf_` or `RSPDF_`.
   - `readme.txt` "Tested up to" must match the current released WordPress
     version. Check wordpress.org for the version before a release instead of
     trusting a number written here.
   - No hidden files in the distributed zip. `release.yml` copies only the
     plugin's own files, so `.github/`, `.gitignore` and these notes stay out.
   - Plugin Check reports `plugin_updater_detected` and
     `update_modification_detected` because of PUC. Those rules only apply to
     plugins hosted on WordPress.org, and this one updates from GitHub on
     purpose, so CI ignores them. Expect to see them in a local run. CI also
     skips `vendor/`, since that is upstream code.

3. **Capability gate.** Use `rspdf_capability()` in `includes/admin.php`, which
   prefers `WPRM_Settings::get('features_manage_access')` and falls back to
   `edit_posts`. Don't hardcode `manage_options`.

4. **Object-level authorization on download.** The download handler must keep its
   `current_user_can( 'edit_post', $recipe->id() )` check (added in v0.2.1). The
   page-level capability gate alone is not enough - it does not stop a user from
   passing an arbitrary `id`, so without this check a lower-privileged user could
   download recipes (including drafts/private) authored by someone else. Don't
   remove it as "redundant."

5. **Binary PDF output.** The download handler echoes raw PDF bytes after
   setting `Content-Type: application/pdf`. PCP flags this as
   `WordPress.Security.EscapeOutput.OutputNotEscaped` - the existing
   `phpcs:ignore` line is correct; escaping would corrupt the binary.

6. **License: GPLv2 or later.** WordPress requires a GPL-compatible license,
   and the plugin header, `readme.txt`, `composer.json` and `LICENSE` all say
   GPLv2 or later. Keep the "or later": `dompdf/php-svg-lib` is
   LGPL-3.0-or-later, which works with GPLv3 but not with GPLv2 only. Any new
   dependency must have a GPL-compatible license (MIT, BSD, LGPL, GPL).

## Local dev with Local (Local by Flywheel)

The current dev site is **https://eawplugindev.local/**, run by the **Local**
app. Site path:
`/Users/ericjohnson/Local Sites/eawplugindev/app/public/`. It has WP Recipe
Maker (free + premium) and `plugin-check` installed.

Local runs a real local server and **honors symlinks**, so this repo is
symlinked straight into the site - no rsync needed, edits are live:

```fish
ln -s /Users/ericjohnson/GitHub/recipe-sellable-pdf \
  "/Users/ericjohnson/Local Sites/eawplugindev/app/public/wp-content/plugins/recipe-sellable-pdf"
```

`vendor/` is not in git, so run `composer install` in the checkout first
(carter has Composer through Homebrew). As of 2026-12-17 the symlink and the
`/Users/ericjohnson/GitHub/recipe-sellable-pdf` checkout were both gone, so
check before relying on this setup.

hammond has no PHP. There, run Composer through Docker: `docker run --rm
--volume "$PWD":/app --workdir /app composer:2 composer install`. Under
rootless Docker the container's root is `eric`, so don't add `--user`.

## Running tests / verification

- **PHP syntax:** `for f in *.php includes/*.php templates/*.php; php -l $f; end`
- **End-to-end via WP-CLI:** use Local's "Open site shell" (it wires up PHP +
  the site DB socket), then:
  `wp recipe-pdf generate <recipe_id> --output=/tmp/test.pdf`
- **Admin smoke test:** load
  `https://eawplugindev.local/wp-admin/admin.php?page=rspdf`, confirm the recipe
  list renders, the "PDF author name" setting saves, and "Download PDF" works.
- **Plugin Check:** the `plugin-check` plugin is installed on the Local site.
  Run via wp-admin (Tools → Plugin Check) or
  `wp plugin check recipe-sellable-pdf` from the site shell.

## Updates and releases

Installed sites check this repo's GitHub releases for new versions. PUC
(`yahnis-elsts/plugin-update-checker`, set up in `recipe-sellable-pdf.php`)
adds them to Dashboard → Updates like any other plugin. It calls
`enableReleaseAssets()`, so it installs the zip attached to the release, not
GitHub's source zip. This is the same setup as
`github.com/wormeyman/Eric-Johnson-Guru-WP-Plugin`, except that PUC comes in
through Composer here instead of a copied folder, so Renovate keeps it current.

Sites on 0.3.1 or older have no update checker. They need 0.4.0 or later
installed by hand once; after that, updates arrive on their own.

To release:

1. Bump `Version:` and `RSPDF_VERSION` in `recipe-sellable-pdf.php`, and
   `Stable tag:` in `readme.txt`. Add a `readme.txt` changelog entry. Check
   "Tested up to" against wordpress.org.
2. Commit and merge to `main`.
3. Tag and push: `git tag v0.X.Y && git push origin v0.X.Y`.
4. `release.yml` patches the version numbers from the tag, builds
   `recipe-sellable-pdf.zip` with a top folder named `recipe-sellable-pdf`, and
   creates the GitHub release with the zip attached.

Keep the zip's top folder named `recipe-sellable-pdf`. That is the folder every
site already has the plugin in.

`vendor/` is **not** committed. Both workflows run `composer install --no-dev
--optimize-autoloader` from `composer.lock`, so the zip is still
install-ready. After changing dependencies, commit `composer.json` and
`composer.lock` only.

Why not commit `vendor/`: Renovate runs Composer with `--no-autoloader`, so
its PRs updated the packages in a committed `vendor/` without rebuilding
`vendor/composer/autoload_*.php`. On 2026-12-17 its lock file maintenance PR
(#10) removed `thecodingmachine/safe` while the old autoloader still loaded
it, a fatal error on every site. Plugin Check caught it. Building `vendor/` in
CI rebuilds the autoloader every time.

Renovate only tracks the packages named in `composer.json` (PHP, Dompdf,
PUC). Packages those pull in, such as `masterminds/html5` under Dompdf, get
updated through Renovate's lock file maintenance, which is on in
`renovate.json`.
Renovate's `minimumReleaseAge` only holds back the named packages, so
`composer.json` sets Composer's own `policy.cooldown.period` to 48 hours as
well. That holds back the pulled-in packages too, during any `composer update`.

## What's NOT here yet

- Settings UI for brand overrides. The Sellable PDF admin page has one setting
  so far (`rspdf_author_name`); brand values still come from constants in
  `wp-config.php`: `RSPDF_BRAND_NAME`, `RSPDF_BRAND_URL`, `RSPDF_BRAND_ACCENT`.

## Style

- Procedural PHP, not class-heavy. Match the existing files.
- WordPress coding style (tabs, Yoda-free, PSR-12-ish spacing).
- Use hyphens, not em dashes, in user-visible strings and docs.

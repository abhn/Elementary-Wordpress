# Elementary theme for Wordpress

[![Maintainability](https://api.codeclimate.com/v1/badges/b9563f1db5d4227f4f1e/maintainability)](https://codeclimate.com/github/abhn/Elementary-Wordpress/maintainability)

## One-time setup

You need Node.js (tested with 24), `rsync`, SSH key access to the server, and server's IP address

Install the build tools:

```bash
npm ci
```

Add server address to `~/.ssh/config` on your machine:

```
Host nagekar
    HostName <server address>
    User root
```

## Where to make changes

| Change | Edit | Don't edit (generated) |
| --- | --- | --- |
| CSS | `sass/` | `style.css` |
| JavaScript | `src/index.js` | `build/index.js` |
| PHP | `*.php`, `template-parts/` | |

Make all edits here, not on the server or in the WordPress theme editor. The next deploy overwrites them.

After changing CSS or JavaScript, raise `_S_VERSION` in `functions.php`. Browsers and Cloudflare cache those files, and the new version number makes them fetch the new ones.

## Build

```bash
npm run build
```

This writes `style.css` and `build/index.js`. Run it before every deploy, even for PHP-only changes, so that the files you upload are current.

## Deploy

Preview what would change (`-n` makes no changes):

```bash
rsync -n -rltcvR --rsync-path='sudo -u www-data rsync' *.php template-parts fonts style.css build/index.js nagekar:/srv/www/wordpress/wp-content/themes/s/
```

If the list is what you expect, deploy:

```bash
rsync -rltcvR --rsync-path='sudo -u www-data rsync' *.php template-parts fonts style.css build/index.js nagekar:/srv/www/wordpress/wp-content/themes/s/
```

Then check the site.

- Run these from the root of the repo.
- Don't add `-p`. Some files are executable in git, and `-p` would copy that to the server.
- Files you delete or rename here stay on the server. Remove them there by hand.
- If you add a new top-level folder to the theme, add it to both commands.

## Roll back

Check out the last good commit, then build and deploy as above:

```bash
git switch --detach <commit>
```

When the site is fixed, return to your branch with `git switch -`.

Commits from before the switch to `sass` and `esbuild` won't build with these steps.

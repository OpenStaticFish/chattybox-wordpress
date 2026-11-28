# WordPress.org review package

The public [setup guide](https://chattybox.ai/docs/wordpress-chatbot-plugin/) is the source of installation instructions. A candidate build or a merge here does not submit or release the plugin.

## Rebuild a candidate

Check out the reviewed commit and run `sh scripts/package.sh`. It prints the SHA-256 of `dist/chattybox.zip`. The ZIP contains one `chattybox/` directory with the plugin bootstrap, integration class, uninstall hook, license and `readme.txt`. No build is needed on the WordPress site. **Directory candidate** CI runs WordPress Plugin Check on the unpacked ZIP and retains the candidate as a 30-day artifact. For an expired artifact, rebuild at the same SHA. Do not upload GitHub's outer artifact wrapper.

Use `.wordpress-org/screenshot-1.png` and `screenshot-2.png` in the assigned SVN repository's top-level `assets/`, **outside** `trunk/` and `tags/`. The numbering matches the captions in `readme.txt`. Screenshot 1 is an unconfigured demo. Screenshot 2 is a signed-out WordPress demo using the hosted loader and an isolated ChattyBox project which indexed [Sticky Posts (Classic Editor)](https://wordpress.org/documentation/article/sticky-posts-classic-editor/). Only the demo site redirected the widget API to the preview; no response or citation was mocked.

## Before upload (authorized maintainer)

1. Sign in to [Add your plugin](https://wordpress.org/plugins/developers/add/) with the authorized WordPress.org account. Check its existing submissions and review correspondence first. Update an existing review rather than creating a second one. Public directory search cannot show a private submission.
2. Confirm the monitored contact and permission to represent ChattyBox and license the code and screenshots. Add verified, case-sensitive WordPress.org usernames to `Contributors:` if appropriate. A GitHub identity is not a WordPress.org identity. Confirm the proposed slug `chattybox` (matches the text domain); if the form proposes a different slug, request or reconcile it before approval.
3. Review the [FAQ](https://developer.wordpress.org/plugins/wordpress-org/plugin-developer-faq/), [guidelines 5–8, 10, 17 and 18](https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/) and **External services** in `readme.txt`. The plugin loads only the documented ChattyBox service script after enablement. The hosted service indexes public articles and returns answers linked to those articles; plan limits apply in the service. The plugin adds no theme credit. Submit with the disclosed service-rendered footer (required on Free, removable on paid plans). If the reviewer requires bundling the loader or making the hosted footer independently optional, address that feedback in the existing submission.
4. Rebuild after final metadata edits. Review the ZIP, rerun Plugin Check, and record source SHA, ZIP SHA-256, WordPress/PHP versions and any findings. Submit the exact ZIP only after the owner can make the required declarations.
5. Record the upload receipt, then queue/reviewer acknowledgement, then approval notice separately (date and non-sensitive reference for each). On approval, follow the assigned SVN instructions and publish the reviewed version and assets. Verify the actual listing signed out and install from **Plugins → Add New** on a clean site before changing the public guide.

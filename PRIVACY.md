# Privacy Policy

Toolbox-DEM uses your signed-in Reddit account to provide moderation tools. It handles the Reddit content and account information that your account can access.

## Data sent to Reddit

- Toolbox uses your Reddit session cookie and sends the CSRF token value to Reddit to obtain a short-lived OAuth token for API requests.
- Requests can include Reddit usernames, account IDs, subreddit and post IDs, or permalinks. These identify the account, page, or content involved in lookups and moderation actions.
- When you use moderation tools, Toolbox sends the instructions and content needed to carry out the action. Examples include modmail messages, removal reasons, moderator notes, and subreddit wiki edits. Opening a Toolbox search link sends its pre-filled query to Reddit search.
- Toolbox can display images and other media from URLs supplied by Reddit. Firefox requests those assets from their hosts.

## Storage and controls

Toolbox stores personal settings and caches in Firefox extension storage, including short-lived authentication tokens. It stores moderation data such as Toolbox usernotes and subreddit configuration in Reddit wikis. Reddit handles data sent through its services, including modmail and other moderation records.

If you choose to back up personal Toolbox settings, Toolbox sends them to the wiki of the subreddit you select. Firefox requires the optional **Technical and interaction data** permission for this backup. You can change it under **Permissions and data** for Toolbox-DEM in Firefox's Add-ons Manager. Allowing the permission does not start a backup. Backups run when you select a Backup action. With permission, a wiki layout migration can also copy an existing settings backup between pages in the same subreddit. Without permission, the migration skips the settings backup and leaves existing backup pages available for restore.

The extension sends no telemetry or moderation data to the fork maintainer. Firefox private windows are excluded from the extension.

The source code and manifest are available in the fork's repository. The installed Firefox package is named `reddit-toolbox@demilio5.xpi` in your Firefox profile's `extensions` directory.

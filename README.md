# NotKanboard

*NotKanboard* is a Kanboard plugin that helps whitelabel Kanboard. It replaces "Kanboard" in page titles, outgoing emails, and a few other places with whatever custom string you set in NotKanboard's `config.php` file (and optionally a `NotKanboard.config.json` file in Kanboard's `data/` directory).


## Screenshot

NotKanboard has no settings page, since its strings live in `config.php`. This comment notification email shows "NotKanboard" in the "From" name and three times in the footer.

![A task comment email with NotKanboard in the From name and the footer](screenshots/comment-notification-email-with-notkanboard-in-from-name-and-footer.jpg)


## Quick start

1. Extract the release zip (`NotKanboard-v1.1.1.zip`) to `plugins/NotKanboard/` in the Kanboard install.
2. Edit `plugins/NotKanboard/config.php` (or copy the example [`NotKanboard.config.json`](NotKanboard.config.json) into Kanboard's `data/` directory and edit the copy there) and set each custom string. Delete or comment out a line to keep Kanboard's original string.
3. Reload PHP-FPM if opcache is on. `config.php` is cached like any PHP file, so edits don't show until it reloads.

The config file defaults to "NotKanboard" and `https://notkanboard.org` as an example, so change those right away. [INSTALL.md](INSTALL.md) covers conflicts and keeping your custom strings through an update.


## What it replaces

| Key | Where it shows up | Kanboard default |
|---|---|---|
| `product_url` | Optional link target (http or https) for the sign-off name in task notifications and the password reset email | none |
| `sender_name` | "From" name on every email | Kanboard |
| `sender_name_via` | "From" name when a logged-in user triggers the email (`%s` is their name). Empty means always use `sender_name` | %s via Kanboard |
| `footer_name` | Sign-off at the bottom of task and comment notifications | Kanboard |
| `footer_task_link` | "view the task" link in that footer | view the task on Kanboard |
| `footer_board_link` | "view the board" link in that footer | view the board on Kanboard |
| `invite_text` | First line of the invitation email | You have been invited to register on Kanboard. |
| `invite_link` | Text of the join link in the invitation email | Click here to join your team |
| `invite_footer_link` | Link text at the bottom of the invitation email | Kanboard |
| `password_reset_sign` | Sign-off on the password reset email | Kanboard |
| `password_reset_subject` | Subject of the password reset email | Password Reset for Kanboard |
| `invite_subject` | Subject of the invitation email | Kanboard Invitation |
| `plugin_directory_notice` | Warning on the Plugin Directory page when installs from the interface are off | Your Kanboard instance is not configured to install plugins from the user interface. |
| `remote_users_notice` | Note on a user's authentication page | Remote users do not store their password in Kanboard database, examples: LDAP, Google and Github accounts. |
| `page_title_prefix` | `true` puts `sender_name` in front of every browser tab title, as in "NotKanboard: Login". The page header doesn't change | false |

A key left out of `config.php` (or optionally a `NotKanboard.config.json` file in Kanboard's `data/` directory) keeps Kanboard's original string. A key set to your own custom string displays that way in every language.


## Other "Kanboard" labels

- Two-factor app label: Kanboard's own `config.php` sets this, and no extra plugin is needed. Add `define('TOTP_ISSUER', 'NotKanboard');` or set the `TOTP_ISSUER` environment variable. It defaults to "Kanboard".
- Calendar feeds: core iCal export hardcodes "Kanboard" as the feed's product ID with no hook, and NotKanboard can't change that. The calendar name itself is the Kanboard project or username.
- On the server where only a Kanboard admin can see it, strings are unchanged in the command-line tool name, the HTTP user agent, the database application name, and error log lines.


## Limitations

- Strings that another plugin adds to email (for example an "automated notification" line) aren't changed. Find which plugin is doing that and override it there.
- Replaces the `emailClient` service and three email templates, so it conflicts with any plugin that does the same. Be sure to check this on your server if you're using other email plugins.
- With `page_title_prefix` on, it also overrides the `layout` template. It wraps whatever layout was registered before it (core or a plugin like Customizer) and changes only the title, so the two will work together. A plugin that overrides `layout` later in its own `onStartup()` replaces the prefix.
- The replacement `emailClient` registers only the smtp, sendmail, and mail transports, so load order matters. A plugin that resolves `emailClient` before NotKanboard loads can hit Pimple's frozen-service error or lose its transport. Be sure to check this on your server if you're using other email plugins.


## What it overrides

NotKanboard doesn't change any Kanboard core files or other plugin files. It replaces these at runtime:

| Part | Owner | How |
|---|---|---|
| `emailClient` service | Kanboard | Subclass (`Client.php`) whose `getAuthorName()` returns `sender_name` or `sender_name_via`. Registers core smtp, sendmail, and mail transports again |
| `notification/footer`, `user_invite/email`, `password_reset/email` templates | Kanboard | Template overrides |
| `layout` template (only with `page_title_prefix` on) | Kanboard, or a theme plugin such as Customizer that overrode it first | Wraps the registered layout and changes only `$page_title` |
| Translation table entries for the four subject and interface keys | Kanboard's translations | Replaced in `onStartup()`, only for keys set to something other than Kanboard's English |

TagAlong replaces the transports on NotKanboard's mail client after it loads, and NotifyMe reads `footer_name` and `product_url` for its own email footer.


## Compatibility

- Kanboard >= 1.2.20
- No database changes


## Other plugins

NotKanboard works with several other plugins by the same author:

- [BusyBee](https://github.com/christefano/BusyBee) adds one-click questions about your projects and tasks like "What is late?" and "Who's overloaded?" to the top of Kanboard's dashboard pages. [KanDo](https://github.com/christefano/KanDo) adds BusyBee's actions to its command modal.
- [CommentTater](https://github.com/christefano/CommentTater) lets you update a task's fields while posting a comment and allow comments with task changes but without any text. [HmmYeah](https://github.com/christefano/HmmYeah) converts its *Update task* form's task time and estimates, too.
- [DraftPunk](https://github.com/christefano/DraftPunk) is a Kanboard CMS that adds a home page and nested pages. Pages can be public or limited to logged-in users, groups, and projects, have their own URLs and revision histories, and can be locked from edits or archived (unpublished).
- [FetchQuest](https://github.com/christefano/FetchQuest) makes Kanboard pages load faster using prefetch. Hover over a link to invisibly fetch the page in the background, and click the link to swap it in without a full reload.
- [HmmYeah](https://github.com/christefano/HmmYeah) lets you enter task time and estimates as hours and minutes. By default, Kanboard uses decimal hours, and *HmmYeah* converts time entries entered as `1h 25m` or `1:25` into `1.42` on the fly.
- [KanDo](https://github.com/christefano/KanDo) adds a command modal to Kanboard. Press Cmd-K / Ctrl-K to open KanDo, type a few letters to find tasks, projects, and pages. Other plugins (like [SortaFolders](https://github.com/christefano/SortaFolders) and [TimeLord](https://github.com/christefano/TimeLord)) can add their own commands.
- [LoveTheme](https://github.com/christefano/LoveTheme) is an appearance switcher that brings a variety of modern layouts and themes to Kanboard. It also adds support for custom favicons, site logos, and login page styling, and it has a [Customizer](https://github.com/creecros/Customizer) import option, too.
- [NotifyMe](https://github.com/christefano/NotifyMe) emails you about your own actions in a project, adds a vacation mode, notifies users of failed login attempts, and gives admins control of how many notifications are shown in the Notifications menu.
- [SortaFolders](https://github.com/christefano/SortaFolders) lets admins and project managers sort projects into folders, add folder notes and descriptions, set a global folder icon, change the term used for "Folders" to Portfolios, Project groups, Spaces, etc., and grant access to users and groups who are in a project to other projects in the same folder.
- [TagAlong](https://github.com/christefano/TagAlong) extends [Mailmagik](https://github.com/creecros/Mailmagik) and groups every email about one task into one email thread, points Reply-To to the reply-by-email address, allows Kanboard admins to customize the email subject format, and can filter autoreplies (like out-of-office messages), email signatures, and quoted text out of incoming emails.
- [TimeLord](https://github.com/christefano/TimeLord) lets you log time on tasks without leaving the current page. Use its modal dialog to find a task and enter time and estimates. You can also undo an entry and see what you logged lately. [KanDo](https://github.com/christefano/KanDo) adds TimeLord's actions to its command modal.


## License

GNU General Public License v2. See LICENSE for details.

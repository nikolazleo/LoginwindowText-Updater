# LoginwindowText Updater

Automate keeping your macOS login window text fresh by pulling content from an HTTP API and updating the lock screen message at each login (and optionally on a schedule). This repo packages the one-off setup script, supporting helper, and LaunchAgent configuration needed to install the workflow on a local machine.

## Why This Exists

- Show rotating affirmations or status messages on the lock screen without manual edits.
- Alternate between multiple API sources and avoid repeating the same message twice in a row.
- Allow a non-root user to refresh the message safely via a narrowly scoped sudo rule.
- Avoid rebooting by nudging the system preference cache after each update.

## Install via Homebrew (Recommended)

```bash
brew tap nikolazleo/loginmacaffirmations
brew install loginmacaffirmations
```

The formula installs `update-lock-message.sh` plus a default config to
`$(brew --prefix)/etc/loginmacaffirmations/config`. Edit that file to set your
`API_URLS`/`API_AUTH_HEADERS` (see `config/loginmacaffirmations.example` in
this repo for the format), then start the service. Because the updater writes
a root-owned system preference (`LoginwindowText`), it must be started as
root:

```bash
sudo brew services start loginmacaffirmations
```

This installs a LaunchDaemon that runs the updater at login and on an hourly
schedule, running fully as root -- no sudoers rule or separate privileged
helper is needed (unlike the manual `steps.sh` path described below).
Restart the service after editing the config:

```bash
sudo brew services restart loginmacaffirmations
```

Verify it worked:

```bash
defaults read /Library/Preferences/com.apple.loginwindow LoginwindowText
```

To uninstall: `sudo brew services stop loginmacaffirmations && brew uninstall loginmacaffirmations`.

## Manual Install (without Homebrew)

If you'd rather not use Homebrew, `steps.sh` in this repo performs an
equivalent manual install using a privileged helper and a scoped sudoers
rule instead of a root-owned LaunchDaemon.

### What the Script Installs

Running `steps.sh` performs the following actions:

1. Installs a privileged helper `/usr/local/sbin/set-loginmessage` that writes the system login window text.
2. Adds a sudoers entry granting your user passwordless access to that helper only.
3. Creates `/usr/local/var/lockmessage`, a state directory (owned by your user) that tracks rotation position and the last-shown message.
4. Creates `/usr/local/sbin/update_lock_message.sh`, which rotates through your configured API sources, fetches content, sanitises it, skips repeats, and forwards the result to the helper.
5. Registers the LaunchAgent `com.custom.update-lockmessage.plist` so the updater runs both at login (`RunAtLoad`) and on a schedule (`StartInterval`, on by default).
6. Triggers an immediate refresh so the new message appears on your next lock.

All files are installed under `/usr/local/sbin`, `/usr/local/var/lockmessage`, `/Library/LaunchAgents`, `/Library/Logs`, and `/etc/sudoers.d`, in keeping with macOS conventions.

### Prerequisites

- macOS with administrative (sudo) access.
- `curl` (preinstalled on macOS), plus either `jq` or the system `python3` for JSON parsing.
- One or more HTTP APIs that return a message in their body or a JSON field such as `message`, `msg`, `text`, `value`, or `affirmation`.

### Quick Start

```bash
git clone <this repo url>
cd lock_message
zsh steps.sh
```

Before running the script, edit the configurable variables at the top of `steps.sh`:

- `USER_NAME`: macOS short username that will run the updater.
- `API_URLS`: Array of one or more endpoints returning the text or JSON payload you want displayed. The updater rotates through them in order.
- `API_AUTH_HEADERS`: Array of optional authorization headers, one per entry in `API_URLS` (use `""` for sources that need none), e.g. `'Authorization: Bearer sk_xxx'`. Must be the same length as `API_URLS`.
- `CRON_INTERVAL_SECONDS`: How often (in seconds) the scheduled refresh runs, in addition to at-login refresh. Defaults to `3600` (hourly).

The script will prompt for your administrator password the first time so it can install the helper, sudoers rule, state directory, and LaunchAgent.

### How the Updater Works

- Rotate: Each run advances to the next configured `API_URLS` entry (wrapping around), tracked in `/usr/local/var/lockmessage/last_index`.
- Fetch: Uses `curl` (and the matching auth header, if provided) to retrieve fresh content from that source; a source that fails to respond is skipped in favor of the next one.
- Parse: Prefers `jq` when available; otherwise falls back to an embedded Python parser; as a last resort uses the raw response body.
- Sanitize: Replaces newlines and carriage returns with spaces and truncates to 500 characters (macOS renders single-line messages best).
- Dedup: Skips a candidate that's identical to the last-applied message (`/usr/local/var/lockmessage/last_message`) and keeps rotating, so the same text isn't shown twice in a row; if every source currently matches, it falls back to applying the first one fetched so a message always shows.
- Apply: Calls `sudo set-loginmessage "<message>"`, which updates `LoginwindowText` and flushes the `cfprefsd` cache.

Logs for successful and failed runs are written to `/Library/Logs/update-lockmessage.{out,err}.log` by the LaunchAgent.

### Testing the Setup

After installation you can validate manually:

```bash
/usr/local/sbin/update_lock_message.sh
defaults read /Library/Preferences/com.apple.loginwindow LoginwindowText
```

![alt text](image.png)

Lock your Mac (Ctrl+Cmd+Q) and verify the message shows up. If it does not, check the logs mentioned above.

### Customising the Schedule

Scheduled refresh is on by default (hourly, via `CRON_INTERVAL_SECONDS`) in addition to the login trigger. To change the interval, either:

- Edit `CRON_INTERVAL_SECONDS` at the top of `steps.sh` and rerun `zsh steps.sh`, or
- Edit the installed plist directly and reload it:

```bash
# edit the <key>StartInterval</key><integer>...</integer> value in the plist, then:
sudo /bin/launchctl unload /Library/LaunchAgents/com.custom.update-lockmessage.plist
sudo /bin/launchctl load -w /Library/LaunchAgents/com.custom.update-lockmessage.plist
```

### Maintenance and Troubleshooting

- **Update API sources or credentials**: Edit `API_URLS`/`API_AUTH_HEADERS` in `steps.sh` and rerun `zsh steps.sh` (or edit `/usr/local/sbin/update_lock_message.sh` directly and rerun `launchctl kickstart gui/$(id -u) com.custom.update-lockmessage`).
- **Missing sudo permissions**: Confirm `/etc/sudoers.d/lockmessage` contains the correct username and helper path.
- **Parser issues**: Install `jq` via Homebrew (`brew install jq`) for more resilient JSON parsing.
- **Reset rotation/dedup state**: `rm -f /usr/local/var/lockmessage/last_index /usr/local/var/lockmessage/last_message` (the next run starts over from the first source with no prior message to compare against).
- **Reset the message**: `sudo /usr/local/sbin/set-loginmessage ""` clears the lock screen text.

### Uninstalling

```bash
sudo /bin/launchctl unload /Library/LaunchAgents/com.custom.update-lockmessage.plist
sudo rm /Library/LaunchAgents/com.custom.update-lockmessage.plist
sudo rm /usr/local/sbin/update_lock_message.sh
sudo rm /usr/local/sbin/set-loginmessage
sudo rm -rf /usr/local/var/lockmessage
sudo rm /etc/sudoers.d/lockmessage
sudo /usr/bin/defaults delete /Library/Preferences/com.apple.loginwindow LoginwindowText
```

Remove the cloned repository directory when finished.

## Security Notes

- **Homebrew path**: the LaunchDaemon runs `update-lock-message.sh` fully as root (since it's started via `sudo brew services start`), so there's no separate privileged helper or sudoers rule to review -- the script itself is the trusted boundary. Read it before pointing `API_URLS` at anything you don't control.
- **Manual path**: the sudoers entry is scoped to `set-loginmessage` with arbitrary arguments, which is sufficient because the helper only writes a plist and restarts `cfprefsd`. Review the script before deployment if you require stricter guarantees.
- macOS Ventura and later may prompt to approve LaunchAgent/LaunchDaemon changes; ensure System Preferences → Privacy & Security allows them.
- Consider pointing `API_URLS` at internal services or static JSON files if you do not control the remote endpoints.

## License

MIT -- see [LICENSE](LICENSE).

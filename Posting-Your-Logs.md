Often when diagnosing problems the answer can only be found in the logs that Tautulli keeps.

## How can I share my logs?

First you will need to download your logs by opening the web interface, clicking on the Settings menu, selecting "View Logs", then clicking the <kbd>Download Logs</kbd> button to save a copy on your computer. If Tautulli is currently not able to be started, the logs are generally stored within a `logs` folder in the main Tautulli installation folder. The primary `tautulli.log` is the one of interest.

When working with support please upload the _text_ of the log file by going to [gist.github.com](https://gist.github.com/) and creating a new secret Gist of the contents. Once you have created the Gist, please share the link with support.

Note: Upload the _entire_ log file. Often the important information will be days in the past in the log files, only uploading what you think is important just makes the process of figuring out what is wrong take longer, thanks!

## What is in my logs?

### Tautulli Logs

_Filename: `tautulli.log`_

Tautulli already sanitizes tokens from this log, leaving the following potentially sensitive information in there:
* Usernames
    * Especially if your users leave them as email addresses
* Media titles
    * For example `Session 771 started by user 18140375 (username) with ratingKey 364356 (Solo: A Star Wars Story).`
* Times that things were played

If you want to keep this private feel free to replace the usernames before uploading the logs as long as you do so consistently! For example replacing `alice` with `user1` and `bob` with `user2` is fine, but don't replace one instance of `alice` with `user1`, and another with `user2` or replacing both `alice` and `bob` with `user`.

Information that _isn't_ sensitive:
* Many identifiers aren't sensitive, such as:
    * Session IDs
    * Session keys
    * Rating keys
    * User ID numbers
    * Etc.

These numbers are unique to your specific Plex and Tautulli installation, but have no meaning outside of them so sharing them isn't an issue.

### Tautulli API Logs

_Filename: `tautulli_api.log`_

This log contains information about calls made to Tautulli's own API and is usually not needed for support issues.

Before Tautulli v2.1.21 this log _could_ contain your private API key, as such please be careful and only upload this log if requested, or if you have cleared it since that version was released.

### Plex Websocket Logs

_Filename: `plex_websocket.log`_

This is a log of the raw events that Plex sends to Tautulli as your users play media and you add new files. This log shouldn't contain any information more sensitive than the Tautulli Log itself, but is rarely required to diagnose issues.

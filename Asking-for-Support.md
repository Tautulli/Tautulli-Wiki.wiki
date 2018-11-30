## Before asking for support, make sure you try these things first
* Make sure you have updated to the latest version. 
* ["Have you tried turning it off and on again?"](https://www.youtube.com/watch?v=nn2FB1P_Mn8)
* Analyzing your logs, you just might find the solution yourself!
* **Search** the [Wiki](https://github.com/Tautulli/Tautulli-Wiki/wiki), 
[Installation Guides](https://github.com/Tautulli/Tautulli-Wiki/wiki/Installation), and 
[FAQs](https://github.com/Tautulli/Tautulli-Wiki/wiki/Frequently-Asked-Questions).
* If you have questions, feel free to ask them on [Discord](https://tautulli.com/discord) or [Reddit](https://www.reddit.com/r/Tautulli). Please include a link to your logs. See [How can I share my logs?](#how-can-i-share-my-logs) for more details. 

## How can I share my logs?

First you will need to download your logs by opening the web interface.  

1. Go to the **Settings menu** (Gear Icon, top right) and click **View Logs**.
1. Click the <kbd>Download Logs</kbd> button on the _Tautulli Logs_ tab to save a copy of the `tautulli.log` file.
1. Open the log file and **upload the text** by going to [gist.github.com](https://gist.github.com/) and creating a new secret Gist of the contents.
1. **Share the link** with support ([Discord](https://tautulli.com/discord), [Reddit](https://www.reddit.com/r/Tautulli)) by copying the URL of the page.

If Tautulli is unable to start, then the `tautulli.log` file is located in the `logs` folder in the main Tautulli installation folder.

### Notes: 
* Upload the **entire** log file. Only uploading what you think is important just makes the process of figuring out what is wrong take longer.
* Not seeing any errors is just as useful as seeing errors. It could indicate that something _isn't_ happening, that should be happening.
* Do not clear your logs unless asked to.
* _Notification Logs_ and _Newsletter Logs_ provide no information for support. These logs are only used to keep a history of what has been sent.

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

### Plex Websocket Logs

_Filename: `plex_websocket.log`_

This is a log of the raw events that Plex sends to Tautulli as your users play media and you add new files. This log shouldn't contain any information more sensitive than the Tautulli Log itself, but is rarely required to diagnose issues.

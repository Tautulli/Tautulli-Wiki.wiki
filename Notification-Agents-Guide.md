### ⚠️ This page is still a work in progress. The instructions below may be incorrect.

---

# Notification Agents

* [Boxcar](#boxcar)
* [Browser](#browser)
* [Discord](#discord)
* [Email](#email)
* [Facebook](#facebook)
* [GroupMe](#groupme)
* [Growl](#growl)
* [Hipchat](#hipchat)
* [IFTTT](#ifttt)
* [Join](#join)
* [MQTT](#mqtt)
* [Notify My Android](#nma)
* [Plex Home Theater](#plex)
* [Prowl](#prowl)
* [Pushbullet](#pushbullet)
* [Pushover](#pushover)
* [Script](#scripts)
* [Slack](#slack)
* [Tautulli Remote Android App](#androidapp)
* [Telegraam](#telegram)
* [Twitter](#twitter)
* [XBMC](#xbmc)
* [Zapier](#zapier)
* [OSX Notify](#osx)

---

### <a id="discord">Discord</a>

1. Click on **Edit Channel** for the channel where you want the notifications to be sent.
1. Go to the **Webhooks** tab and click on **Create Webhook**.
1. Give your webhook bot a **Name** and **Icon**. This can be changed in the Tautulli settings instead if you wish.
1. Copy the **Webhook URL** and fill in the Tautulli setting.

---

### <a id="email">Email</a>

#### Gmail

* **Note:** If you use 2-factor authentication, then you will need to generate an app password [here](https://security.google.com/settings/security/apppasswords).
* **Note:** If you don't use 2-factor authentication, you may need to allow less secure apps to access your account. See Option 2 [here](https://support.google.com/accounts/answer/6010255?hl=en&ref_topic=2401957).

```
SMTP Server:     smtp.gmail.com
SMTP Port:       587
SMTP User:       YourEmail@gmail.com
SMTP Password:   Your Gmail password or app password
TLS:             [✓] checked
```

---

### <a id="facebook">Facebook</a>

**Note:** As of March 2018, all new Facebook apps require HTTPS for authentication. If Tautulli is not running with HTTPS, the easiest method would be to check "Enable HTTPS" under the Web Interface tab (show advanced). This can be disabled after authenticating with Facebook.

1. Go to [Facebook Developers](https://developers.facebook.com/apps) and click **Add a New App**.
1. Click **Add Product** on the left, then click **Set Up** for Facebook Login.
1. Skip the Quickstart and go to **Settings** for Facebook Login on the left, and fill in the **Valid OAuth redirect URIs** with the one provided by Tautulli.
1. Go to **Settings > Basic** on the left, and fill in a **Privacy Policy URL**.
1. On the same page, get your **App ID** and **App Secret** and fill in the respective settings in Tautulli.
1. Go to **App Review** on the left, and toggle your app to toggle "Make Public" to `Yes`.
1. Click the **Request Authorization** button in Tautulli to allow it to access your Facebook account. Make sure the app visibility is set to `Public` or `Friends` (`Only Me` will not work).
1. Fill in your **Access Token** in Tautulli if it is not filled in automatically.
1. Fill in your **Group ID** in Tautulli. It can be found in the URL of your group page (e.g. `https://www.facebook.com/groups/<GROUP_ID>`)

---

### <a id="groupme">GroupMe</a>

1. Go to [GroupMe Developers](https://dev.groupme.com) and click **Access Token** at the top. Copy the token and fill in the Tautulli setting.
1. Go to the **Bots** tab at the top and click **Create Bot**.
1. Select the group chat where you want the notifications to be sent, give your bot a **Name** and **Avatar**, and click `Submit`.
1. Copy the **Bot ID** and fill in the Tautulli setting.

---

### <a id="hipchat">Hipchat</a>

1. Go to [Hipchat Integrations](https://www.hipchat.com/addons/), select the room where you want the notifications to be sent, and click **Build your own integration**.
1. Give your integration a **Name** and click `Create`.
1. Copy the **Integration URL** and fill in the Tautulli setting.

---

### <a id="ifttt">IFTTT</a>

1. Go to IFTTT and set up your [Webhooks](https://ifttt.com/maker_webhooks) service.
1. Click on **Documentation** to get your **Webhook Key** and fill in the Tautulli setting.
1. Create a [New Applet](https://ifttt.com/create), with "this" as Webhooks, and the trigger "Receive a web request".
1. Fill in the **Event Name** with the the one that matches the Tautulli setting.
      * **Tip:** You can create different IFTTT events (e.g. `tautulli_play`, `tautulli_stop`, `tautulli_created`, etc.) by adding `{action}` to the Event Name in Tautulli (e.g. `tautulli_{action}`).
1. Select "that" as whichever service you want.
1. Fill in the settings of your service with `Value1`, `Value2`, and `Value3`.
      * `Value1` will be the subject line in your notification text settings.
      * `Value2` will be the body text in your notification text settings.
      * (Optional) `Value3` can be anything you select (e.g. Poster URL).

---

### <a id="join">Join</a>

1. Go to [Join App](https://joinjoaomgcd.appspot.com), and click on `Join API`, then `Show`.
1. Copy the **API Key** and fill in the Tautulli setting.

---

### <a id="pushbullet">Pushbullet</a>

1. Go to [Pushbullet Account Settings](https://www.pushbullet.com/#settings/account), and click `Create Access Token`.
1. Copy the **Access Token** and fill in the Tautulli Setting.

---

### <a id="pushover">Pushover</a>

1. Go to Pushover, and [Create a New Application](https://pushover.net/apps/build).
1. Give your application a **Name** and **Icon**, and click `Create Application`.
1. Go back to the [Pushover homepage](https://pushover.net).
      * If you want to send notifications to yourself, copy your **User Key** and fill in the Tautulli setting.
      * If you want to send notifications to a group, go to [Create a New Group](https://pushover.net/groups/build). Copy the **Group Key** and fill in the Tautulli setting.

---

### <a id="slack">Slack</a>

1. Go to Slack, and create a new [Incoming Webhook](https://my.slack.com/services/new/incoming-webhook).
1. Select the slack channel where you want the notifications to be sent, and click `Add Incoming Webhooks integration`.
1. Copy your **Webhook URL** and fill in the Tautulli setting.
1. Scroll down to Integration Settings, and give your integration a **Name** and **Icon**. This can be changed in the Tautulli settings instead if you wish.

---

### <a id="telegram">Telegram</a>

1. Message [`@BotFather`](https://telegram.me/BotFather) on Telegram with the command `/newbot` to create a new bot.
1. Follow the instructions to give your bot a display name and a bot username.
1. Copy the **Bot Token** and fill in the Tautulli setting.

**Sending Messages to Yourself**

1. Message [`@IDBot`](https://telegram.me/myidbot) on Telegram with the command `/getid` to get your **Chat ID**.
1. Copy the **Chat ID** and fill in the Tautulli setting.

**Sending Messages to a Group**

1. Create a new group chat with your bot and [`@IDBot`](https://telegram.me/myidbot).
1. Message [`@IDBot`](https://telegram.me/myidbot) in the group with the command `/getgroupid` to get your Group ID.
1. Copy the **Group ID** and fill in the Tautulli setting.

**Sending Messages to a Channel**

1. Create a new Public Channel in Telegram.
1. Go to Manage Channel and add your bot to the Administrators.
1. Add a "Link" to your channel. This is your channel username (e.g. `t.me/<CHANNEL_USERNAME>`).
1. Copy the **Channel Username** and fill in the Tautulli setting.

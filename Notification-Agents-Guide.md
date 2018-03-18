### ⚠️ This page is still a work in progress. The instructions below may be incorrect.

---

# Notification Agents

* [Discord](#discord)
* [Email](#email)
* [Facebook](#facebook)
* [GroupMe](#groupme)
* [Hipchat](#hipchat)

---

### <a id="discord">Discord</a>

1. Click on **Edit Channel** for the channel where you want notifications to be sent.
1. Go to the **Webhooks** tab and click on **Create Webhook**.
1. Give your webhook bot a **Name** and **Icon**. This can be changed in the Tautulli settings if you wish.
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

1. Start a new group chat in [GroupMe](https://web.groupme.com).
1. Go to [GroupMe Developers](https://dev.groupme.com) and click **Access Token** at the top. Copy the token and fill in the Tautulli setting.
1. Go to the **Bots** tab at the top and click **Create Bot**.
1. Select the group chat created in step 1, give your bot a **Name** and **Avatar**, and click `Submit`.
1. Copy the **Bot ID** and fill in the Tautulli setting.

---

### <a id="hipchat">Hipchat</a>

1. Go to [Hipchat Integrations](https://www.hipchat.com/addons/), select the room where you want notifications to be sent, and click **Build your own integration**.
1. Give your integration a **Name** and click `Create`.
1. Copy the **Integration URL** and fill in the Tautulli setting.


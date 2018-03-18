### ⚠️ This page is still a work in progress. The instructions below may be incorrect.

---

# Notification Agents

* [Facebook](#facebook)

---

### <a id="facebook">Facebook</a>

**Note:** As of March 2018, all new Facebook apps require HTTPS for authentication. If Tautulli is not running with HTTPS, the easiest method would be to check "Enable HTTPS" under the Web Interface tab (show advanced). This can be disabled after authenticating with Facebook.

1. Visit [Facebook Developers](https://developers.facebook.com/apps) and **Add a New App**.
1. Click **Add Product** on the left, then click **Set Up** for Facebook Login.
1. Skip the Quickstart and go to **Settings** for Facebook Login on the left, and fill in the **Valid OAuth redirect URIs** with the one provided by Tautulli.
1. Go to **Settings > Basic** on the left, and fill in a **Privacy Policy URL**.
1. On the same page, get your **App ID** and **App Secret** and fill in the respective settings in Tautulli.
1. Go to **App Review** on the left, and toggle your app to toggle "Make Public" to `Yes`.
1. Click the **Request Authorization** button in Tautulli to allow it to access your Facebook account. Make sure the app visibility is set to "Public" or "Friends" ("Only Me" will not work).
1. Fill in your **Access Token** in Tautulli if it is not filled in automatically.
1. Fill in your **Group ID** in Tautulli. It can be found in the URL of your group page (e.g. `https://www.facebook.com/groups/<GROUP_ID>`)
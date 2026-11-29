# Getting an OpenCelliD key

> **In the US, on Android?** Tower positions come with the app, so it works without a key. A free key is still worth
> adding, to get the latest towers and positions. Outside the US, and on iPhone, you need one.

TowerScope Live looks up where towers are in [OpenCelliD](https://opencellid.org), the largest open
database of cell towers. A key is free and takes about two minutes. There's no password to set up:
OpenCelliD signs you in with a link it emails you.

> OpenCelliD calls it an **access token**. TowerScope calls it an **API key**. They're the same thing,
> and it always starts with `pk.`

## 1. Open the sign-in page

In TowerScope Live, open **Settings** (the gear), **Tower database** and tap **Get a free key**.

- **New to OpenCelliD?** Tap **Sign-up for free** at the bottom and follow the sign-up steps.
- **Already have an account?** Enter your email address and tap **LOGIN WITH EMAIL**.

![The OpenCelliD sign-in page, with the email box and the LOGIN WITH EMAIL button](images/opencellid/1-sign-in.png)

## 2. Check your email

OpenCelliD shows **Check your email**. You can leave this page.

![The "Check your email" page](images/opencellid/2-check-email.png)

## 3. Tap the link in the email

Open the email titled **OpenCelliD Project magic link** and tap **click here**. The link only works for a
few minutes, so if it has expired, go back to step 1. If the email doesn't arrive, check your Spam folder.

![The magic-link email, with the sign-in link hidden](images/opencellid/3-email-link.png)

## 4. Open Access Tokens

The link signs you in and opens your dashboard (the **Analytics** page). In the menu on the left, tap
**Access Tokens**. On a phone, the menu may be behind the ☰ button.

![The OpenCelliD dashboard, with Access Tokens in the left menu](images/opencellid/4-dashboard.png)

## 5. Copy your token

Your token is listed under **API tokens**. Tap the copy button next to it.

![The Access Tokens page, with the token hidden and the copy button beside it](images/opencellid/5-access-tokens.png)

You can also tap **View** to see the whole token and copy it from there. Don't tap **Revoke Token**:
that switches the token off for good.

![A single token's page, with the token hidden](images/opencellid/6-token.png)

## 6. Paste it into TowerScope Live

Go back to TowerScope Live: **Settings**, **Tower database**. Paste the token into **API key** and tap
**Save key**.

![TowerScope Live settings, with a saved API key shown as dots](images/opencellid/7-app-settings.png)

To check it worked, open the **Towers** tab, then **Database nearby**. It should list the towers recorded around you.

## Good to know

- **The same steps work on iPhone.** There, the key is what lets the app show any towers at all, because
  iPhones can't report the tower they're using.
- **Each edition has its own settings.** If you have the Google Play and open-source editions on one phone,
  enter the key in each.

- **The key stays on your phone.** It's never sent anywhere except to OpenCelliD with tower lookups, and
  it's left out of cloud backups. See [Privacy and Permissions](Privacy-and-Permissions).
- **Updating the app keeps your key.** You only need to enter it again if you uninstall the app or move to
  a new phone.
- **Keep it to yourself.** Your key is tied to your account and has a daily limit. If someone else gets
  it, use **Revoke Token** on its page, then **Create Access Token** and put the new one in the app.
- **Some "Failed" requests on the Analytics page are expected.** They usually mean a tower your phone
  asked about isn't in the database yet, which is common for new towers. If *every* request fails and
  **Database nearby** stays empty, check that the whole key was pasted.

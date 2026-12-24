# Connect your own tools to your Google account, from zero

> 🇬🇧 English | 🇷🇴 [Română](README.ro.md)

n8n, an AI agent or your own script can read a Google Sheet, add a calendar event or upload a video to YouTube. Before that, Google needs to know which app is asking and what you allow it to do. These steps set that up.

You do them once per project. I did them on 24 December 2026, to upload videos to YouTube from my PC with [yt-pipeline](https://github.com/Dorusto/yt-pipeline). Google moves its buttons from time to time, so your screens may look a little different.

**What you have at the end:** a Google Cloud project, the APIs you need turned on, and a client ID and secret to give to your tool.

**What you need:** a Google account. I did not need a bank card or the free trial for this.

## 1. Create the project

1. Open <https://console.cloud.google.com/projectcreate> with the Google account you want to connect.
2. Write a name under **Project name** and press **Create**.
3. Select the new project in the top bar. Check that it is still selected at every step below.

## 2. Turn on the APIs you need

An API is the door through which a program talks to a Google service. Each service has its own. Open the ones you need and press **Enable**:

| Service | Page |
|:--|:--|
| YouTube | [YouTube Data API v3](https://console.cloud.google.com/apis/library/youtube.googleapis.com) |
| Sheets | [Google Sheets API](https://console.cloud.google.com/apis/library/sheets.googleapis.com) |
| Drive | [Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com) |
| Calendar | [Google Calendar API](https://console.cloud.google.com/apis/library/calendar-json.googleapis.com) |
| Gmail | [Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com) |

If Google suggests **Create credentials** here, skip it. That is step 5.

## 3. Set up the login screen

This is what you see when your tool asks for access. Google calls it "Google Auth Platform"; older guides call it "OAuth consent screen".

1. Open <https://console.cloud.google.com/auth/branding> and press **Get started**.
2. **App Information:** write a name and choose your email.
3. **Audience:** choose **External**.
4. **Contact Information:** write your email.
5. **Finish:** accept the policy, then press **Continue** and **Create**.
6. Open <https://console.cloud.google.com/auth/audience>, go to **Test users**, press **Add users** and add your own Google address.

## 4. Stop the login from expiring every 7 days

A new app starts in "Testing". There, Google ends the login [after 7 days](https://developers.google.com/identity/protocols/oauth2). The way out is **In production**:

1. On the [Branding page](https://console.cloud.google.com/auth/branding), fill in the three links under **App domain**: home page, privacy policy and terms of service. I could not press the next button without them. I used pages from my own website.
2. Leave the logo empty. With a logo, Google asks you to send the app for verification.
3. Save, open the [Audience page](https://console.cloud.google.com/auth/audience) and press **Publish app**.
4. Check that the status is **In production**. If your tool was already connected, connect it once more.

"Publish" does not make your data or your videos public. It means that the app is no longer limited to your test users. An app with fewer than 100 users [can be used without verification](https://support.google.com/cloud/answer/13464323), but Google may warn you at login that the app is not verified. Continue only if it is your own app.

You can skip this step and stay in "Testing" if logging in every week is fine for you. **Back to testing**, on the same page, undoes it.

## 5. Create the key for your tool

1. Open <https://console.cloud.google.com/auth/clients> and press **Create client**.
2. Choose **Web application** and write a name, for example the name of your tool.
3. Under **Authorized redirect URIs**, press **Add URI** and paste the address that your tool gives you. Google sends you back there after login, so it must be identical, letter by letter:
   - **n8n:** copy the "OAuth Redirect URL" from the Google credential window in n8n;
   - **youtubeuploader**, which yt-pipeline uses: `http://localhost:8080/oauth2callback`;
   - **another tool:** look for "redirect URI" or "callback URL" in its documentation.
4. Press **Create**.
5. **Before you close the window**, download the JSON file or copy the client ID and the secret. Google shows the full secret [only once](https://support.google.com/cloud/answer/15549257).

## 6. Connect your tool

Give your tool the client ID and the secret, or the JSON file, then log in with Google when it asks. Read the list of permissions before you accept it.

Keep the secret like a password: not in a public repository, not in a chat, not in a screenshot. On Linux, I keep the file readable only by me:

```bash
chmod 600 client_secrets.json
```

## If it does not work

| What you see | What to check |
|:--|:--|
| `redirect_uri_mismatch` | The address from step 5 is not identical to the one your tool uses. A change can take from 5 minutes to a few hours. |
| The login stops after 7 days | The app is still in "Testing", or you logged in before step 4. Log in once more. |
| The API is not enabled | The API from step 2 is off, or it is on in another project. |
| You lost the secret | Add a new one on the client's page, then disable the old one. |

To remove a tool's access, open <https://myaccount.google.com/permissions>.

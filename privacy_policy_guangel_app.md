# Guangel Privacy Policy

## 1. Introduction

Guangel collects only what it needs to alert the people you trust and never sells your data. Guangel shows banner ads only on its information screens, never during an alert. This policy explains what the Guangel app for Android and iPhone ("Guangel", "the app") collects, why, where it is stored, who can see it, how long it is kept, and how you can delete it.

Guangel is developed and operated by Hayde117 ("we", "us", "our"), an independent developer. Hayde117 is the data controller for the personal data described here.

- **Effective date:** 24 November 2026 (last updated 12 December 2026: battery level and what happened during an alert, and downloading and printing from the link)
- **Contact:** haydelawal@gmail.com
- **Applies to:** the Guangel app on Google Play and the App Store, and the web page your trusted contacts open from a Guangel link (the "viewer").

By creating an account or using Guangel you agree to this policy. If you do not agree, please do not use the app.

## 2. Summary

Everything Guangel stores in the cloud lives in Google Firebase and Google Cloud in the European Union (Madrid, Spain region), encrypted in transit and at rest.

| Data | Why we need it | Where it is stored | Who else can see it | How long it is kept |
| --- | --- | --- | --- | --- |
| Email address and password | To sign you in | Firebase Authentication (password stored only as a one-way hash by Google) | No one | Until you delete your account |
| Trusted contacts (name, phone, optional email) and groups | To know who to alert | Cloud Firestore | No one; the people themselves receive your alert texts | Until you delete them or your account |
| Your own alert messages | To send the text you wrote | Cloud Firestore | Your chosen recipients, when you send an alert | Until you delete them or your account |
| Location during an alert or check-in, with your phone's battery level | To show your recipients where you are, and whether your phone may run out | Cloud Firestore | Anyone holding that alert's link, until the alert is deleted (read-only once sharing ends) | Your auto-delete setting (default 30 days, maximum 180) |
| What happened during an alert: when recording started and stopped, when your phone went offline or came back (and whether over Wi-Fi or mobile data), weak signal (Android), low battery, and when Guangel was stopped and came back | So your recipients, and you in History, can see what went wrong and play the recording from that moment | Cloud Firestore | Anyone holding that alert's link, until the alert is deleted (read-only once sharing ends) | Your auto-delete setting (default 30 days, maximum 180) |
| Audio recorded during an alert | Evidence you choose to capture | Cloud Storage for Firebase | Anyone holding that alert's link: live, about a minute behind, while it records, then until the alert is deleted (read-only once sharing ends) | Your auto-delete setting (default 30 days, maximum 180) |
| Alert and check-in records | Your History, and to make links work | Cloud Firestore | No one | Your auto-delete setting |
| Names your recipients give when they tap "I've got this" | So you, and the others you alerted, know who is responding | Cloud Firestore | You, and anyone holding that alert's link, until the alert is deleted (read-only once sharing ends) | With the alert (your auto-delete setting) |
| Checklist progress and app settings | So they follow you between phones | Cloud Firestore and your phone | No one | Until you delete your account |
| App PIN and decoy settings | To lock the app | Your phone only (PIN as a salted hash; on iPhone, in the Keychain) | No one | Until you turn the lock off or uninstall |
| Crash reports and basic usage events | To fix bugs and keep the app reliable | Firebase Crashlytics and Google Analytics for Firebase | Google, as our processor | Up to 90 days (crashes); up to 14 months (analytics) |
| Notification token | To deliver Cate safety tips you opted into, and notices about the app (for example that an update is available) | Firebase Cloud Messaging (and, on iPhone, Apple Push Notification service) | Google and Apple, as our processors | Until you uninstall |
| Advertising ID and ad interactions | To show banner ads on the Cate and History screens, personalised only with your consent where the law requires it | Google AdMob | Google, which runs the ads | As set by Google's own policy |

We do **not** sell personal data. The ad service (Google AdMob) gets only device and ad details, never your location, recordings, contacts or messages, and personalises ads only with your consent where the law requires it.

## 3. Information we collect

We collect information you give us, information created when you use safety features, and limited technical data about the app.

### 3.1 Information you give us

- **Account details.** Your email address and a password. Google Firebase Authentication stores the password as a one-way hash; we never see it.
- **Trusted contacts.** For each person you add: a name, a phone number with its country code, and optionally an email address. You can add up to 50 individuals.
- **Groups.** A group name and which of your contacts belong to it (up to 10 groups of 5 people).
- **Your chosen recipients.** Which contacts or group receive your SOS by default.
- **Custom messages.** Up to 10 messages you write yourself (160 characters each), with optional event tags such as "Airport".
- **Settings.** Your preferences, such as the default sharing time, how the SOS screen starts, the SOS button style, the auto-delete period and reminder choices.
- **Checklist progress.** Whether each Cate checklist item is marked Done, Not yet or N/A.

You choose to give us information about your trusted contacts. Please only add people who have agreed to receive safety alerts from you.

### 3.2 Information created when you use safety features

- **Precise location.** Collected **only** while an SOS alert or a check-in alert is active. It includes latitude, longitude, accuracy and time. Guangel does not track your location at any other time.
- **Route.** While an alert is active, Guangel saves a point when you move about 25 metres or more, so your recipients can see where you started and where you were last seen.
- **Audio recordings.** If you allow microphone access, Guangel records audio during an active SOS alert, for as long as the alert runs (at most 60 minutes, the longest sharing time). Recording stops when you stop the alert or its sharing time ends. Each recording is made twice from the same microphone:
  - a **live recording** at a lower quality (32 kbps), sent in pieces about once a minute while the alert runs, so the people you alerted can listen in about a minute behind, even on a weak connection;
  - a **clearer recording** (64 kbps), sent when the alert ends, after the rest of the live one. Once it has arrived it replaces the live recording on the link page.

  Android always shows the microphone indicator and a notification while recording; iPhone shows its microphone indicator.
- **Battery level.** While an alert is active, Guangel sends your phone's battery level (a percentage) and whether it is charging with each location update.
- **What happened during the alert.** While an alert is active, Guangel notes when recording started and stopped (and where that moment falls in the recording), when your phone went offline or came back online and whether that was over Wi-Fi or mobile data, when the signal was weak (Android only), when the battery dropped to 15% and 5%, and, if Guangel was stopped (for example the phone restarted or the app was closed), when it stopped and came back and whether the phone restarted. To know this, Guangel notes on your phone every few seconds that the alert is still running; that note stays on your phone and is deleted when the alert ends. Nothing here is collected outside an active alert.
- **Alert records.** For each alert: when it started and ended, which message was used, the sharing time you chose, and its status.
- **Check-in timers.** The due time you set, the message you chose for it (if you picked one of your own instead of Guangel's usual wording), and whether you checked in. This is kept on your phone only. If a check-in alert goes out, it is stored like any other alert.

### 3.3 Information collected automatically

- **Crash reports** (Firebase Crashlytics): device model, operating system version, app version, and the technical details of the crash. Crash reports do not include your contacts, messages, location or recordings.
- **Usage events** (Google Analytics for Firebase): basic events such as app opens and screen views, with an app-instance identifier. The iPhone app doesn't use Apple's advertising identifier and doesn't track you. We never log contact details, message text, locations or links.
- **Notification token** (Firebase Cloud Messaging; on iPhone, through Apple's push service): a device token used to deliver Cate's safety tips if you turn them on, and occasional notices about the app, such as an available update. It is not linked to your account. While the decoy screen is on, the app doesn't show these, so a notification can't give it away (on iPhone it stops listening for them).
- **Ads** (Google AdMob): your device and app details, IP address, how you interact with the ads, and on Android your device's advertising ID. The iPhone app never asks for Apple's advertising identifier, so it doesn't track you and shows no tracking prompt. Shown only on the Cate and History screens, never during an alert. Where the law requires it (for example in the EU and UK), Google asks for your consent first.
- **Network status:** the app checks whether you are online (and, on Android, whether the connection is weak), so it can tell your recipients the link may be delayed. Outside an alert this stays on your phone. During an alert, losing and regaining your connection (and, on Android, a weak signal) is saved with the alert, as described in section 3.2.

### 3.4 Information about people who open your link

When a trusted contact opens your Guangel link, our viewer service receives the standard information any website receives: their IP address, browser type and the time of the request. We use the IP address only to limit abusive traffic (120 requests per minute) and do not store it with your data. Google Cloud keeps standard request logs for up to 30 days. Their browser also loads map images from OpenStreetMap (see section 8).

If someone you alerted taps **I've got this** on that page, they are asked who they are. The name they type (up to 40 characters) and the time are saved with your alert. You see them in the app and in History, and everyone else who opens the link sees them too, so your contacts can coordinate. They are deleted with the alert. To prevent abuse, each IP address can send only a few of these a minute.

## 4. App permissions

Guangel asks for each permission only when a feature needs it, and explains why first. You can refuse or withdraw any permission in your phone's Settings; the app tells you what will not work and offers a button to open Settings.

| Permission | What it is used for | If you refuse |
| --- | --- | --- |
| Precise and approximate location | Sharing where you are during an active alert or check-in alert | Alerts still send your message, but without a working location |
| Microphone | Recording audio during an active SOS alert | Alerts work without a recording |
| Send SMS (optional) | **Only** to text your chosen contacts automatically when you miss a check-in. Guangel asks for your agreement in the app before you turn this on, and never uses it for anything else | When a check-in is missed, Guangel shows a notification and opens your messaging app with the alert ready for you to send |
| Notifications | Showing that location sharing is on, check-in timer warnings, and safety tips you opt into. Guangel's notifications are silent (no sound or vibration), so they don't draw attention to you | You will not see timer warnings or tips |
| Foreground service (location, microphone, data sync) | Keeping an alert running and uploading safely while the app is in the background | Required for alerts to work |
| Exact alarms | Firing a check-in alert on time | The check-in alert may fire a few minutes late |
| Internet and network state | Talking to our servers and detecting a weak connection | The app cannot sync |

**On iPhone,** Guangel asks for location as "While Using the App". It keeps working with the screen off only while an alert is running, and iOS shows its location indicator throughout. The iPhone app has **no Send SMS permission and never texts by itself**: a missed check-in shows a notification, and tapping it opens Messages with the alert ready for you to send. Its check-in reminders are marked "Time Sensitive", so they can reach you through a Focus. Foreground services, exact alarms and the Send SMS permission above are Android-only. The iPhone widget reads only your SOS button style, so it can wear the same disguise as the app.

Guangel does **not** request access to your camera, your address book, your SMS inbox, or your location in the background outside an active alert. Guangel never reads your messages. SOS alerts are sent through your phone's own messaging app, where you tap Send yourself.

## 5. How we use your information

We use your information only to run Guangel's safety features, keep the service secure, and fix problems.

| Purpose | Data used | Legal basis (EU/UK GDPR, Nigeria NDPA) |
| --- | --- | --- |
| Create and secure your account | Email, password | Performance of our agreement with you |
| Send alerts and show your location and recording to your recipients | Contacts, messages, location, audio, alert records | Performance of our agreement; your explicit action of starting an alert |
| Send an SMS automatically when you miss a check-in | Check-in timer, chosen contacts, message, location link | Your consent, which you can withdraw in Settings |
| Keep your History, checklists and settings | Alert records, checklist progress, settings | Performance of our agreement |
| Send Cate safety tips | Notification token | Your consent (off by default) |
| Tell you about the app, such as an available update | Notification token | Our legitimate interest in keeping your safety app working and up to date |
| Prevent abuse and control costs | Alert counts per hour and day, viewer IP addresses | Our legitimate interest in keeping the service safe and available |
| Fix crashes and improve reliability | Crash reports, usage events | Our legitimate interest in a working app |
| Meet legal obligations | Any data required by law | Legal obligation |

We do **not**:

- show ads on the SOS screens or while an alert is running, or let the ad service see your location, recordings, contacts or messages;
- sell, rent or trade your personal data;
- use your location, recordings or contacts for marketing, profiling or automated decisions;
- send messages to your contacts except the alerts you start or the check-in alerts you set up.

## 6. How alerts and links work

An alert is a text message from your own phone number containing your message and a private web link that shows your location, and your recording if there is one.

**SOS alerts.** When you start an SOS, Guangel opens your phone's messaging app (on iPhone, Apple's Messages sheet) with the message and recipients filled in. You tap Send. The text is sent by your mobile carrier like any other SMS, at your normal carrier rates. Guangel does not see the delivery or read replies.

**Sending without chosen recipients.** If you haven't chosen anyone to receive your SOS, the alert still starts: Guangel opens your phone's share sheet with your message and link, and you pick the app (for example WhatsApp, Telegram or SMS) and the person to send it to. You can also use **Share alert** during any SOS to send the link the same way. The message is then delivered by the app you picked, under that app's own privacy policy. Guangel does not see who you sent it to, what that app does with it, or any replies.

**Check-in alerts.** When you set a check-in timer and do not cancel it in time, Guangel alerts the contacts you chose. The alert uses the message you picked when you started the timer: Guangel's usual check-in wording ("I set a Guangel check-in timer and didn't check in. Please check on me."), or one of your own messages, which is sent after "Missed check-in:" so your contacts know it was sent for you. Either way it includes your location link.

- **If you agreed to automatic sending (Android only),** Guangel sends the SMS directly from your phone, in the background, using the Send SMS permission. Guangel shows you this before you agree, and you can turn it off at any time in Settings.
- **If you did not agree, and always on iPhone,** Guangel shows a notification and opens your messaging app with the alert ready, and you tap Send.
- Automatic sending needs your phone to be on and to have mobile signal. If your phone is off or out of coverage, the text cannot be sent.

**The link.** Each alert has its own link containing a long random code (256 bits). Anyone who has the link can open it in a browser, without an account, until the alert is deleted (see Expiry). It shows:

- your message;
- your latest location, its accuracy and when it was updated, plus your route (start and last-seen points) with the times you were at each point;
- your phone's battery level;
- a "What happened" list: when recording started and stopped, when your phone was offline, low battery, and when Guangel was stopped and came back;
- the audio recording, if one is being made: while the alert runs, the live recording about a minute behind; after it ends, the full recording;
- the names of anyone who has said "I've got this", and when;
- when live sharing ends.

It does **not** show your name, email, phone number or your other contacts.

**Expiry.** Live sharing lasts for the sharing time you chose (15, 30 or 60 minutes; default 30), counted from when the alert started. Our server enforces this: after that, the link shows a read-only replay: the route, your message and any recording, with no live updates, no "I've got this" button and no responders' names. The replay keeps working until the alert is deleted, by you or by automatic deletion. Stopping an alert early stops new location updates immediately.

**Forwarded links and copies.** A link can be forwarded or copied by anyone who receives it, and we cannot undo what someone has already seen. Anyone with the link can also download the recording and print or save the page (for example to give to the police), and copies they keep are outside our control: deleting the alert does not delete them. Only send alerts to people you trust.

**Replay links.** In History you can make a separate replay link for a past alert, to show it to someone new. It opens the same read-only replay, works for 7 days, and stops working if you delete the alert. As with alert links, we store only a one-way hash of its code.

**Weak or no connection.** If you are offline, Guangel still prepares the text with the link, adds a note that the link may take a while to work, and uploads your location as soon as you are back online.

## 7. Where and how your data is stored and protected

Your cloud data is stored by Google in the **europe-southwest1 (Madrid, Spain)** region, in services Google runs on our behalf. The daily job that deletes old alerts runs in Google's Belgium region (europe-west1); it only deletes data and keeps nothing there.

| Service (Google) | What it holds |
| --- | --- |
| Firebase Authentication | Your email and hashed password |
| Cloud Firestore | Contacts, groups, messages, settings, checklist progress, alert records, locations |
| Cloud Storage for Firebase | Audio recordings |
| Cloud Functions and Cloud Run | The servers that register links and show the viewer page; they do not keep your data |
| Firebase Crashlytics, Google Analytics, Cloud Messaging, Remote Config | Crash reports, usage events, notification tokens, app configuration |

**How we protect it:**

- All traffic between the app, the viewer and Google uses HTTPS (TLS). Data is encrypted at rest by Google.
- Database rules let each signed-in user read and write only their own data. Link records and abuse counters can only be read by our servers.
- We store only a one-way **hash** of each link's code, never the code itself. Someone who obtained a copy of our database could not use it to open your links.
- Recordings are never public. The viewer plays them, and lets them be downloaded, only to someone holding the alert's link, passing them through our server; recordings from older app versions are given out as a signed audio address that stops working after a few minutes.
- Our servers limit how many links each account can create (by default 10 per hour and 30 per day) and how often each IP address can load the viewer.
- The viewer page tells search engines not to index it and does not send the link to other websites.

**On your phone:** Guangel keeps a local copy of your contacts and checklist progress so they work offline, and your check-in timer with the message you chose for it until the timer ends. If you set an app PIN, only a salted hash of it is stored, on your phone only: bcrypt on Android, PBKDF2 in the Keychain on iPhone. Recordings (the live pieces and the clearer copy) are kept in the app's private storage until uploaded, then deleted from the phone.

No system is perfectly secure. If we learn of a breach that affects your personal data, we will notify you and the relevant authorities as the law requires.

## 8. Who we share information with

We share your information only with the people you choose to alert and with the service providers that run Guangel. We do not sell it.

| Recipient | What they receive | Why |
| --- | --- | --- |
| **Your chosen recipients** | Your alert text, and through the link your location, route, battery level, what happened during the alert and recording (live while it records) until the alert is deleted (read-only once sharing ends) | Because you sent them an alert |
| **Your mobile carrier** | The text messages you send, like any SMS | To deliver them |
| **Any app you share an alert through** | The alert text and link, when you pick that app in the share sheet | To deliver your alert to the person you chose there. That app's own privacy policy applies |
| **Google LLC / Google Ireland** (Firebase and Google Cloud) | All cloud data listed above, as our data processor | Hosting, sign-in, database, storage, crash reporting, analytics, notifications. See [Firebase privacy](https://firebase.google.com/support/privacy) |
| **Apple** (iPhone app) | Your push token and the notifications sent to it | To deliver Cate tips and app notices through Apple Push Notification service |
| **OpenStreetMap Foundation** | The recipient's IP address and the map area being viewed, when their browser loads map images | To draw the map on the viewer page. See the [OSMF privacy policy](https://osmfoundation.org/wiki/Privacy_Policy) |
| **Google AdMob** | Your advertising ID (Android), IP address, device and app details and ad interactions; never your location, recordings, contacts or messages | To show banner ads. See [how Google uses data from apps](https://policies.google.com/technologies/partner-sites) |
| **Authorities** | Only what the law requires | If we receive a valid legal request, or to protect someone's life or safety |
| **A buyer or successor** | Your data, under this same policy | If Guangel is sold or transferred; we will tell you first |

Guangel is a communication tool. **We do not contact emergency services for you,** and we do not share your data with them unless the law requires it.

## 9. How long we keep data, and how to delete it

Alerts, locations and recordings are deleted automatically 30 days after the alert by default; you can change this to anywhere up to 180 days in Settings.

**Automatic deletion.** A daily job on our server permanently deletes every alert older than your setting, with its locations, route, battery levels, what happened, recording and link record. Alerts sent by a missed check-in follow the same setting.

**Removed links.** When an alert is deleted, or a day after a replay link runs out, we keep only a one-way hash of its code and the time it was removed, for up to 180 days. This lets the page say "This link is no longer available". It contains nothing about you, your contacts or your location, and cannot be used to open the link.

**Delete on demand.** In History you can delete a single alert, or all of them, at any time. This removes its locations, route, battery levels, what happened, recording and link straight away, and its links (the alert link and any replay links) stop working.

**Delete your account.** In the app, open the menu, then Settings, then **Delete account**. You will be asked for your password. We then permanently delete:

- your sign-in account;
- your contacts, groups and messages;
- all alerts, locations, routes, recordings and link records;
- your settings and checklist progress;
- the data stored on your phone by Guangel.

Deletion from our live systems is immediate. Google's encrypted backups may hold copies for up to 30 more days before they are overwritten. Crash and analytics data is not linked to your account and expires on its own schedule (see section 2).

If you cannot use the app, email haydelawal@gmail.com from the address on your account and we will delete it within 30 days. You can also use our account deletion page: [github.com/Haydelawal/privacy_policy/…/account_deletion_guangel_app.md](https://github.com/Haydelawal/privacy_policy/blob/main/account_deletion_guangel_app.md).

Uninstalling Guangel deletes the data on your phone, but **not** your cloud account. Delete your account first if you want everything removed.

## 10. Your rights and choices

You can see, change, export or delete your data, and withdraw any consent, whenever you like.

Most of this you can do yourself in the app:

- **See and correct:** contacts, groups, messages, settings and History are all visible and editable in the app.
- **Delete:** single alerts, all alerts, or your whole account (section 9).
- **Withdraw consent:** turn off automatic check-in texts, Cate tips or the app lock in Settings, or revoke any permission in your phone's Settings.
- **Limit analytics and ads:** on Android you can reset or delete your advertising ID, or turn off usage and diagnostics, in your phone's Google settings. Where the law requires it, Settings → Ad privacy choices in the app (Android and iPhone) changes your ad consent.

Depending on where you live, you may also have the right to:

- get a copy of your data in a portable format;
- restrict or object to some processing;
- know which categories of data we collect and why (California CCPA/CPRA);
- lodge a complaint with your data protection authority, such as the Nigeria Data Protection Commission, the Spanish AEPD, your EU or UK supervisory authority, or the California Privacy Protection Agency.

To make any request, email haydelawal@gmail.com. We will reply within 30 days, and may ask you to confirm you own the account. We will never treat you differently for using your rights.

## 11. Other important information

**Children.** Guangel is not intended for anyone under 13, and we do not knowingly collect data from children. If you believe a child has created an account, email haydelawal@gmail.com and we will delete it.

**International transfers.** Your data is stored in the EU. Google may process some of it in other countries, such as the United States, under Standard Contractual Clauses and the EU-US Data Privacy Framework.

**Safety disclaimer.** Guangel helps you reach people you trust. It does not replace calling emergency services, does not contact the police or ambulance for you, and cannot guarantee that a message is delivered, that a link loads, or that anyone responds. If you are in immediate danger, call your local emergency number.

**Recording laws.** Some places require everyone's consent before a conversation is recorded. You are responsible for using the audio feature in line with the law where you are. Remember that anyone holding your alert's link can listen to the recording while it is being made.

**Changes to this policy.** If we make an important change, we will tell you in the app before it takes effect and update the date at the top. Earlier versions are available on request.

**Contact us.** Hayde117, haydelawal@gmail.com, 8 Oladosu Sanusi Street, Lagos 102215, Nigeria.

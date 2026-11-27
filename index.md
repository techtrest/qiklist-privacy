# Calluna Privacy Policy
Last updated: November 27, 2026

## In short

Calluna stores your account and shopping list data on a server we run ourselves, in Germany. To deliver push notifications, some of that content currently passes through Google's Firebase service. We never show ads, sell your data, or use analytics or advertising tools. You can export or delete your data yourself, any time, from inside the app.

## Who we are

Calluna (formerly Qiklist) is developed by Oliver Fricke, an independent developer based in Poland. If you have questions about privacy, contact techtrest@pm.me.

## What we collect

To use Calluna's account and sharing features, we collect:
- Your email address, and either a securely hashed password, or — if you sign in with Google — the email and name Google gives us instead of a password, plus your Google account ID (the identifier Google assigns to your Google account), so that later Google sign-ins reach the same Calluna account. It is deleted with your account.
- An optional display name
- The contents of your shopping lists: item names, categories, and quantities
- Invites between accounts: if you invite someone who already has a Calluna account, or accept such an invite, we record the invitation linking your account to theirs.
- Invite codes: if you share an invite link or code, we store the code with your account, the list it is for, and its dates (see "Invite codes" below).
- A push notification token, used to deliver notifications to your device
- A Firebase installation ID — a device identifier that Google's push notification service assigns automatically (see "Service providers" below)

## Using the app without an account

You can use Calluna without creating an account. In that case, your list data stays entirely on your device and is never sent to our servers.

One caveat: when the app starts, it asks Google's Firebase service for a push-notification token, regardless of whether you're signed in. This means Google's Firebase Installations service registers that your device exists, even if you never create a Calluna account or turn on notifications. No list content or personal information is included in this request.

If you install Calluna from an invite link, the app also contacts our server before you sign in, to look up the invite (see "Invite codes" below). That request carries only the invite code, and our server sees your IP address like any other request.

## Where your data is stored, and how it's protected

Once you create an account, your data is stored on a server we rent from Hetzner in Germany and administer ourselves.

- **In transit:** all traffic between the app and our server is encrypted (TLS).
- **At rest:** the database itself is not encrypted at rest. To be plain about it: your list contents are not end-to-end encrypted, and they are not encrypted on disk.
- **Backups:** we take a nightly backup, encrypted with AES-256 before it leaves the server, and store it in Hetzner's object storage, also in Germany. Backups are deleted after at most 8 days.

## Service providers

We use a small number of outside services to run Calluna. Here's what each one receives, and why:

| Service | What it receives | Why |
|---|---|---|
| **Hetzner** (Germany) | Your account data and list contents; encrypted nightly backups | Hosting our server and storing backups |
| **Google Firebase Cloud Messaging** | The content needed to build your notification — currently this can include item names, list names, and the name (or email address, if you haven't set a display name) of the partner who triggered it — plus your device's push token, your Firebase installation ID, and delivery telemetry Google collects automatically | Delivering push notifications to your device |
| **Google Sign-In** | Your Google sign-in token, only if you choose to sign in with Google | Verifying your identity when you sign in with a Google account |
| **Resend** | Your email address, and the content of account emails (verification and password-reset links) | Sending account-related emails |

Hetzner is based in the EU, so no international transfer safeguard is needed there. Google is US-based; where personal data leaves the EU, we rely on the EU–US Data Privacy Framework or Standard Contractual Clauses. Resend, our email provider, is also a US company and stores email data in the United States regardless of where it's sent from — this transfer is covered by the EU–US Data Privacy Framework (Resend is certified) and the Standard Contractual Clauses in Resend's data processing agreement.

To be direct about the Firebase point above: to show you a notification like "your partner added milk," we currently have to send the item name itself through Google's servers as part of the message. As of this policy, that's how notifications work.

**Voice input.** The microphone button opens your phone's own speech-recognition dialog, which on most Android phones is Google's. Calluna doesn't ask for microphone permission and never receives your audio: it gets back only the recognized text, which it handles exactly like text you type. The speech recognition itself is Google's service (or your phone's speech provider's), under its own terms, not ours.

**Rating prompt.** If Calluna asks you to rate it, the rating window is Google Play's own: your rating and review go to Google, not to us.

## Server logs

Our server logs each request it receives, including the IP address it came from, for security and troubleshooting. These logs record the address that was requested, which for invite links includes the invite code. They are deleted after 14 days, like all request logs. We don't run a separate web-server access log.

## Reporting an issue

If you use "Report an issue" in the app, it opens your own mail app with a message addressed to techtrest@pm.me. By default, a diagnostic log from your device is attached — you can remove it before sending. This email goes directly to the developer, not through our servers, and isn't covered by the retention periods below; it's handled like any email you choose to send us.

## Legal basis for processing (GDPR)

- **Creating an account, syncing your lists, sharing a list (including by invite code), and sending you notifications:** necessary to perform our contract with you — providing the app's features.
- **Server logs and other security measures:** our legitimate interest in keeping the service running and secure.

## How long we keep your data

- **Account data and list contents:** until you delete your account.
- **Backups:** up to 8 days.
- **Server logs:** 14 days.

To be honest about the gaps: we don't yet have an automatic cleanup process for pending invites that are never accepted or declined, for invite codes that expire or are used, or for accounts that never verify their email address. These can persist longer than they ideally should.

## Sharing a list

Calluna lets two people share a single shopping list. Once you invite someone or accept an invite, both people can see the list's contents, and either person can invite, leave, or remove the other at any time. Neither of you has special powers over the other. Behind the scenes the list is recorded under the person who created it, but that changes nothing about what each of you can do. If either of you leaves, the list stays with the person who remains.

The app also stores your partner's display name and email address on your device, so it can show you who you're sharing the list with. This local data is excluded from device backups, and is removed if you uninstall the app.

## Invite codes

You can invite someone who doesn't have an account yet by sharing an invite link and code from the app.

**What we store.** For each code, our server stores the code itself, your account, the list it is for, when it was created, and when it expires (14 days after creation). Each code works once. When someone uses it, we also record when and which account used it.

**When a code stops working.** A code stops working when it is used, when its 14 days are up, or when the person who created it is no longer on the list. Expired and used codes are not deleted automatically (see "How long we keep your data"). They are deleted when you delete your account, or when the list they belong to is deleted.

**What a code reveals.** Anyone holding a code can see, without signing in, the first name from the inviter's display name (if they set one) and the name of the list, plus the code's expiry date. Nothing else is shown, such as email addresses or other members. Treat a code like a key to your list: whoever uses it first joins.

**Google Play install referrer.** When someone installs Calluna from your invite link, Google Play passes the link's referrer to the app. When Calluna is installed from Google Play, the app reads the referrer once on first launch (if Play doesn't answer, it tries again on a later launch). It looks only for an invite code. If there is one, the app sends that code to our server to look up the invite. Nothing else from the referrer is used or stored, and the app does not write the code to its own log.

**Sharing an invite.** When you share an invite, the message goes through the app you pick (WhatsApp, SMS, Quick Share, and so on). Those apps handle the message under their own policies, not ours.

On the invited person's device, the code is kept until they join, the invite turns out to be unusable, or they remove the app. It is excluded from device backups.

## Deleting your account

You can permanently delete your account and its data at any time, in the app: open the menu → Account → Delete account. You can also ask us to delete your account by emailing techtrest@pm.me.

Deleting your account is immediate. It also deletes the invite codes you created or used. If you were sharing a list with a partner, the list and its contents stay available to them — only your own account and your membership in that list are removed. Your data is excluded from backups going forward right away, and fully purged from existing backups within 8 days.

If you used Calluna without ever creating an account, uninstalling the app removes all your data, since nothing was sent to our servers (see the caveat above about Firebase).

## Exporting your data

You can export a full copy of your shopping list at any time, in JSON or CSV format, from inside the app. This happens entirely on your device — nothing needs to be sent anywhere to generate your export.

## What we do not do

- We do not show ads.
- We do not sell your data, ever.
- We do not use analytics or advertising SDKs. 'No tracking' means Calluna contains no analytics, advertising or tracking tools (none of the trackers on Exodus Privacy's list), and we don't build profiles of you.
- We do not use any AI features today. If we introduce one — for example, recipe parsing — we'll update this policy first, mark the feature clearly as AI-powered in the app, and send only the minimum data necessary to our AI provider to process your request.

## Your rights

Under GDPR and similar regional laws, you have the right to access, correct, export, or delete your personal data. The in-app export and delete-account features let you exercise these rights yourself, at any time. If you need anything beyond what those features offer, contact us at techtrest@pm.me.

You also have the right to lodge a complaint with a data protection supervisory authority. In Poland, that's the Prezes Urzędu Ochrony Danych Osobowych (UODO). If you live elsewhere in the EU, you can contact your own country's supervisory authority instead.

## Children

Calluna is not intended for children under 16. We don't knowingly collect data from children under 16.

## Changes to this policy

We may update this policy as the app changes. We'll always update the date at the top of this page when we do.

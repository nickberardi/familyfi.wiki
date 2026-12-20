# Phone and Watch app

The FamilyFi app lets you see the household and block or unblock internet from your iPhone, iPad, Mac, Apple Watch, Android phone or Wear OS watch. It talks to your own FamilyFi at home. There is no FamilyFi cloud account.

The people in your family use a separate app on their own phones, [FamilyFi Me](FamilyFi-Me).

![Pair Device](images/pair-device.png)

## Before you start

- **Get the app.** **Get the FamilyFi app** at the top of **Pair Device** links to it: the App Store for iPhone, iPad, Mac (Apple silicon) and Apple Watch, and the Google Play beta for Android and Wear OS.
- **Make your own login.** A phone signs in as one of the household's administrators, never as the built-in **admin** account. If you haven't yet, add a login for yourself on **Settings → Household** and make it **Admin**.
- **Pair at home.** Be on your home Wi-Fi when you pair. Turn on remote access (below) so the app reaches home when you're out.

## Choose how your phone reaches home

At home, you don't need remote access. On your home Wi-Fi, devices pair and work with **Remote access** set to **Off**. Turn on remote access so they reach home from anywhere else.

**Start with Quick tunnel.** It takes a minute and needs no account, domain or router change. Its address changes whenever FamilyFi restarts, and your devices find the new one through FamilyFi's lookup service without pairing again.

If you have a domain on Cloudflare, use **Cloudflare → Automatic** instead. You sign in to Cloudflare once, and the address never changes.

The other choices are for families who already run Tailscale, their own Cloudflare Tunnel or their own reverse proxy. Pick one under **Pair Device → Remote access**.

| Choice | Pick it if | What you do | On each phone |
| --- | --- | --- | --- |
| [**Quick tunnel**](Remote-access-Quick-tunnel) | You don't have a domain on Cloudflare. Most families start here. | Choose it. Nothing else. | Nothing |
| [**Cloudflare → Automatic**](Remote-access-Cloudflare-Automatic) | You have a domain on Cloudflare. | Sign in to Cloudflare from FamilyFi once, about five minutes. | Nothing |
| [**Tailscale**](Remote-access-Tailscale) | Your family already uses Tailscale. | Add a Tailscale container next to FamilyFi. | The Tailscale app, on every phone, your child's too |
| [**Cloudflare → Advanced**](Remote-access-Cloudflare-Tunnel) | You run your own Cloudflare Tunnel, or want Cloudflare Access in front of it. | Run and look after a `cloudflared` container. | Nothing |
| [**My domain**](Remote-access-home-network) | You already run a reverse proxy or VPN at home. | Point your proxy at FamilyFi and look after its certificate. | Your VPN app, if you use one |
| **Off** | You only use the app at home. | Nothing. | Works on home Wi-Fi only |

You can switch at any time. Paired devices pick up the change the next time they reach FamilyFi.

Each option has its own page with setup steps, checks and troubleshooting.

Remote access carries only what the app needs. The FamilyFi website and its sign-in page can't be reached through it, and nobody can sign in with a password from outside. Only a device you paired gets in.

## Pair your phone, tablet or Mac

1. On **Pair Device**, select **Pair a device**.
2. Give the device a name, such as *Nick's iPhone*, and choose which administrator it signs in as.
3. In the app, scan the QR code. If you're pairing the phone you're reading this on, copy the pairing code instead and paste it into the app.
4. The app shows the household's name and address. Check it's yours, and confirm.

The code works once and expires after five minutes.

**On a Mac**, open **Pair Device** in your Mac's browser and choose **Open in the FamilyFi app**, or copy the code and paste it into the app. On an iPad or a Mac, the app has a sidebar with the same sections as FamilyFi on the web.

## Add your watch

Your watch pairs through your phone, with nothing to scan. In the app on your phone, open **More → Watch**:

- **Apple Watch:** set up the FamilyFi Watch app from an iPhone that's paired with your Watch.
- **Wear OS:** set up the FamilyFi watch app (Wear OS 4 or later) on a watch connected to your Android phone.

The watch shows each person's status and lets you block, unblock and pause from your wrist.

## Alerts

The FamilyFi app can tell you when something needs you: a new device waiting in **Unassigned**, FamilyFi losing touch with your gateway and reaching it again, someone asking for more time in [FamilyFi Me](FamilyFi-Me), a FamilyFi Me phone with Screen Time off or not checking in, one of FamilyFi's rules changed in UniFi, a problem Checkup found, and a FamilyFi update ready to install or installed.

1. In FamilyFi, open **Settings → Household** and turn on **Send alerts to the FamilyFi app**. It's off until you turn it on.
2. In the app on each phone, open **More → Alerts**, turn on **Alerts on this device**, and choose what to hear about under **Send alerts about**.
3. Under **Sound**, **Play a sound for asks** plays a short sound when your child asks for more time. On silent, the alert still shows, without the sound.

Tapping an alert opens what it is about: **Unassigned** for a new device, the group's page for an ask, **Checkup** for a changed rule or a problem. Alerts go from your FamilyFi through FamilyFi's push relay to Apple or Google. Each is encrypted with a key only that phone and your FamilyFi hold, so the relay, Apple and Google can't read it. The relay keeps nothing. **What leaves your home** on the Alerts card says the same. The demo doesn't send alerts.

## Siri, Shortcuts and quick controls

- **iPhone and iPad:** say “Block internet for Sam in FamilyFi” or “Pause Sam in FamilyFi”, or add **Block**, **Unblock**, **Pause internet**, **Resume**, **Resume a rule**, **Add more time** and **Get status** to a shortcut or automation. They work without opening the app.
- **Control Center** (iPhone) and **Quick Settings** (Android) can block a group with one tap.
- **Android:** press and hold the FamilyFi icon to block a group, or add a group to your Home screen.
- **Timed blocks** count down in the Dynamic Island and on the lock screen on iPhone, with **More time** and **Unblock**, and as a live update on Android 16 and later.

Siri and the controls have their own sign-in, separate from the app's, with only what they need. They show up under **Paired devices** beside the device that set them up.

## Paired devices

**Paired devices** on Pair Device lists every phone, tablet, Mac and watch, when each was last seen, and how it reaches home. In the web app, agents are listed on **Pair Agent**. The app's Pair Device lists them too. A device's Siri and Shortcuts sign-in is listed under the device that set it up. [FamilyFi Me](FamilyFi-Me) phones are listed on **Pair FamilyFi Me**.

- **Revoke** signs a device out at once, for example a lost phone. Revoking a phone also signs out the watches and the Siri and Shortcuts sign-in it set up.
- **Show revoked** lists revoked devices. **Re-pair** gives a fresh code with the name filled in, and **Remove** takes one off the list for good.
- A phone that isn't used for 90 days is signed out and needs pairing again.

## In-home access

**In-home access** is FamilyFi's address on your home network, where you open it in a browser at home and where AI agents on a computer at home connect. Pair Device and Pair Agent show it, and you change it in **Settings → Household**. It's the address you opened FamilyFi at, unless you **Edit** it, for example to `http://192.168.1.20:7001` when you usually open FamilyFi by a name that only works on your computer.

## AI agents

**Connect an agent** on **Pair Agent**, in the web app, gives you a prompt to paste into an AI agent on your home network, such as Claude Code or Codex, so it can read the household and, if you allow it, make changes through FamilyFi's API. Choose what the agent may do before you copy the prompt. The code in it works once.

[AI assistants](AI-assistants), such as Claude and ChatGPT, connect from the internet with **Rules only** or **Read only**. **Remote access for AI assistants** on Pair Agent sets the address they use, and **Connect an agent** shows the **MCP address** to add as a custom connector.

An agent has its own sign-in, which you can revoke on Pair Agent, and never sees your password. **Full access** works on your home network only. No agent can change accounts, gateway settings, remote access or paired devices. Like phones, an agent acts as you, so sign in with your own login, not **admin**, to connect one.

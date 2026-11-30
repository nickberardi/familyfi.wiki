# Phone and Watch app

The FamilyFi app lets you see the household and block or unblock internet from your iPhone, iPad, Mac, Apple Watch, Android phone or Wear OS watch. It talks to your own FamilyFi at home. There is no FamilyFi cloud account.

The people in your family use a separate app on their own phones, [FamilyFi Me](FamilyFi-Me).

![Pair Device](images/pair-device.png)

## Before you start

- **Get the app.** **Get the FamilyFi app** at the top of **Pair Device** links to it: the App Store for iPhone, iPad, Mac (Apple silicon) and Apple Watch, and the Google Play beta for Android and Wear OS.
- **Make your own login.** A phone signs in as one of the household's administrators, never as the built-in **admin** account. If you haven't yet, add a login for yourself on **Settings → Household** and make it **Admin**.
- **Turn on remote access** (below). A phone pairs over the address it uses away from home, so **Pair a device** waits until remote access is on.

## Choose how your phone reaches home

Your phone needs a way to reach FamilyFi when you're away from home. Pick one under **Pair Device → Remote access**. You can switch at any time, and paired phones pick up the change the next time they reach FamilyFi.

| Choice | Good for | What you set up |
| --- | --- | --- |
| [**Quick tunnel**](Remote-access-Quick-tunnel) | Trying the app today | Nothing. The address changes whenever FamilyFi restarts, so it's not meant to stay on. |
| [**Cloudflare → Automatic**](Remote-access-Cloudflare-Automatic) | Most households with a domain on Cloudflare | Sign in to Cloudflare from FamilyFi once; FamilyFi creates and runs the tunnel. |
| [**Tailscale**](Remote-access-Tailscale) | Households already using Tailscale | A small container next to FamilyFi; phones join your tailnet. |
| [**Cloudflare → Advanced**](Remote-access-Cloudflare-Tunnel) | Running your own tunnel, optionally behind Cloudflare Access | A `cloudflared` container you manage. |
| [**My domain**](Remote-access-home-network) | Your own reverse proxy or VPN | A reverse proxy with an HTTPS certificate, and usually a port forward. |
| **Off** | Using only the website | Nothing. Phones can't reach home and can't pair. |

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

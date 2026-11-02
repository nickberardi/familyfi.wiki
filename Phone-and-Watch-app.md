# Phone and Watch app

The FamilyFi app lets you see the household and block or unblock internet from your iPhone, iPad, Apple Watch, Android phone or Wear OS watch. It talks to your own FamilyFi at home; there is no FamilyFi cloud account.

![Pair Device](images/pair-device.png)

## Before you start

- **Get the app.** **Get the FamilyFi app** at the top of **Pair Device** links to it for iPhone and Android.
- **Make your own login.** A phone signs in as one of the household's administrators, never as the built-in **admin** account. If you haven't yet, add a login for yourself on **Settings → Household** and make it **Admin**.
- **Turn on remote access** (below). Phones pair over the same address they use away from home, so **Pair a phone** waits until one is on.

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

Remote access only ever exposes what the app needs. The FamilyFi website and its sign-in page are never reachable through it, and nobody can sign in with a password from outside: only a phone you paired can get in.

## Pair your phone

1. On **Pair Device**, select **Pair a phone**.
2. Give the phone a name, such as *Nick's iPhone*, and choose which administrator it signs in as.
3. In the app, scan the QR code. If you're pairing the phone you're reading this on, copy the pairing code instead and paste it into the app.
4. The app shows the household's name and address. Check it's yours, and confirm.

The code works once and expires after five minutes.

## Add your watch

Your watch pairs through your phone, with nothing to scan. In the app on your phone, open **More → Watch**:

- **Apple Watch:** set up the FamilyFi Watch app from an iPhone that's paired with your Watch.
- **Wear OS:** set up the FamilyFi watch app (Wear OS 4 or later) on a watch connected to your Android phone.

The watch shows each person's status and lets you block, unblock and pause from your wrist.

## Paired devices

**Paired devices** on Pair Device lists every phone, watch and agent, when each was last seen, and how it reaches home.

- **Revoke** signs a device out at once, for example a lost phone. Revoking a phone also signs out the watches it set up.
- **Show revoked** lists revoked devices. **Re-pair** gives a fresh code with the name filled in, and **Remove** takes one off the list for good.
- A phone that isn't used for 90 days is signed out and needs pairing again.

## Home access

**Home access** on Pair Device is FamilyFi's address on your home network, which AI agents use. It's the address you opened FamilyFi at, unless you **Edit** it, for example to `http://192.168.1.20:7001` when you usually open FamilyFi by a name that only works on your computer.

## AI agents

**Connect an agent** on Pair Device gives you a prompt to paste into an AI agent on your home network, such as Claude Code or Codex, so it can read the household and, if you allow it, make changes through FamilyFi's API. Choose what the agent may do before you copy the prompt. The code in it works once.

An agent gets its own access, which you can revoke on Pair Device, and never sees your password. Agents connect on your home network only, and can never change accounts, gateway settings, remote access or paired devices. Like phones, an agent acts as you, so sign in with your own login, not **admin**, to connect one.

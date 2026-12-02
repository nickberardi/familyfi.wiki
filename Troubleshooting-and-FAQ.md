# Troubleshooting and FAQ

## Where to look first

- **The sync card**, at the bottom of the menu, says whether your gateway has your latest changes: **Gateway in sync**, **Waiting to sync**, **Partial apply** or **Sync needs attention**. Open **Sync** for the details, including who made each change. When something failed, the card has a **Sync now** button.
- **[Checkup](Checkup)** lists anything on your network that could get in the way of your rules.
- **Diagnostics** shows how hard your gateway and FamilyFi are working, which helps when the internet feels slow.

## Troubleshooting

### The gateway connection test fails

When **Test connection** (in setup, or on **Settings → Gateway**) doesn't work, FamilyFi says why under it. What each message means:

- **"UniFi didn’t accept that API key."** The key was copied only in part, or it was deleted in UniFi. Copy it again, or create a new one in UniFi Network under **Settings → Control Plane → Integrations**.
- **"UniFi’s cloud can’t find a console with that ID."** You connect through UniFi's cloud, and the **Console ID** doesn't match a console that key can see. Copy the console ID again from UniFi Site Manager.
- **"FamilyFi can’t reach a gateway at …"** Nothing answered at that address. Check the address is your gateway's, and that the computer running FamilyFi is on your home network.
- **"Your gateway runs UniFi Network … FamilyFi needs UniFi Network 10.4.57 or later."** Update UniFi Network on your console, then test again.
- **"The device at … isn’t answering as a UniFi gateway."** The address belongs to another device, or the console doesn't run UniFi Network 10.4.57 or later. Check the address, and the version.
- **"FamilyFi doesn’t trust your gateway’s certificate."** Your gateway uses its own certificate. On **Settings → Gateway**, select **Edit connection**, turn on **Allow self-signed TLS (local consoles)** and test again.
- **"Your gateway has more than one site."** FamilyFi lists the sites under **Site**. Choose the one your home uses. To switch sites later, open **Settings → Gateway**, select **Edit connection**, choose the site, then paste your API key and select **Save and test**.
- **"UniFi Network couldn’t finish the test"** or **"FamilyFi couldn’t finish the test"**. Wait a minute and test again. If it keeps happening, restart the console, then [ask for help](#something-else) with the message.

### "Sync needs attention"

FamilyFi couldn't finish applying your rules to the gateway. The card shows the reason, and **Sync** shows what failed. The usual causes:

- **The gateway can't be reached.** Check the FamilyFi computer can reach the console's address, and that the console is up.
- **The API key stopped working**, for example because it was deleted in UniFi. Create a new one and paste it on **Settings → Gateway**.

FamilyFi tries again about every 30 seconds, and **Sync now** tries at once. Your gateway keeps the last rules it was given in the meantime.

### "Partial apply"

Some changes reached your gateway and some didn't. **Sync** shows which. This usually clears on the next sync; if it doesn't, the reason on **Sync** says what to fix.

### A schedule starts at the wrong time

Make sure **Timezone** on **Settings → Gateway** matches your UniFi console's time zone. The gateway runs the schedules on its own clock.

### A website rule doesn't block a site

Website rules work by watching the names devices look up (DNS), so a device using its own DNS gets around them: iCloud Private Relay, a browser's "secure DNS" setting, a phone's private DNS setting, or a VPN app. Turn on [Lock DNS](Rules-schedules-pause-and-allow#lock-dns) for that person, or use a category or app rule instead. Checkup also tells you if one of your networks hands out its own DNS server.

### A phone lost internet after Lock DNS was turned on

The phone is probably set to its own private DNS name. On Android, set **Private DNS** back to **Automatic**. Lock DNS blocks other DNS servers, so the phone can't look anything up until it uses your network's DNS again.

### A smart TV or streaming stick stopped working

If it's covered by Lock DNS, it may insist on Google's DNS. Take it out of **Applies to** on Lock DNS. If it's covered by Block countries, a server it needs may be in a blocked country; take that country off the list.

### A new device had internet before it was quarantined

FamilyFi looks for new devices about every 30 seconds, so a brand-new device can be online briefly before it's blocked. Once it's found, it stays blocked until you assign it.

### A device keeps showing up as new

It's probably using a private Wi-Fi address that changes. Turn it off for your home Wi-Fi on that device, then assign it once more. See [private Wi-Fi addresses](Family-Things-and-devices#private-wi-fi-addresses).

### I forgot the admin password

It's printed in the log every time FamilyFi starts. In the FamilyFi folder, run:

```bash
docker compose logs app | grep -A1 "username: admin"
```

### An update didn't install

Open **Settings → Maintenance**. If the card says **needs the updater**, the `watchtower` container isn't running next to FamilyFi; run `docker compose up -d` in the FamilyFi folder, or [update by hand](Updates-and-backups#updating-by-hand). If FamilyFi doesn't start after an update, follow [when an update fails](https://github.com/nickberardi/familyfi/blob/main/docs/operations.md#when-an-update-fails); your gateway keeps your rules meanwhile.

### "Pair a device" or "Pair FamilyFi Me" is grayed out

FamilyFi has no address to pair over yet. Save an **In-home access** address in **Settings → Household** to pair on your home Wi-Fi, or choose one of the options under **Pair Device → Remote access** and wait until it says **On** (or **Published**, for an address you run). See [Phone and Watch app](Phone-and-Watch-app).

### The app can't reach home

Check that **Pair Device → Remote access** isn't **Off** or **Not connected**, and shows the address you expect. Each option's page has its own troubleshooting section.

If you use a **Quick tunnel**, its address changes whenever FamilyFi restarts or updates. The app finds the new one through FamilyFi's lookup service, as long as **Finding home** is on in **Settings → Household**. See [Quick tunnel](Remote-access-Quick-tunnel).

## FAQ

### Will FamilyFi change my own firewall rules?

No. FamilyFi only adds, changes and removes the policies it created itself, and it tracks them by ID, never by name. Your own policies are never modified, disabled, deleted or reordered. The one exception is a leftover FamilyFi policy that Checkup finds, and only when you tick it and confirm.

### What happens if FamilyFi is off?

Your gateway keeps enforcing the last rules it was given, and schedules keep starting and ending on time because they're stored on the gateway. What waits for FamilyFi to come back: a timed block, unblock or pause ending, and quarantining newly arrived devices.

### Does my data leave the house?

Only what you turn on. FamilyFi talks to your UniFi console on your network, and checks GitHub for new versions. If you use [category reports](Category-reports), it looks up test websites through the DNS you chose. If you turn on remote access, your phone connects to your own FamilyFi through the route you chose, and FamilyFi's lookup service keeps a copy of that route's address, signed by your FamilyFi, so your devices can find home if it changes. Addresses on your home network and Cloudflare Access tokens never leave home. You can turn this off under **Finding home** in **Settings → Household**. If you turn on alerts, each one goes through FamilyFi's push relay to Apple or Google, locked so only your device can read it. An [AI assistant](AI-assistants) you connect reads what its access allows. Nothing else about your household is sent anywhere.

### Can I manage more than one household or site?

Each FamilyFi install serves one household and one UniFi site. For another household, run another install.

### Can the rest of the family sign in?

No. Only administrators use FamilyFi. Everyone else can have [FamilyFi Me](FamilyFi-Me) on their iPhone or iPad: it shows them their own rules and lets them ask you for more time, and it changes nothing.

### Does blocking someone stop their mobile data?

Not by itself. FamilyFi controls your home network, so a phone on mobile data or someone else's Wi-Fi isn't affected. The exception is an iPhone or iPad with [FamilyFi Me](FamilyFi-Me) and Screen Time on: during a pause or an internet rule's times, its apps are blocked wherever it is.

### Is it open source?

No. FamilyFi is **source-available** under the Business Source License 1.1. You can read and change the code and run it for your own household for free. Offering it to other households, hosting it, or selling it needs a commercial license. Each version becomes GPL v3 or later four years after it's released. See [licensing](https://github.com/nickberardi/familyfi/blob/main/docs/licensing.md).

### Something else?

Open a [GitHub issue](https://github.com/nickberardi/familyfi/issues). Please remove passwords, API keys and IP addresses from anything you paste.

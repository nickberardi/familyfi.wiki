# First-time setup

The first time you open FamilyFi, it takes you through five short steps, then shows a summary. You can change everything you choose here later, in **Settings** and **Rules**.

> Until you connect a gateway, anyone on your home network who opens FamilyFi sees setup and the admin password, so finish it soon after installing.

## 1. Save the admin password

Setup shows the password for the built-in **admin** account. Copy it into your password manager, tick **I’ve saved this password**, and select **Continue**; FamilyFi signs you in with it.

## 2. Connect your gateway

FamilyFi needs an API key from UniFi to add and remove its own rules.

1. In **UniFi Network**, open **Settings → Control Plane → Integrations** and create an API key.
2. In FamilyFi, enter your gateway's address in **Gateway host** (for example `192.168.1.1`) and paste the key into **API key**.
3. Select **Test connection**.

FamilyFi shows **Connected to UniFi Network** with its version and site when it works. If your console manages more than one site, FamilyFi lists them under **Site**; choose the one your home uses and it tests again. If the test fails, the message says what to fix; [The gateway connection test fails](Troubleshooting-and-FAQ#the-gateway-connection-test-fails) has more help. It accepts your console's self-signed certificate. The key is stored encrypted, and FamilyFi never creates or changes keys in UniFi.

Moving from another FamilyFi install? Open **Restore from an export** on this step instead (see [Updates and backups](Updates-and-backups)).

## 3. Pick networks to watch

Choose the networks (VLANs) your family's devices use, such as your main network and one for the people in your family. Rules and schedules apply to devices on these networks, and new devices that join them show as **Unassigned** on **Devices** until you assign them. Everything else, like a separate network for servers or cameras, is left alone.

## 4. Add your household

Type each person's name, select **Add**, and choose **Adult**, **Teen** or **Child**. People set as **Teen** or **Child** get rules. They never sign in. You can give an adult their own login and make them an administrator later in **Settings**. Only administrators use FamilyFi. Things like the TV or game consoles come later, on the **Things** page.

## 5. Suggested schedules

FamilyFi suggests rules for people set as **Teen** or **Child**, such as bedtime and school nights. Turn on the ones that fit. You can change the times later on **Rules**. If you added nobody as **Teen** or **Child**, there's nothing to turn on here.

## Household ready

A summary shows your gateway, how many networks FamilyFi watches, your household and the schedules you turned on. Select **Open FamilyFi** to go to **Setup**, which lists what's left.

## Setup

FamilyFi opens on **Setup** until the household is fully set up. It sits above **Family**, in the sidebar on the web and as the first tab in the app, and lists each step that's left with a button that takes you there:

1. **Use your gateway's time zone**, when FamilyFi's doesn't match your UniFi console's, so a 9 PM bedtime starts at 9 PM.
2. **Put devices in groups.** Put each phone, tablet and computer in the right group. See [Family, Things and devices](Family-Things-and-devices).
3. **Turn off private Wi-Fi addresses** on your family's phones, tablets and watches, so they keep their rules. See [private Wi-Fi addresses](Family-Things-and-devices#private-wi-fi-addresses).
4. **Turn on recommended protection** in [Checkup](Checkup) once your devices are assigned.
5. **Add your own login** on **Settings → Household**, so you sign in as yourself instead of with the recovery admin.
6. **Pair the FamilyFi app** on your phone, tablet or Mac. See [Phone and Watch app](Phone-and-Watch-app).

A step ticks itself off once it's done and stays done. You can skip the last four. When every step is done or skipped, Setup goes away and FamilyFi opens on **Family**. If a later update adds a step, Setup comes back with just that step.

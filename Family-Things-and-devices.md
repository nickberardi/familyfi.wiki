# Family, Things and devices

FamilyFi organises your network the way your house thinks about it: **people** and **things**, each with their own devices.

## Family

Each person in the household gets a card on the **Family** page. The badge beside their name says whether they're **Online** or **Blocked** right now. Under it, a line says what's happening (for example *No TikTok blocked*, or *Until 4:16 PM by Nick* when someone blocked them), how many devices they have, and their next no-internet time. The row of icons shows how each kind of content (Internet, Video, Social, Gaming and more) is set for them.

![The Family page](images/family.png)

Select a card to open it. An open card shows today's schedule as a timeline, the categories that apply, and a **Block** or **Unblock** button. **Details** opens the person's own page, with their devices and every rule that applies to them. See [Rules, schedules, pause and allow](Rules-schedules-pause-and-allow) for what the buttons do.

![An open card](images/family-open-card.png)

![A person's page](images/group-detail.png)

**New person** adds someone. On a person's page, **Edit** changes their name and whether they're an adult, teen or child.

**Edit** also has **Block button default**: the rule that **Unblock** on the card lifts, and **Block** puts back, for that person. Leave it on **All internet** for the usual block. Pick a rule, such as *Gaming*, when that's what you usually switch on and off for them; when that rule isn't blocking, **Block** still blocks all internet. Things have the same setting.

A family member's page also has a **FamilyFi Me** card: their phones with [FamilyFi Me](FamilyFi-Me), when each last checked in and whether Screen Time is on, and **Pair FamilyFi Me** to add one.

Adults who should manage FamilyFi can get their own login on **Settings → Household** and be made administrators. Teens and children never sign in, and neither do adults without administrator access.

## Things

**Things** are groups of devices that aren't a person: the living-room TV, the family computers, the game consoles, smart-home gear. They take the same rules as people, so the TV can have a "no video after 9 PM" rule and nothing else. **New group** on the Things page adds one.

Turn on **Kids can ask** in a Thing's **Edit** sheet to share it with your children: everyone with [FamilyFi Me](FamilyFi-Me) can see whether it's blocked and ask you for more time on it, or to unblock it.

![The Things page](images/things.png)

## Devices

The **Devices** page lists every device FamilyFi has found on the networks you chose in setup, with its address, hardware (MAC) address and where it's connected. Pick a group in **Belongs to** to assign a device; each device belongs to exactly one group. **Everything**, **Assigned** and **Unassigned** narrow the list, and the search box finds a device by name, IP or MAC address. You can also assign devices from a person's or group's own page, with **Assign devices**.

Assignment follows the device's hardware address, so it sticks while the device is offline. The **×** at the end of a row makes FamilyFi forget a device, for example one you no longer own.

![The Devices page](images/devices.png)

### Private Wi-Fi addresses

Phones, tablets and watches can use a **private Wi-Fi address** that changes from time to time. When it changes, FamilyFi sees a new, unassigned device, and the old one's rules no longer apply to it. FamilyFi marks these devices **Private**, and Devices and [Checkup](Checkup) both point them out.

For each device you manage, turn the private address off for your home Wi-Fi:

- **iPhone and iPad:** Settings → Wi-Fi → (i) next to your network → Private Wi-Fi Address → **Off**.
- **Android:** Settings → Wi-Fi → your network → Privacy → **Use device MAC**.

Then assign the device again if it showed up as new.

## Unassigned devices and quarantine

A device that joins one of your networks shows up under **Unassigned** until you put it in a group, and the red count next to **Devices** in the menu tells you how many are waiting. Until then, no person's or group's rules apply to it.

**Quarantine unassigned devices**, at the top of **Devices**, keeps those new arrivals off the internet until you assign them. That catches a new tablet, or a friend's phone that would otherwise get around the rules. A new install starts with quarantine **off**, so nobody loses internet while you're setting up; turn it on once your own devices are in groups.

Good to know:

- FamilyFi looks for new devices about every 30 seconds, so a brand-new device can have internet briefly before it's quarantined.
- Quarantine is also a built-in rule on **Rules**, and part of the recommended protection on [Checkup](Checkup). You can pause it there, for example while guests are over, but you can't edit or delete it.
- Devices on networks you didn't pick in setup are never quarantined or shown. You can change the networks on **Settings → Gateway**.

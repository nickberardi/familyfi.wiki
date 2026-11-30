# Rules, schedules, block and unblock

Rules decide what's blocked, for whom and when. **Block** and **Unblock** change that for one person or group right now.

## Rules

A **rule** says what to block, for whom, and when. Open **Rules** to see them all. The buttons along the top show only the rules for one person or group.

![The Rules page](images/rules.png)

Each card shows the rule's times on a 24-hour bar, who it applies to, and a switch that reads **On** or **Off**. **Edit** opens the rule, and **New rule** adds one.

![A new rule](images/rule-editor.png)

**What it blocks**

- **All internet**: for bedtime, homework, or school nights.
- **Categories**: Video, Social, Gaming, Messaging and others, so homework time can block YouTube and TikTok but leave the school portal open.
- **Apps**: specific apps, such as Roblox or TikTok.
- **Websites**: specific domains, such as `tiktok.com`. Subdomains are included.

A saved rule keeps what it blocks. To block something else, make a new rule.

**When**

- **Always**, or
- **Scheduled**, in one or more **windows**, such as *Homework, 3:30–5:30 PM, Monday to Friday* or *Bedtime, 10:30 PM–7 AM, Sunday to Thursday*. A window can cross midnight. Where two windows overlap, both block, and access comes back when the later one ends.

**Applies to**: one or more people or Things groups. Category, app and website rules can also cover **whole networks**. All internet can't, since that would take every device on the network offline.

Each window becomes one policy on your UniFi gateway with the schedule built in, so **the gateway starts and ends it on time even if FamilyFi is offline**. Under **Name on the gateway**, you can see and change what the policy is called in UniFi. It always starts with *FamilyFi*, so you can tell FamilyFi's policies from your own.

> **Website rules** work by watching the names devices look up (DNS). A device that uses its own DNS server, encrypted DNS, iCloud Private Relay or a VPN can get around them. Turn on [Lock DNS](#lock-dns) for that person to close most of those gaps. **Category and app rules** use your gateway's own app identification, so they work whichever DNS a device uses.

You can also add a schedule from a person's page: **Add a schedule** under **Today's schedule** starts a new rule for them.

## Block a person or group now

**Block** on an open card, or at the top of a person's or group's page, cuts off all their devices right now:

- **For 30 minutes** or **For an hour**
- **For…** a length you choose, or **Until…** a time you choose
- **Until** their next no-internet window ends, when one is coming up
- **Until I unblock**

![Block all internet](images/block-sheet.png)

Category, app and website rules stay as they are, and mobile data on a phone isn't affected, except on an iPhone or iPad with [FamilyFi Me](FamilyFi-Me) and Screen Time on, whose apps are blocked wherever it is. Blocking works whether or not the person has an internet rule.

If you picked a rule as the person's **Block button default** (in **Edit**), **Unblock** on their card lifts that rule, with the same timers, and **Block** puts it back. When that rule isn't blocking, **Block** still blocks all internet. See [Family, Things and devices](Family-Things-and-devices#family).

The card then says **Blocked**, who blocked them and until when. **Unblock** ends it early, and **More time** makes it longer.

## Unblock a person or group

When a rule is blocking someone right now, for example during homework time, their card shows **Unblock**. It lifts the rules that block them now, **for that person only**; everyone else keeps the rule.

- The first choice lifts just the rules blocking them now, until those rules would end (for example **Until 5:30 PM**), or **Until I resume** for a rule with no end.
- **For…** and **Until…** lift every rule that person has for the time you choose, except a rule that always blocks a category, app or website.

When only your own block is stopping them, **Unblock** ends it at once.

### When someone asks

Someone with [FamilyFi Me](FamilyFi-Me) can ask for more time during a rule, or to be unpaused. Their card shows the ask, and you answer it there: the time they asked for, **For…** or **Until…** a time of your own, or **Not now**. Saying yes does what **Unblock** does, for what they asked about.

![Unblock](images/unblock-sheet.png)

The card turns green and says who unblocked them and until when. **Resume** ends the unblock early, and **More time** makes it longer.

On a person's page, **Pause** next to their internet rules pauses just those rules for that person, and **Resume** brings them back.

## Pause a rule for everyone

**Pause for everyone** on a rule card stops it blocking anyone for a while, for example turning off *Bedtime* for a sleepover. The card says **Paused**, until when and by whom. **Resume** ends it early, and **More time** makes it longer. To turn a rule off for good, switch it **Off**.

Blocks, unblocks and pauses always end at the time you chose. They don't wait for a window edge.

## Built-in rules

Three rules are built in and marked **Built-in**. They can't be deleted, and they're all off on a new install. [Checkup](Checkup) lists them as recommended protection, with **Turn on all recommended**.

### Quarantine

Keeps new, unassigned devices off the internet until you put them in a group. Its switch reads **Enforced** when it's on. See [unassigned devices and quarantine](Family-Things-and-devices#unassigned-devices-and-quarantine). You can pause it, but not edit it.

### Lock DNS

Stops the devices it applies to from using other DNS servers to get around website rules: plain DNS and DNS over TLS to anything but your gateway, and well-known encrypted DNS services such as Cloudflare, Google, Quad9, OpenDNS, NextDNS and AdGuard. Websites and apps keep working, and your own DNS (a Pi-hole or AdGuard Home on your network, the DNS servers your networks hand out, or a resolver you set in FamilyFi) is always left open. The page lists what it leaves open under **Left open**.

![Lock DNS](images/lock-dns.png)

- A phone set to its own **private DNS** name loses internet until that setting goes back to **Automatic**.
- Smart TVs and streaming sticks often insist on Google's DNS and may stop working with it on, so think twice before applying it to Things.
- **Turn off iCloud Private Relay** (marked **Experimental**) makes iPhones it applies to say Private Relay is off for this Wi-Fi, so website rules work in Safari too.

When you first turn it on, it covers your family. Change that under **Applies to**, which can also cover whole networks.

### Block countries

Stops the devices it applies to from reaching servers in the countries you list. It starts with a recommended list, which **Reset to recommended** brings back. Your gateway matches each connection to the country its server is in, not where the company behind it is based, so big services served from nearby are not affected. Some games, apps and cameras use servers in China; if one stops working, take China off the list.

It applies to every group, Things included, unless you narrow it or pick whole networks.

## How it shows up on the gateway

FamilyFi only ever touches the firewall policies it created, and it keeps track of them by ID, not by name. Your own policies are never modified, disabled, deleted or reordered.

If someone changes or deletes one of FamilyFi's policies in UniFi by hand, FamilyFi puts it back on its next sync, about every 30 seconds, and [Checkup](Checkup) tells you what was changed. The menu's sync card says **Gateway in sync** when your gateway has every change.

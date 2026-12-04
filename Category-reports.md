# Category reports

Many households already filter at the DNS level, for example with a family DNS service or a Pi-hole. **Categories** shows how much of each kind of site that filter already blocks, so you can see where FamilyFi's own rules are still needed.

Category reports report what your DNS blocks. To block a category, make a [rule](Rules-schedules-pause-and-allow). The one thing on this page that changes your gateway is the **Block** column, below.

![The Categories page](images/categories.png)

## How it works

Each category (AI, Adult, Dating, Gambling, Gaming and more) is a list of test websites. FamilyFi looks each one up through your DNS and records whether it came back blocked:

| Result | Means |
| --- | --- |
| **Blocked upstream** | Your DNS blocked every test website in the category. |
| **Partially blocked** | It blocked some of them. |
| **Not blocked** | It blocked none of them. |
| **Not checked** | FamilyFi hasn't checked yet, or couldn't. It never means *not blocked*. |

The same results appear on each person's card and page, next to the categories FamilyFi's own rules cover.

## Choosing the DNS to check

By default, FamilyFi checks through the DNS servers your UniFi gateway hands out. If your filter is a DNS-over-HTTPS service, select **Add DoH override** under **DNS resolver** and paste its address, for example `https://dns.example.com/dns-query/profile`. **Remove** goes back to your gateway's DNS servers.

Checks run from the FamilyFi computer. A device on another network may get a different answer if that network hands out different DNS servers; open a category to see **Results by network**.

## When it checks

Under **Check schedule**, pick the days and the **Check time**. **Check all now** checks every category at once, and **Check now** on a category's page checks just that one. Turning checking **Off** clears earlier results; **Check now** still works.

## Block websites a category misses

Video, Social, Gaming, VPN and Messaging are categories a rule can block, so their websites have a **Block** column. Websites marked **Gateway** are already in your gateway's own category. For a website it misses, switch **Block** on, and every rule that blocks that category blocks the website too, at the same times and for the same devices. Video's peacocktv.com starts switched on.

You can **Add a domain** to one of these categories and switch it on the same way. FamilyFi says **Saved** and the rules pick it up at the next sync. On the gateway, each of those rules gets one more policy, named with " (websites)", while the category has a website switched on.

## Your own categories

**New category** adds a list of your own. Open any category to see its test websites, **Add a domain**, or **Remove** one. The built-in lists are kept up to date with each FamilyFi release.

# FamilyFi

FamilyFi gives your household internet controls on top of your UniFi gateway. Put each person's devices in a group, set rules such as **Bedtime** or **No social media during homework**, and block or unblock the internet for anyone from the web or the FamilyFi app on your phone, tablet, Mac and watch. With FamilyFi Me, the people in your family can ask you for more time from their own phone.

It runs on a small computer in your home (anything that runs Docker), talks to your UniFi console, and adds its own firewall policies. **The policies you made yourself are never changed, disabled, deleted or reordered.**

![FamilyFi on the web, iPhone and Apple Watch](images/familyfi-apps.png)

The [live demo](https://demo.getfamilyfi.com) runs a pretend household you can try before installing anything. It resets every night.

## Get started

1. [Install](Install): download one file, make one password, and start it with Docker.
2. [First-time setup](First-time-setup): connect your UniFi gateway, pick your networks, add your household.
3. [Family, Things and devices](Family-Things-and-devices): put each device in the right group.
4. [Rules, schedules, block and unblock](Rules-schedules-pause-and-allow): decide what's blocked, and when.
5. [Checkup](Checkup): turn on the recommended protection, and see anything on your network worth fixing.

## More

- [Phone and Watch app](Phone-and-Watch-app): pair your phone, tablet or Mac, choose how it reaches home when you're out, and turn on alerts and Siri.
  - [Quick tunnel](Remote-access-Quick-tunnel)
  - [Cloudflare (Automatic)](Remote-access-Cloudflare-Automatic)
  - [Cloudflare (Advanced)](Remote-access-Cloudflare-Tunnel)
  - [Tailscale](Remote-access-Tailscale)
  - [My domain: your own reverse proxy or VPN](Remote-access-home-network)
- [FamilyFi Me](FamilyFi-Me): the app for your family's iPhones and iPads: asking for more time, and Screen Time away from home.
- [Category reports](Category-reports): see what your DNS filter already blocks.
- [Updates and backups](Updates-and-backups)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)

## License

FamilyFi is free for your own household. It is **source-available** under the Business Source License 1.1, not open source: you can read and change the code and run it for one household network, but selling or hosting it for other households needs a commercial license. See [licensing](https://github.com/nickberardi/familyfi/blob/main/docs/licensing.md).

## Getting help

If something isn't working, open a [GitHub issue](https://github.com/nickberardi/familyfi/issues), or use **Report issue** at the bottom of FamilyFi's menu. Please remove passwords, API keys and IP addresses from anything you paste. Report security problems privately instead, through a [GitHub security advisory](https://github.com/nickberardi/familyfi/security/advisories/new) or by email to support@getfamilyfi.com with "Security" in the subject. The [security policy](https://github.com/nickberardi/familyfi/blob/main/SECURITY.md) has the details.

---

FamilyFi is an independent project and is not affiliated with, endorsed by, or sponsored by Ubiquiti, Inc. Ubiquiti and UniFi are trademarks of Ubiquiti, Inc.

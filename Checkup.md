# Checkup

**Checkup** is where FamilyFi tells you what's worth turning on, fixing or updating. The number next to **Checkup** in the menu counts the problems waiting for you.

![The Checkup page](images/checkup.png)

## Recommended protection

Three built-in rules most households should turn on once their devices are assigned. All three are off on a new install, so nobody loses internet while you set up.

| Protection | What it does |
| --- | --- |
| **Quarantine** | New devices stay offline until you assign them. |
| **Lock DNS** | Keeps the people it covers off other DNS servers, so they can't get around website rules. |
| **Block countries** | Stops devices reaching servers in the countries you list. |

**Turn on all recommended** switches on every one that's off, with its usual groups. **Edit** opens Lock DNS or Block countries to change who it covers. [Built-in rules](Rules-schedules-pause-and-allow#built-in-rules) explains each one in full.

## Things to look at

About once an hour, FamilyFi reads your UniFi settings and devices and lists anything that could get in the way of your rules. **Check now** looks again at once. Checkup changes nothing in UniFi, except removing a leftover FamilyFi policy when you ask it to.

Each item says what FamilyFi saw and why it matters. **How to fix** shows the steps, and some items link to the right page in FamilyFi or to UniFi's own guide. Items come in two kinds:

- **Problems** are worth fixing.
- **Notes** may be on purpose, such as a guest network FamilyFi doesn't manage. **This is intended** (or **Dismiss**) hides one; **Show again** brings it back.

What Checkup looks for:

- **An old FamilyFi policy is still on your gateway.** A policy with a FamilyFi name that none of your rules use, usually left over from an earlier install. Tick the ones to delete and select **Remove from gateway** (it shows how many), or **Keep it**. FamilyFi never removes one without you asking.
- **A rule was changed in UniFi.** Someone edited one of FamilyFi's policies in UniFi. FamilyFi changes it back on its own, and the item shows what was different. If changing it back fails, **Put it back** tries again.
- **Devices use a private Wi-Fi address.** They can come back as new, unassigned devices. See [private Wi-Fi addresses](Family-Things-and-devices#private-wi-fi-addresses).
- **A network uses its own DNS server.** Website rules might not work there. If that server is your Pi-hole or AdGuard Home, you can ignore this.
- **Networks FamilyFi doesn't manage.** Devices on them get no rules or quarantine. Guest and work networks are often left out on purpose. Change the list on **Settings → Gateway**.
- **Sonos, TVs and printers.** Wi-Fi settings that can break Sonos, wired and wireless speakers mixed together, and speakers, TVs or printers your phones can't find because they're on another network.
- **Smart-home Wi-Fi.** A Wi-Fi network with Things on it that many plugs, bulbs and cameras can't join.
- **A new FamilyFi release is ready.** **Update** opens **Settings → Maintenance**. See [Updates and backups](Updates-and-backups).
- **FamilyFi can't follow your update setting.** The `FAMILYFI_UPDATE_TAG` in your `.env` isn't one FamilyFi knows. See [choosing which releases you get](Updates-and-backups#choosing-which-releases-you-get).
- **Devices can't reach FamilyFi through In-home access.** Nothing answers on port 7003 on the computer FamilyFi runs on. See [port 7003 isn't open](#port-7003-isnt-open).

## Port 7003 isn't open

Port 7003 is FamilyFi's home port. Phones, tablets, TVs and FamilyFi Me reach FamilyFi through it on your home Wi-Fi. While your child is paused or an internet rule blocks them, FamilyFi Me can reach FamilyFi only through this port. If it's closed, your child sees "Can't reach FamilyFi right now" and can't ask you for more time. A TV with FamilyFi Me can't reach FamilyFi at all, and devices can't pair through In-home access.

It's usually closed because FamilyFi was installed before 2.2. Installing an update from FamilyFi swaps in the new version but keeps your old Docker setup, and only the newer `docker-compose.yml` opens port 7003.

To open it, add the home port to `docker-compose.yml` the way the current file has it, so it follows `FAMILYFI_HOME_PORT` like the other two ports:

1. On the computer FamilyFi runs on, open `docker-compose.yml` in the folder you installed FamilyFi in.
2. In the `app` service's `environment:`, under the `FAMILYFI_REMOTE_ACCESS_PORT` line, add this line, lined up with it:

   ```yaml
         FAMILYFI_HOME_PORT: ${FAMILYFI_HOME_PORT:-7003}
   ```

3. In the same service's `ports:`, add this line under the other two, lined up with them:

   ```yaml
         - "${FAMILYFI_HOME_PORT:-7003}:${FAMILYFI_HOME_PORT:-7003}"
   ```

   The `ports:` then look like this:

   ```yaml
       ports:
         - "${FAMILYFI_PORT:-7001}:7001"
         - "${FAMILYFI_REMOTE_ACCESS_PORT:-7002}:${FAMILYFI_REMOTE_ACCESS_PORT:-7002}"
         - "${FAMILYFI_HOME_PORT:-7003}:${FAMILYFI_HOME_PORT:-7003}"
   ```

   The port is 7003 unless you set another, such as `FAMILYFI_HOME_PORT=8003`, in the `.env` file next to `docker-compose.yml`. Both lines read it, so FamilyFi and Docker always agree on the port.

4. Save the file. In that folder, run:

   ```sh
   docker compose up -d
   ```

5. In FamilyFi, open **Checkup** and select **Check now**. The problem goes away once the port answers.

If you run FamilyFi some other way, such as a NAS app or Portainer, publish the home port (7003, or your `FAMILYFI_HOME_PORT`) to the same port the way you published 7001.

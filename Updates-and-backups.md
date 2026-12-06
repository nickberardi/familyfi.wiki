# Updates and backups

FamilyFi installs new versions on a schedule you choose and backs up its database before each one. You can also back up your household yourself.

## Updates

Updates live on **Settings → Maintenance**. The **Updates** card shows the version you're **Running** and the **Newest release**, with its release notes. When a newer one is out, [Checkup](Checkup) shows *FamilyFi … is ready* too. **Check now** looks for a newer release at once.

**Install** backs up the database, then replaces FamilyFi with the new version. FamilyFi is away for a minute or two, and the page reloads when it's back. If the backup fails, the update is skipped and FamilyFi keeps running the version it has. Your gateway keeps enforcing your rules the whole time.

**Automatic updates** installs new versions on the days and at the time you pick, in the household's time zone. It's on for a new install, Sunday at 12:00 AM.

You can skip versions: any version updates straight to the newest.

### Updating by hand

**Install** and automatic updates use the small `watchtower` container that the Compose file starts alongside FamilyFi. Without it, the card says **needs the updater**. To update by hand, run this in the FamilyFi folder:

```bash
docker compose pull app
docker compose up -d
```

FamilyFi updates its database on start, and your gateway keeps its policies in the meantime.

### Updating from 2.0

Everything you've set up comes across to 2.2: groups, rules, pauses, devices, logins, and every paired phone, Watch, FamilyFi Me phone and agent. Nobody needs to pair again.

- **Add port 7003.** Installing the update from FamilyFi keeps your old Compose file, which doesn't publish the new home port. Phones use it to pair at home and to find FamilyFi on your home Wi-Fi. Take the new `docker-compose.yml`, or add `FAMILYFI_HOME_PORT` to the app's `environment:` and its port to `ports:` as [port 7003 isn't open](Checkup#port-7003-isnt-open) shows, then run `docker compose up -d`. Until you do, FamilyFi Me can't reach FamilyFi while your child is blocked, so they can't ask you for more time. See [port 7003 isn't open](Checkup#port-7003-isnt-open).
- **A phone that can't reach home re-pairs once.** If a phone stopped reaching FamilyFi before the update, for example after a Quick tunnel's address changed, pair it again one time. From then on, phones find a new address on their own.
- **Setup shows once.** FamilyFi opens on a Setup page that lists what's left to set up. Skip any step you don't want and FamilyFi opens on **Family** again.
- **The lookup service is on.** **Settings → Household → Let devices find this home through FamilyFi's lookup service** lets phones find a new Remote access address without pairing again. Turn it off there if you'd rather not.
- **AI assistants can come in through Remote access.** **Remote access for AI assistants** on **Pair Agent** starts on **Same as devices**. An assistant still needs a Connect an agent code made at home. Turn it **Off** there if you won't use it.

### Choosing which releases you get

FamilyFi follows **latest** unless you say otherwise: releases that are ready for everyone. To choose, add `FAMILYFI_UPDATE_TAG` to the `.env` file next to `docker-compose.yml`, then run `docker compose up -d`:

| `FAMILYFI_UPDATE_TAG` | You get |
| --- | --- |
| `latest` (or no line at all) | Releases once they're ready for everyone. The right choice for most households. |
| `next` | Every release as soon as it's built, a little before everyone else. |
| A version line, such as `1.0` | Only fixes to that line (1.0.1, 1.0.2 and so on), never 1.1. |

If FamilyFi doesn't recognize the value, Checkup says *FamilyFi can't follow your update setting* until you fix it.

## Backups

FamilyFi keeps everything in Docker volumes on the FamilyFi computer: the database, and a file holding the keys that encrypt your UniFi API key. There are two kinds of backup.

### Export your household

The **Backup** card on **Settings → Maintenance** has **Export household**, which downloads one `.tar.gz` file with your groups, rules, devices, administrator logins and settings, and a copy of the database. It holds password hashes but no UniFi key or Cloudflare token, so keep it somewhere safe, and not only on the FamilyFi computer.

To restore, select **Choose a file** under the export, check what FamilyFi says it will do, and select **Replace the household**. On a new install, use **Restore from an export** on the gateway step of [first-time setup](First-time-setup).

After restoring on a new install:

- Paste your UniFi API key again if FamilyFi asks for it.
- Turn remote access back on. Quick tunnel and Cloudflare (Automatic) are never in an export, and a Cloudflare (Advanced) route with Access stays off until you paste its token again.
- Pair your phones, watches and agents again. An export carries no pairings.

An export from a newer FamilyFi can't be imported into an older one. Update first.

### Automatic backups before updates

Each update saves a full database backup first, inside FamilyFi's data volume, and keeps the newest three. These can restore everything, including paired phones and history, on the same install. The [operations reference](https://github.com/nickberardi/familyfi/blob/main/docs/operations.md#backup-and-restore) has the commands.

### Don't delete the volumes

`docker compose stop`, `docker compose down` and rebooting are all safe. **`docker compose down -v` deletes your household**, so don't use `-v` unless you mean to start over.

# Install

FamilyFi runs as a few Docker containers on a computer in your home: the app, its database, and a small updater that installs new versions when you ask, or on the schedule you choose.

## What you need

- **A UniFi console** running UniFi Network 10.4.57 or later, such as a Cloud Gateway, Dream Machine or Dream Router.
- **A computer on your home network that runs Docker**, and stays on: a mini PC, a NAS with Docker, a Raspberry Pi 4 or 5, or a home server. Intel/AMD and 64-bit ARM both work ([on a Raspberry Pi](#on-a-raspberry-pi), there are a few steps first). Don't install FamilyFi on the UniFi gateway itself.
- **About 10 minutes.**

## On a Raspberry Pi

Do these three things before you install FamilyFi.

1. **Use a 64-bit Raspberry Pi OS.** FamilyFi is built only for 64-bit computers, so it won't start on the 32-bit system. To check a Pi you already set up, run `dpkg --print-architecture`. It should say `arm64`.
2. **Install Docker.** Docker's own script installs Docker and Docker Compose. Then add yourself to the `docker` group, sign out and sign back in, so you can run `docker` without `sudo`:

   ```bash
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   sudo usermod -aG docker $USER
   ```

   Docker's full guide is [Install Docker Engine on Debian](https://docs.docker.com/engine/install/debian/), which is the one for 64-bit Raspberry Pi OS.
3. **Give the Pi a fixed address.** In UniFi Network, open the Pi in your list of client devices and turn on **Fixed IP Address** in its settings. This is also called a DHCP reservation. It keeps the address you open FamilyFi at, and the one your phones reach it at, the same after the Pi or the gateway restarts. If UniFi moves the setting, look for a fixed IP on the device's settings page.

## Install with Docker Compose

On that computer, run:

```bash
# Get FamilyFi
mkdir familyfi && cd familyfi
curl -fsSLO https://raw.githubusercontent.com/nickberardi/familyfi/main/docker/docker-compose.yml
echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env
docker compose up -d
# Open http://<your-host>:7001
```

The `echo` line makes a random password for FamilyFi's database and saves it in `.env`. You never need to type it, but keep the `.env` file.

Then open **http://&lt;your-host&gt;:7001** in a browser, using that computer's address, for example `http://192.168.1.20:7001`. FamilyFi opens [first-time setup](First-time-setup).

## Ports

| Port | What it is |
| --- | --- |
| **7001** | The FamilyFi website. Keep it on your home network; never forward it from your router. |
| **7002** | The remote access port, used only by the phone app when you set up remote access yourself. It answers nothing until you turn that on. See [Phone and Watch app](Phone-and-Watch-app). |
| **7003** | The home port. Phones and FamilyFi Me use it on your home Wi-Fi to pair and to reach FamilyFi, with no remote access needed. It answers nothing until **In-home access** has an address. Keep it at 7003. |

If 7001 is already taken, add `FAMILYFI_PORT=8080` (or any free port) to `.env` and run `docker compose up -d` again.

The Compose file also makes FamilyFi's database reachable from the FamilyFi computer itself, on port 5432. It is not reachable from the rest of your network. If that computer already runs PostgreSQL on 5432, add `POSTGRES_PORT=5433` (or any free port) to `.env`.

## Your admin password

FamilyFi makes a password for the built-in **admin** account the first time it starts, and setup shows it to you to copy. Save it in your password manager: it is the recovery account, and it always works even after you add personal accounts.

If you lose it, it's printed in the log every time FamilyFi starts:

```bash
docker compose logs app | grep -A1 "username: admin"
```

## Stopping and starting

```bash
docker compose stop      # stop FamilyFi
docker compose up -d     # start it again
```

Your household is kept in Docker volumes, so stopping, restarting or rebooting the computer loses nothing. While FamilyFi is stopped, your gateway keeps enforcing the last rules it was given, schedules included.

## Which releases you get

Out of the box FamilyFi follows **latest**, the releases that are ready for everyone. To try new releases as soon as they're built, or to stay on one version line, see [Updates and backups](Updates-and-backups#choosing-which-releases-you-get).

## Advanced

Running from source, using your own PostgreSQL server, or every setting FamilyFi reads: see the [setup reference](https://github.com/nickberardi/familyfi/blob/main/docs/setup.md).

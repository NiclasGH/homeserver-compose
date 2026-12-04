# Home Server Compose
This is my raspberry pi homeserver in a docker compose file.
The root compose contains all the applications that build the base.
Jellyfin and Seerr are defined in the included `compose-media.yml`.

## Getting Started
### Testing it out
If you just wanna test the basic functionality, I would remove traefik, pihole, acme.sh, rathole as these require the most setup. \
Then just uncomment the port mappings. By default, the containers are only available through traefik.

### Basic Setup
1. Prepare the [host media storage](#media-storage) before starting either Compose project.

2. Configure pihole, acme.sh and traefik to support your domain and the automatic ssl certificates. For this, just copy the .env.examples variables into a .env with identical name and fill the fields. The compose will pick these up. For additional config see below. \
For testing purposes, pihole, traefik and acme.sh can also all be removed, to just use the port mappings. \

3. Create the homepage .env \
Feel free to keep everything empty for now. The widgets will not work but the homepage will still be able to start.

4. Copy the rathole client.toml.example. You can confiugure this when setting up your VPN.

5. Link `.env.example` to `.env` in the repository root, then start the root docker compose:

   ```sh
   ln .env.example .env
   docker compose up -d
   ```

6. Configure your router to use your pihole as a dns server. \
To fully utilize Pihole as a network-wide ad-blocker, you need to configure it as your primary dns server from your network router. You also need to disable IPv6, as DHCPv6, as opposed to DHCPv4 is not a required protocol to implement. A lot of android phones *always* use the IPv6 DNS Server of Google. \
You should also configure a static ip in your local network. \
I also recommend adding a list like [Hagezi](https://github.com/hagezi/dns-blocklists#normal) to the blocklists.

### Media Storage
Create `/mnt/data/media-local` and mount the two NAS shares at `/mnt/data/media-nas-1-lg` and `/mnt/data/media-nas-2-sm` on the Docker host. If you use the ARR stack, also create `/mnt/data/downloads` (still `/downloads` in Sonarr, Radarr and SABnzbd). Ensure Jellyfin can read the media, Copyparty can read and write it, and Sonarr/Radarr can read and write it as UID/GID `1000:1000`.

**Verify both NAS shares are mounted before starting either Compose project.** An unmounted path can look like an empty local directory, leading to missing media or writes to the host disk instead of the NAS.

| Host path | Jellyfin (read-only) | Copyparty URL path | Sonarr/Radarr (read/write) |
| --- | --- | --- | --- |
| `/mnt/data/media-local` | `/media/media-local` | `/media/local` | `/data/media-local` |
| `/mnt/data/media-nas-1-lg` | `/media/media-nas-1-lg` | `/media/nas-lg` | `/data/media-nas-1-lg` |
| `/mnt/data/media-nas-2-sm` | `/media/media-nas-2-sm` | `/media/nas-sm` | `/data/media-nas-2-sm` |

Compose does not move media or update library paths. Once your files are in place, go to **Jellyfin → Dashboard → Libraries**, edit each affected library, and replace the old folders with the corresponding folders under the new Jellyfin paths above. Save and rescan the libraries.

### VPN
If you want to access your home server through a VPN you have 3 options:
1. Export the VPN (wireguard here) port through your router. This requires you to have a stable IP, which isn't often provided by ISP. You can use DynDNS to circumvent this.
2. Use a SaaS like Tailscale for a full service NAT Traversal VPN. Requires every device to have the dedicated tailscale app installed.
3. Use rathole for a NAT Traversal solution with the advantage of being able to use the native wireguard protocol everywhere.
I used 3 but if you throw out rathole, you can then just start replacing it with any of the other solutions.

*NAT Traversal using rathole*
For this you will need a VPS, VM or any comparable device outside of your home network thats publically reachable. I currently use a Hetzner Cloud VPS for 2$ a month, tho you can probably also find free tiers somewhere. \
It has basically 0 performance requirements, so just use the cheapest one you can find.

1. Create and run a compose file to run rathole on the server with a server config.
2. Take the ip address of the server and put it into the local rathole and put it into the client.toml.
For token/secret generation you can find examples in their [docs](https://github.com/rathole-org/rathole/blob/main/docs/transport.md)
3. Install wireguard locally and configure it. In the wireguard directory, you can find an example configuration, tho this is really just plain wireguard.

### SSL Automation
I bought the domain at cloudflare. If you dont, check [acme.sh](https://github.com/acmesh-official/acme.sh/tree/master/dnsapi) to see the required environment variables and entrypoint configs for your registrar.
1. Point cloudflare domain record to your VPS IP (or home network if you just expose the port).
2. Configure the traefik tls names and acme.sh secrets

### ARR-Stack
A popular stack to automate show and movie downloads. Requires a Usenet Server and Indexer Account. Otherwise you could also replace shadnzbd with qbittorrent and then utilize torrents.
The stack unfortunately doesn't have a lot of file configurations and thus needs a bit of manual setup to get going, which is mostly logging into services and passing some API Keys around.
The [directory](arr-stack/SETUP.md) has a more thorough guide on what to configure

### Backups (If using AWS)
I use AWS S3 without backing up any movies or shows. This backup costs roughly 3-10cts/month
1. Create the backup bucket using [these](backups/terraform/README.md) terraform files
2. Configure your secrets in the backups.env file
3. Create a cronjob like `0 0 * * * python3 /home/user/server/backups/backup.py` (midnight every day), which automatically backups relevant docker volumes to AWS. No root needed

## Application stacks
### Web/Domain
- Traefik: Acts as a docker-first reverse proxy. Can be configured using docker labels
- acme.sh: Uses the DNS Challenge to automate domain certificates. Right now I use cloudflare as my domain registrar
- pihole: DNS Server and ad-blocker. I utilize this for simplifying my vpn setup

### Media
- Jellyfin: Open Source Media Server
- Seerr: Used to request shows. Very useful when multiple people use the media server but only a few actually manage it.
- Copyparty: Web file browser with public read access to the three media locations under `/media`, plus separate uploads, documents and downloads volumes.

#### (Optional) ARR-Stack
- Sonarr: Automates tv show downloads
- Radarr: Automates movie downloads
- Prowlarr: Configures indexers for sonarr and radarr
- shadnzbd: Takes NZB files from Sonarr and Radarr, downloads them and offers them back
- gluetun: Failsafe VPN that connects to a VPN using my surfshark account. Blocks all outgoing network traffic, if the vpn is not available.

### VPN
- rathole: NAT Traversal service, that connects to a VPS where a rathole server is provided. The rathole server opens the wireguard port. This way clients from outside the private network can connect to the home server via wireguard, without having to publish the homenetwork ip or having to deal with dyndns. Could be replaced with tailscale

### Backups
Uses the docker-volume-backup image and an AWS S3 storage for simplicity. In a python script I have defined in a map which container and which corresponding volume I wanna backup. I then synchronously stop the container, backup the volume and then start the container again. By defaults it prunes 30 day old backups \

Current limitations:
- Jellyfin currently doesnt support pruning of old backups
- Jellyfin currently doesnt support automatic creation of backups \
-> I run a small script that triggers the API that creates a backup, and then prunes, around an hour before the normal backup. This is suboptimal but *alright* for now. The script can be found in the backup directory

## Updating
### Images
Image versions are configured in the root `.env`, not in `compose.yml`. For the optional ARR stack, use `arr-stack/.env` (see [setup](arr-stack/SETUP.md)). These files are ignored by Git; the tracked `.env.example` files contain the current versions.

Missing or empty version variables cause Compose to fail with a configuration error. Link the `.env.example` and `.env` to keep them in sync when changing the versions.

The container WUD can inform on new versions

### OS
Using `sudo dpkg-reconfigure unattended-upgrades` you can automatically update stable packages on debian based operating systems


## Bin directory
I have some minor binaries that I use regularly that I add into the path. The save-shows one is actually the only form of show backups that I have, where I just create a text file with shows and movies that are currently on the server

## Troubleshooting
### Modules
The default settings from homepage and pihole assumes, that you activate all modules. If you dont and something doesnt work, check the configuration of those!

![architecture](.github/readme/arch.png)

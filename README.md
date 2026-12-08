# Northern Creative Unraid templates

Unraid templates for apps made by [Northern Creative](https://www.northerncreative.io/). Community Applications reads
them from here.

## Apps

- [GOG Vault](#gog-vault): keeps a copy of your GOG library on your server.

## GOG Vault

GOG Vault lists every game your GOG account owns as a poster grid, and downloads the ones you pick (or the whole
library) into a folder on your server, as plain files. Downloads resume after interruptions, are checked against GOG's
checksums, and new game versions can replace old ones. It's a free, unofficial fan project, not affiliated with GOG.

**Keep it on your network.** GOG Vault has no login of its own: anyone who can open it can use it, and it stays
connected to your GOG account. To reach it from outside, use a VPN, or put your own authentication (Authelia,
Authentik, Cloudflare Access) in front of your reverse proxy and add the proxy's host name to Allowed hosts.

### On Unraid

Search for **GOG Vault** in Community Applications and install it, or open
[its Community Applications page](https://ca.unraid.net/apps/gog-vault-13zrvr81ytzrg0). The template asks for two folders:

- **Vault**: where your games go, one folder per game. The default is `/mnt/user/data/media/games/gog`.
- **App data**: the database, this install's encryption key and cached artwork. Back it up.

Then open the Web UI and connect your GOG account.

### Anywhere else with Docker

GOG Vault runs on any Linux server or NAS with Docker. Create the two folders first and give them to the user the app
runs as (`PUID` and `PGID`, never 0):

```sh
mkdir -p /srv/gog-vault /srv/games/gog
chown 1000:1000 /srv/gog-vault /srv/games/gog
```

Then start it:

```sh
docker run -d --name gog-vault --restart unless-stopped \
  -p 8080:8080 \
  -e PUID=1000 -e PGID=1000 \
  -v /srv/gog-vault:/data \
  -v /srv/games/gog:/vault \
  ghcr.io/northern-creative-inc/gog-vault:latest
```

Or with Docker Compose (this also works as a Portainer stack):

```yaml
services:
  gog-vault:
    image: ghcr.io/northern-creative-inc/gog-vault:latest
    container_name: gog-vault
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      PUID: "1000"
      PGID: "1000"
    volumes:
      - /srv/gog-vault:/data
      - /srv/games/gog:/vault
```

Open `http://<your server>:8080` and connect your GOG account.

### Support

Found a problem, or have a question or an idea? Email support@northerncreative.io, or open an issue here.

## License

The templates and notes in this repository are MIT licensed (see [LICENSE](LICENSE)). The apps themselves have
their own licenses: GOG Vault is free to use but not open source, and its license is shown in the app under Terms.

The icons and screenshots aren't covered by the MIT license: the GOG Vault icon belongs to Northern Creative, and the
game artwork in the screenshots belongs to its publishers.

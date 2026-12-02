# Open Source Alternative to TeamViewer

## Requirements

- git
- docker
- docker-compose
- small vps
- external ip address
- domain name pointing to the server
- Traefik with an external Docker network, an HTTPS entry point on TCP 443, and a certificate resolver for the address book
- access to your router and firewall

## Setting-up

- Clone repository

  ```bash
  cd ~
  git clone https://github.com/anklav24/rustdesk-self-hosted.git
  cd rustdesk-self-hosted
  ```

- Edit `.env`

  ```bash
  cp .env.example .env
  vim .env
  ```

- Set the domain, published ports and Traefik settings in `.env`. For a new installation, start the RustDesk servers and copy the generated public key into `RUSTDESK_PUBLIC_KEY` in `.env`.

  ```bash
  docker-compose up -d hbbs hbbr
  cat data/id_ed25519.pub
  ```

- For signed-in desktop connections with the address book on x86-64 Linux, build the compatible ID server and set `RUSTDESK_HBBS_IMAGE=example/rustdesk-hbbs:1.1.16-securetcp` in `.env`. An empty value selects the standard server. The relay uses `RUSTDESK_SERVER_IMAGE`.

  ```bash
  docker build -t example/rustdesk-hbbs:1.1.16-securetcp - < Dockerfile.hbbs
  ```

- Start servers

  ```bash
  docker-compose up -d
  docker-compose logs -f
  ```

- Open ports on your router and forward to server with rustdesk
  - TCP: 21115, 21116, 21117, 21118, 21119
  - UDP: 21116

- Set-up user apps
  - Get the key on the server

  ```bash
  cat data/*.pub
  ```

  - Id server: YOUR_DOMAIN_NAME
  - Key: the public key from `data/id_ed25519.pub`
  - API server: `https://<YOUR_DOMAIN_NAME>`
  - Address book administration: `https://<YOUR_DOMAIN_NAME>/_admin/`

# Update

```Bash
docker-compose pull
docker-compose up -d --remove-orphans
docker image prune

# OR

docker compose up -d --pull always && docker system prune --all --volumes
```

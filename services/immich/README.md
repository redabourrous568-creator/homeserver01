# Immich

Self-hosted photo and video backup running in Docker on port `2283` with storage on `/mnt/ssd/immich-library` and background job concurrency capped at `1` for a 4 GB RAM laptop.

## Setup Log

After setting up Navidrome, I added Immich on `homeserver01` to back up photos and videos locally without relying on paid cloud storage or offloading work to my main PC.

I created `~/immich-app` for the compose stack and `/mnt/ssd/immich-library` on the 500 GB SSD for stored media. Because `homeserver01` has 4 GB of RAM, I kept `immich-machine-learning` disabled and limited background job concurrency to `1` so indexing and uploads stay stable without starving the system. After verifying the configuration and starting the stack with Docker Compose, I opened `http://<server-ip>:2283` (or `http://<tailscale-ip>:2283` over Tailscale) to complete initial setup and connect my devices.

## Commands (In Order)

```bash
# 1. Create the isolated Immich app folder and SSD library directory
mkdir -p ~/immich-app /mnt/ssd/immich-library

# 2. Enter the Immich project directory
cd ~/immich-app

# 3. Download the official compose and example environment files
wget -O docker-compose.yml [https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml](https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml)
wget -O .env [https://github.com/immich-app/immich/releases/latest/download/example.env](https://github.com/immich-app/immich/releases/latest/download/example.env)

# 4. Edit .env to set UPLOAD_LOCATION=/mnt/ssd/immich-library, DB_PASSWORD, and TZ
nano .env

# 5. Edit docker-compose.yml to disable immich-machine-learning for 4 GB RAM
nano docker-compose.yml

# 6. Validate the resolved Compose configuration
docker compose config

# 7. Start Immich in the background and verify container status and logs
docker compose up -d
docker compose ps
docker logs --tail 30 immich_server

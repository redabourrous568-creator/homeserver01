# Navidrome

Self-hosted music streaming server running in Docker on port `4533` with a read-only music library mount.

## Setup Log

For my first service, I wanted a self-hosted music player like Spotify so I could stop paying a monthly subscription. That service is Navidrome, and getting it running took almost no time, though transferring my music library and setting up folder structure and metadata tags took a bit longer.

I started by creating `~/navidrome-app/data` and `/mnt/ssd/music` on the laptop, checking ownership so Docker could read the library cleanly, and moving into `~/navidrome-app` so the music stack stays completely isolated from future services. Inside that directory, I created a `docker-compose.yml` file with `nano` using the `deluan/navidrome:latest` image mapped to port `4533`, pointing `ND_DATAFOLDER` to `./data` and `ND_MUSICFOLDER` to `/music` mounted read-only (`:ro`) so the container can never accidentally modify or delete my audio files. After verifying the YAML with `docker compose config`, I launched the container in detached mode with `docker compose up -d`, verified that it was running with `docker compose ps`, and checked `docker logs --tail 20 navidrome` to make sure startup was clean. Once it was up, I opened port `4533` in my browser (`<server-ip>:4533` on LAN, or `<tailscale-ip>:4533` over Tailscale), created my admin account, let the initial library scan finish, and connected my music clients.

## Commands (In Order)

```bash
# 1. Create the isolated app folder, data directory, and SSD music directory
mkdir -p ~/navidrome-app/data /mnt/ssd/music

# 2. Ensure the music directory is readable and owned by your user
sudo chown -R $USER:$USER /mnt/ssd/music

# 3. Enter the Navidrome project directory
cd ~/navidrome-app

# 4. Create and edit the Docker Compose file
nano docker-compose.yml

# 5. Validate the YAML syntax and resolved configuration
docker compose config

# 6. Pull the image and start Navidrome in the background
docker compose up -d

# 7. Verify the container status and check startup logs
docker compose ps
docker logs --tail 20 navidrome

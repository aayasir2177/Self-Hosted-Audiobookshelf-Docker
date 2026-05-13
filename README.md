# Audiobookshelf Docker Setup
Self-hosted audiobook and podcast server using Docker.

## Features
- Audiobook streaming
- Metadata scraping
- Web-based interface
- Persistent storage

## Installing Docker
```
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | sudo bash
sudo usermod -aG docker yasir
```

## Creating Required Folders
```
mkdir audiobookshelf
cd audiobookshelf
mkdir audiobooks podcasts config metadata
```

## Docker Compose File
```
sudo vim compose.yaml
```
<img width="909" height="582" alt="4" src="https://github.com/user-attachments/assets/fe1d5492-ad9b-4858-8f4e-10484df33f4b" />

## Starting Container
```
docker compose up -d
```

## Checking running containers:
```
docker ps
```
<img width="1892" height="179" alt="5" src="https://github.com/user-attachments/assets/a60f2265-e623-44f4-b3d2-aed2be90ffad" />

## Web Interface
<img width="1920" height="868" alt="1" src="https://github.com/user-attachments/assets/fcdd7ea3-da26-4fe5-897f-fced4049cc34" />
<img width="1920" height="868" alt="2" src="https://github.com/user-attachments/assets/3c3adb91-b7b5-4d32-b03e-2b05bb6b6bf4" />


## Directory Structure
<img width="1017" height="249" alt="3" src="https://github.com/user-attachments/assets/6933728b-7277-4091-853f-e71168ab69b7" />

# akash-backup-solution
Backup solution for Akash Network

This project shows a simple way to backup files from Akash to persistent storage.

## Features
- Back up files from `/app/data` to `/app/backup`
- Uses persistent storage in Akash
- Easy to connect to cloud storage later

## Usage
1. Clone this repo
2. Modify `backup.py` if needed
3. Deploy using `deploy.yaml` on Akash
4. Backup folder will be created automatically

## Requirements
- Akash CLI
- Docker image: `python:3.11-slim`

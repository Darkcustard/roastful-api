# roastful-api
A coffee bean roast logging webapp and API

## Navigation

| Link |
| --- |
| [Stack](#stack) |
| [Features](#features) |
| [Requirements](#requirements) |
| [Installation](#installation) |
| [Usage](#usage) |

## Stack

| Technology | Description |
| --- | --- |
| React | Frontend UI library |
| NextJS | Frontend framework |
| Postgres + Prisma | Database and schema |
| ExpressJS | Simple backend framework |
| Docker | Containerization and portability | 


## Features

- Log a roast: date, bean and origin, weight in and weight out (work out the weight loss %), total time, first crack time and end temperature
- Add the temperature curve, either typed in or uploaded as a CSV, and show it as a chart
- Add tasting notes and a score a few days late

## Requirements 

- Node & npm
- Docker & Docker compose (Sometimes a separate package)

## Installation

1. Clone repository
```bash
# SSH
git clone git@github.com:Darkcustard/roastful-api.git

# HTTPS
git clone https://github.com/Darkcustard/roastful-api.git

cd roastful-api
```

2. Setup environemnt variables
```bash
# Make sure to change defaults as they are publically available on github
cp .env-example .env
```

3. Build docker images
```bash 
# First time setup will take longer but docker cache speeds up subsequent builds
sudo docker compose build 
```


## Usage 

This setup uses 3 docker containers: *frontend*, *backend* and *database*.
Both *frontend* and *backend* mount `frontend/app` and `backend/app` within their respective containers to have changes instantly reflect on the UI/backend without needing to rebuild the images each time.

If other files that aren't source code are added/change then restart the docker containers to have changes reflect. Due to how docker caches steps in Dockerfiles, this shouldn't take long at all. *Note: if this proves to be cumbersome while developing a better solution will be found.*

### Running codebase with docker

- Start docker containers 
```bash 
sudo docker compose up -d --build
```

- Stop docker containers 
```bash 
# Add -v flag to remove local volumes and get a clean db 
sudo docker compose down
```

- Check docker container status
```bash 
# Shows each running container and it's status 
sudo docker compose ps

# If you notice a container missing, it's probably encountered an error.
# You can inspect the logs with the following:
sudo docker compose logs <frontend|backend|database>
```


### Running codebase without docker 

Currently, the repository doesn't have a proper mono-repo structure with shared dependencies and a parent package.json in the root directory. Most commands must therefore be run from within their corrisponding directory. 

To run commands pertaining to the backend ```cd backend``` first.
To run commands pertaining to the frontend ```cd frontend``` first.

| Action | Command |
| --- | --- |
| Run backend | ```npm run dev``` |
| Run frontend | ```npm run dev``` |
| Install dependencies | ```npm ci``` | 

### Utility and maintenance

| Action | Command |
| --- | --- |
| Open shell in container | ```sudo docker compose exec <backend/frontend> bash``` |


# Campus Task Tracker

Campus Task Tracker is a small web app for organizing coursework. Add tasks,
mark them complete, reopen them, or delete them. SQLite stores task state.

## Tech stack

- Python 3.13 with Flask and Waitress
- SQLite for persistence
- Docker and Docker Compose
- GitHub Actions for container build and smoke testing

## Run with Docker Compose

Requirements are Docker Engine with Compose v2, or Docker Desktop. Run the
commands below from the cloned repository's root.

```sh
docker compose build
docker compose up -d --wait
docker compose ps
```

Open [the tracker](http://127.0.0.1:8000/) and
[the health endpoint](http://127.0.0.1:8000/health). The health endpoint returns
HTTP 200 and `{"status":"ok"}` when the task database is readable.

### Verify the application

1. Add a task named **Review Docker lab notes**. It should appear as **Pending**.
2. Click **Complete** and verify the state is **Completed**.
3. Run `docker compose down` followed by `docker compose up -d --wait`.
   Reload the page and verify that the task still exists.
4. Use **Reopen** to return it to **Pending**, then click **Delete**.

### Stop and clean up

```sh
docker compose down
```

To remove the Compose volume and permanently clear its tasks, run
`docker compose down -v`. To remove the built image after the container is
removed, run `docker image rm campus-task-tracker:1.0`.

### Configuration

| Name | Default | Purpose |
| --- | --- | --- |
| Host address and port | `127.0.0.1:8000` | Browser access from the Docker host |
| Container port | `8000` | Waitress HTTP server |
| `TASK_DB` | `/app/data/tasks.db` in Docker, `data/tasks.db` locally | SQLite database location |
| Compose volume | `task-data` | Stores the database across container replacement |

No environment values or credentials are required. If port 8000 is already
in use, change the host side of the Compose mapping to
`127.0.0.1:8001:8000` and use port 8001 in the browser.

### Run with Docker CLI

Stop Compose before using the same host port. This example uses its own
named volume.

```sh
docker build --progress=plain -t campus-task-tracker:1.0 .
docker run -d --name campus-task-tracker -p 127.0.0.1:8000:8000 --mount source=campus-task-data,target=/app/data campus-task-tracker:1.0
docker ps --filter name=campus-task-tracker
docker stop campus-task-tracker
docker rm campus-task-tracker
```

To delete the CLI example's data, run `docker volume rm campus-task-data`
after removing the container.

### Make shortcuts

If GNU Make is installed, use `make build`, `make run`, and `make stop`.
Each target calls Docker Compose.

## Run locally on Windows

Install Python 3.14, then run these commands in PowerShell from the project
root. Use Ctrl+C to stop the server before starting Docker on the same port.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\waitress-serve.exe --listen=127.0.0.1:8000 src.app:app
```

## Assignment documentation

- [Technical notes](docs/notes.md)
- [Demonstration screenshots](docs/screenshots/)

## Attribution

This starter was created for this assignment without using an existing
open-source application as its base. It uses
[Flask](https://flask.palletsprojects.com/),
[Waitress](https://docs.pylonsproject.org/projects/waitress/en/stable/),
and the [official Python container image](https://hub.docker.com/_/python).


## Assignment 3 - Production Deployment

The Campus Task Tracker was deployed to an AWS EC2 virtual private server using Docker.

### Production URL

- Application: http://16.171.168.234:8000/
- Health endpoint: http://16.171.168.234:8000/health

### VPS Details

| Item | Details |
| --- | --- |
| Provider | Amazon Web Services (AWS) |
| Service | Amazon EC2 |
| Plan | Free Plan with $100 credits |
| Instance type | t3.micro |
| Operating system | Ubuntu Server 24.04 LTS |
| Region | Europe (Stockholm) |
| CPU | 2 vCPUs |
| RAM | 1 GiB |
| Storage | 16 GiB (gp3) |
| Application port | 8000 |

### Deployment Steps

1. Connected to the EC2 instance using SSH.
2. Installed Git, Docker, Docker Compose, and Docker Buildx.

```bash
sudo apt update
sudo apt install -y git docker.io docker-compose-v2
sudo apt install -y docker-buildx
sudo systemctl enable --now docker
```

3. Cloned the repository.

```bash
git clone https://github.com/mokhtaredits/campus-task-tracker.git
cd campus-task-tracker
```

4. Built the Docker image.

```bash
sudo docker build --progress=plain -t campus-task-tracker:1.0 .
```

5. Started the Docker container.

```bash
sudo docker run -d --name campus-task-tracker --restart unless-stopped -p 8000:8000 --mount source=campus-task-data,target=/app/data campus-task-tracker:1.0
```

6. Verified the running container.

```bash
sudo docker ps
```

7. Configured the AWS security group to allow public TCP traffic on port 8000 while restricting SSH access to my IP address.

### Deployment Verification

- Git version: 2.43.0
- Docker version: 29.1.3
- Docker Compose version: 2.40.3
- Docker service: Active
- Container status: Healthy
- Public browser access: Successful
- Adding tasks: Successful
- Completing tasks: Successful
- Persistent storage: Configured using a Docker volume

The application is publicly accessible over HTTP and is intended for coursework demonstration using test data only.

### Assignment 3 Screenshots

1. [VPS setup](docs/screenshots/01-vps-setup.png)
2. [Git and Docker verification](docs/screenshots/02-git-docker-verification.png)
3. [Repository cloning](docs/screenshots/03-clone-repository.png)
4. [Docker image build](docs/screenshots/04-docker-build.png)
5. [Running container](docs/screenshots/05-running-container.png)
6. [Production testing](docs/screenshots/06-production-testing.png)

Additional deployment challenges and solutions are documented in [Technical Notes](docs/notes.md).

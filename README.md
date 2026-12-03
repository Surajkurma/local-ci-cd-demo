# Local Docker CI/CD Pipeline with GitHub Actions

A small Flask web app demonstrating a CI/CD pipeline with GitHub Actions and Docker Hub. The workflow runs tests, builds a Docker image, and publishes it to Docker Hub. The image can then be pulled and run locally with Docker.

## Project overview

- **App:** Python and Flask
- **Tests:** pytest
- **Container:** Docker
- **CI/CD:** GitHub Actions
- **Image registry:** Docker Hub
- **Local deployment:** Docker on the desktop

## Project files

```text
.
├── app.py
├── test_app.py
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── docker-compose.yml
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## Run the app locally

Make sure Docker Desktop is open and its engine is running. In PowerShell, from the project folder, run:

```powershell
docker compose up --build -d
```

Open [http://localhost:8000](http://localhost:8000). The page should display:

> It works!  
> Deployed locally with Docker.

Check the container status:

```powershell
docker compose ps
```

View logs:

```powershell
docker compose logs web
```

Stop the app:

```powershell
docker compose down
```

## Run the tests

From the project folder, activate the Python virtual environment you created, then run:

```powershell
python -m pytest -q
```

The tests check that the home page and `/health` endpoint return the expected responses.

## CI/CD workflow

The workflow at `.github/workflows/ci-cd.yml` runs when code is pushed to `main`, when a pull request targets `main`, or when manually started from GitHub Actions.

It:

1. Installs the Python test dependencies.
2. Runs the pytest suite.
3. Builds the Docker image after tests pass.
4. Pushes `latest` and commit-specific tags to Docker Hub on pushes to `main`.

Pull requests run the tests but do not publish an image.

## GitHub and Docker Hub setup

Create a Docker Hub repository named `local-cicd-demo`. In GitHub, configure these repository settings under **Settings → Secrets and variables → Actions**:

| Name | GitHub setting | Value |
|---|---|---|
| `DOCKERHUB_USERNAME` | Repository variable | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Repository secret | A Docker Hub access token with permission to push images |

The workflow reads the username using `${{ vars.DOCKERHUB_USERNAME }}` and the access token using `${{ secrets.DOCKERHUB_TOKEN }}`. Never commit the token to the repository or share it publicly.

After pushing to `main`, check the repository’s **Actions** tab. When the workflow succeeds, the Docker Hub repository should contain:

- `latest`
- A tag matching the commit SHA

## Pull and run the published image

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username:

```powershell
docker pull YOUR_DOCKERHUB_USERNAME/local-cicd-demo:latest
docker run -d --name local-cicd-demo -p 8000:8000 YOUR_DOCKERHUB_USERNAME/local-cicd-demo:latest
```

Visit [http://localhost:8000](http://localhost:8000) to view the deployed app.

Stop and remove the container:

```powershell
docker stop local-cicd-demo
docker rm local-cicd-demo
```

## Evidence

Include these project links or screenshots when presenting the work:

- GitHub repository: **[https://github.com/Surajkurma/local-ci-cd-demo]**
- Successful GitHub Actions run: **[https://github.com/Surajkurma/local-ci-cd-demo/actions]**
- Docker Hub image: **https://hub.docker.com/r/surajkurma/local-cicd-demo**
- Screenshot of the app running at `localhost:8000`# local-ci-cd-demo

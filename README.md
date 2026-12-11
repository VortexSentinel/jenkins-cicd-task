# Simple Jenkins CI/CD Pipeline

A basic CI/CD pipeline that uses **Jenkins** and **Docker** to automatically build, test and deploy a small web app whenever new code is pushed to GitHub.

## Project structure

| File | Purpose |
|---|---|
| `index.html` | The web page (the app) |
| `Dockerfile` | Packages the page into an nginx image |
| `Jenkinsfile` | Defines the pipeline stages |
| `screenshots/` | Proof that the pipeline ran |

## Pipeline stages

1. **Checkout**: pulls the latest code from GitHub
2. **Build**: builds the Docker image
3. **Test**: verifies the image was built correctly
4. **Deploy**: removes the old container and starts a new one on port 8081

## How I set it up

1. Installed Docker, Java 21 and Jenkins on Linux Mint
2. Added the `jenkins` user to the `docker` group so Jenkins can run Docker commands
3. Created the app, Dockerfile and Jenkinsfile and pushed them to GitHub
4. Created a Jenkins **Pipeline** job using "Pipeline script from SCM" pointing at this repo
5. Enabled **Poll SCM** (`H/2 * * * *`) so Jenkins checks for new commits every ~2 minutes

## How to test

1. Edit `index.html`, then commit and push
2. Within about 2 minutes, Jenkins starts a new build automatically
3. Open `http://localhost:8081` to see the updated page

## Results

- Build #1: manual first run, all stages passed
- Build #2: triggered automatically by a commit, all stages passed
- App served at `http://localhost:8081`

See the `screenshots/` folder for the Jenkins dashboard, Stage View, console output and browser results.

## Tools used

Jenkins, Docker, Git/GitHub, nginx

## Screenshots

**Console output (build succeeded)**
![Console output](screenshots/01-console-output-success.png)

**Stage View (all stages green)**
![Stage View](screenshots/02-stage-view.png)

**Build #2 triggered automatically by a commit**
![Auto trigger](screenshots/03-build2-auto-trigger.png)

**Deployed app after the change**
![Browser](screenshots/04-browser-version2.png)

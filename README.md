# Jenkins + Docker Local Lab

A self-contained lab environment for learning Jenkins declarative pipelines with Docker.
You will run Jenkins and a local Docker registry on your machine using Docker Compose,
then build, test, and push a Python Flask app through a multi-stage pipeline.

---

## What You Will Learn

- How to run Jenkins locally using Docker Compose
- How to configure a Jenkins pipeline job from a `Jenkinsfile`
- What declarative pipeline syntax looks like and how stages work
- How to build and test a Docker image inside a Jenkins pipeline
- How to push an image to a local private registry and verify it

---

## Prerequisites

Make sure these are installed on your machine before starting:

| Tool | Minimum Version | Check |
|---|---|---|
| Docker | 24+ | `docker --version` |
| Docker Compose | 2.x (plugin) | `docker compose version` |
| Git | any | `git --version` |

You do not need Python, Jenkins, or anything else installed locally.
Everything runs inside containers.

---

## Repository Structure

```
jenkins-docker-lab/
├── app/
│   ├── app.py            # Flask application
│   ├── test_app.py       # Pytest tests
│   ├── requirements.txt  # Python dependencies
│   └── Dockerfile        # Image definition for the app
├── docker-compose.yml    # Spins up Jenkins + local registry
├── Jenkinsfile           # The pipeline you will run
├── Jenkinsfile.broken    # Bonus challenge (see bottom of this file)
└── SOLUTIONS.md          # Bonus challenge answers (no peeking)
```

---

## Part 1 -- Start the Environment

### Step 1: Clone the repo

```bash
git clone <your-repo-url>
cd jenkins-docker-lab
```

### Step 2: Start Jenkins and the registry

```bash
docker compose up -d
```

This starts two containers:

- `jenkins-lab` -- Jenkins LTS, available at http://localhost:8080
- `local-registry` -- Docker Registry v2, available at http://localhost:5001

Check they are running:

```bash
docker compose ps
```

Both should show status `running`.

### Step 3: Allow Docker to use the insecure local registry

Because the registry runs on HTTP (not HTTPS), Docker needs to be told to trust it.

**On Linux**, add this to `/etc/docker/daemon.json` (create it if it does not exist):

```json
{
  "insecure-registries": ["localhost:5001"]
}
```

Then restart Docker:

```bash
sudo systemctl restart docker
```

**On Mac (Docker Desktop):**
Go to Docker Desktop -> Settings -> Docker Engine and add `"insecure-registries": ["localhost:5001"]` to the JSON, then click Apply and Restart.

**On Windows (Docker Desktop):**
Same path as Mac -- Docker Desktop -> Settings -> Docker Engine.

---

## Part 2 -- Unlock Jenkins

### Step 4: Get the initial admin password

```bash
docker exec jenkins-lab cat /var/jenkins_home/secrets/initialAdminPassword
```

Copy the output.

### Step 5: Complete the setup wizard

1. Open http://localhost:8080 in your browser
2. Paste the password from Step 4
3. Click **Install suggested plugins** and wait for the installation to finish
4. Create your admin user (username and password of your choice)
5. Leave the Jenkins URL as `http://localhost:8080/` and click Save

### Step 6: Install the Docker Pipeline plugin

Jenkins needs one extra plugin to run Docker commands inside pipeline steps.

1. Go to **Manage Jenkins** -> **Plugins** -> **Available plugins**
2. Search for `Docker Pipeline`
3. Check the box and click **Install**
4. Restart Jenkins when prompted (or go to http://localhost:8080/restart)

---

## Part 3 -- Create the Pipeline Job

### Step 7: Create a new pipeline

1. From the Jenkins dashboard, click **New Item**
2. Enter a name: `flask-lab-pipeline`
3. Select **Pipeline** and click OK

### Step 8: Point Jenkins at the Jenkinsfile

In the job configuration page:

1. Scroll down to the **Pipeline** section
2. Change **Definition** from "Pipeline script" to **Pipeline script from SCM**
3. Set **SCM** to **Git**
4. Enter your repository URL (can be a local path or a GitHub URL)
5. Set **Branch Specifier** to `*/main` (or whichever branch you are using)
6. Set **Script Path** to `Jenkinsfile`
7. Click **Save**

---

## Part 4 -- Run the Pipeline

### Step 9: Trigger the first build

Click **Build Now** from the job page.

The pipeline will run through these stages:

| Stage | What happens |
|---|---|
| Checkout | Pulls the repo code |
| Build | Runs `docker build` on `./app` and tags the image |
| Test | Spins up a temporary container and runs pytest inside it |
| Push | Pushes the image to `localhost:5001` |
| Verify | Queries the registry API to confirm the image tag is listed |

Watch the progress by clicking the build number and then **Console Output**.

### Step 10: Verify the image in the registry

Once the pipeline shows green, confirm the image was pushed:

```bash
curl http://localhost:5001/v2/flask-lab-app/tags/list
```

Expected output:

```json
{"name":"flask-lab-app","tags":["1","latest"]}
```

The number matches your build number. If you run the pipeline again it will add a second tag.

### Step 11: Pull and run the image locally

Test that the image actually works:

```bash
docker pull localhost:5001/flask-lab-app:latest
docker run --rm -p 5000:5000 localhost:5001/flask-lab-app:latest
```

Open http://localhost:5000 in your browser. You should see:

```json
{"message": "Hello from the Jenkins Lab!", "status": "ok"}
```

Hit Ctrl+C to stop the container.

---

## Part 5 -- Understand the Jenkinsfile

Open `Jenkinsfile` and read it alongside these explanations.

### Environment block

```groovy
environment {
    REGISTRY   = "localhost:5001"
    IMAGE_NAME = "flask-lab-app"
    IMAGE_TAG  = "${BUILD_NUMBER}"
    FULL_IMAGE = "${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
}
```

`BUILD_NUMBER` is a built-in Jenkins variable that increments with each run.
Defining `FULL_IMAGE` once and reusing it across stages prevents name drift bugs.

### Stages

Each `stage` block is a logical unit of work. Jenkins shows each one separately
in the build UI, so you can see exactly where a failure happened.

### Post block

```groovy
post {
    success { ... }
    failure { ... }
    always  { ... }
}
```

The `post` block runs after all stages, regardless of outcome. `always` is useful
for cleanup. `success` and `failure` let you send notifications or archive artifacts.

---

## Cleanup

When you are done with the lab:

```bash
# Stop and remove containers
docker compose down

# Also remove the volumes (Jenkins config and registry data)
docker compose down -v
```

---

## Bonus Challenge -- Debug a Broken Pipeline

`Jenkinsfile.broken` contains three intentional bugs.

To try it:

1. In your Jenkins job configuration, change **Script Path** from `Jenkinsfile` to `Jenkinsfile.broken`
2. Run the pipeline and read the error output carefully
3. Edit `Jenkinsfile.broken` to fix each bug
4. Re-run until the pipeline goes green

When you are done (or stuck), check `SOLUTIONS.md` for the answers and explanations.

---

## Troubleshooting

**Jenkins cannot connect to Docker (permission denied on socket)**

The Jenkins container runs as root and mounts the Docker socket from the host.
If you see a permission error, confirm the socket exists:

```bash
ls -la /var/run/docker.sock
```

Then restart the compose stack:

```bash
docker compose down && docker compose up -d
```

**Push fails with "http: server gave HTTP response to HTTPS client"**

You skipped or the insecure-registries setting did not apply.
Redo Step 3 and confirm Docker was restarted after the change.

**Plugin not found or pipeline syntax error**

Confirm the Docker Pipeline plugin is installed (Step 6) and Jenkins was restarted after installation.

**Port 8080 already in use**

Change the Jenkins port in `docker-compose.yml`:

```yaml
ports:
  - "9090:8080"   # change left side only
```

Then access Jenkins at http://localhost:9090.

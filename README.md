# Assignment Submission Portal — Jenkins CI & Controller-Agent Setup (`sp23-bcs-025`)

A Flask Assignment Submission Portal with input validation, automated Pytest tests, a Dockerized Jenkins Controller-Agent CI pipeline (`Jenkinsfile`), and a local JSON report receiver.

## 1. Prerequisites

- Python 3.10+
- Git
- Docker Desktop (WSL 2 backend on Windows 11) or Docker Engine on Linux

## 2. Run the Application and Tests Locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` in your browser to submit and view assignments.

Run automated tests:

```powershell
pytest -v --junitxml=junit.xml
python scripts/build_report.py --junit junit.xml --out testreport.json
```

Expected result: **3 passed**.

## 3. Start the Local Report Receiver (Outside Docker)

Start the local Flask/HTTP report receiver on your host machine before triggering Jenkins builds:

```powershell
python receiver/receiver.py
```

The receiver binds to `0.0.0.0:5001` and accepts POST requests at `http://0.0.0.0:5001/report`.
The Jenkins Agent sends `testreport.json` to `http://host.docker.internal:5001/report` after every build (both passing and failing).

## 4. Jenkins Controller and Agent Setup (Docker)

All resources follow the `sp23-bcs-025` naming convention:

| Component | Name |
| --- | --- |
| Jenkins Controller container | `sp23-bcs-025-jenkins-controller` |
| Jenkins Agent container | `sp23-bcs-025-jenkins-agent` |
| Jenkins Agent node name | `sp23-bcs-025-linux` |
| Jenkins Agent label | `sp23-bcs-025-linux` |
| Jenkins Pipeline job | `sp23-bcs-025-assignment-pipeline` |
| Controller volume | `sp23-bcs-025-jenkins-home` |
| Agent workspace volume | `sp23-bcs-025-agent-workspace` |
| Docker network | `sp23-bcs-025-jenkins-network` |

### Step A: Start the Jenkins Controller

```powershell
docker compose up -d jenkins-controller
```

1. Retrieve the initial admin password:
   ```powershell
   docker exec sp23-bcs-025-jenkins-controller cat /var/jenkins_home/secrets/initialAdminPassword
   ```
2. Open `http://localhost:8080`, complete setup, and install suggested plugins.
3. Set Controller built-in executors to `0` under **Manage Jenkins > Nodes > Built-In Node > Configure**.

### Step B: Create and Connect the Jenkins Agent

1. Go to **Manage Jenkins > Nodes > New Node**.
2. Name: `sp23-bcs-025-linux` (Permanent Agent), Remote root directory: `/home/jenkins/agent`, Labels: `sp23-bcs-025-linux`, Number of executors: `1`, Launch method: **Launch agent by connecting it to the controller**.
3. Copy the generated agent secret and start the Agent container:
   ```powershell
   $env:JENKINS_AGENT_SECRET = "<your-agent-secret>"
   docker compose up -d --build jenkins-agent
   ```

## 5. Jenkins Pipeline (`Jenkinsfile`)

Create a Pipeline job named `sp23-bcs-025-assignment-pipeline` configured with **Pipeline script from SCM** (`Git`, repository `https://github.com/mr-waleed-007/devops-assignment-portal.git`, branch `*/main`, Script Path `Jenkinsfile`) and **Poll SCM** (`* * * * *`).

Stages executed on `sp23-bcs-025-linux`:
1. **Checkout**: Checks out the triggering Git revision.
2. **Environment Check**: Prints `JOB_NAME`, `BUILD_NUMBER`, `NODE_NAME`, branch, and commit SHA.
3. **Install Dependencies**: Creates `.venv` and installs `requirements.txt`.
4. **Test**: Runs `pytest -v --junitxml=junit.xml` inside `catchError` so test failures mark the build `FAILURE` while allowing report generation and delivery to continue.
5. **Generate Report**: Converts `junit.xml` to `testreport.json` via `scripts/build_report.py`.
6. **Archive Artifacts**: Archives `testreport.json` and `junit.xml` in Jenkins.
7. **Send Report**: Sends `testreport.json` to `http://host.docker.internal:5001/report` via `scripts/send_report.py`.

## 6. Resource Monitoring & Queue Demonstration

- View container status and CPU/memory stats:
  ```powershell
  docker ps
  docker stats --no-stream sp23-bcs-025-jenkins-controller sp23-bcs-025-jenkins-agent
  ```
- Demonstrate build queueing:
  ```powershell
  docker stop sp23-bcs-025-jenkins-agent
  # Trigger sp23-bcs-025-assignment-pipeline and verify it waits in the build queue
  docker start sp23-bcs-025-jenkins-agent
  # Verify the queued build runs automatically once the agent reconnects
  ```

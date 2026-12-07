# Git, GitHub, Docker & Kubernetes Quick Reference (Easy English)

## 1. Git (25 Questions)

### 1. What is Git, and why use version control?
Git is a tool on your computer that saves snapshots of your code over time. It lets you see what changed, undo mistakes safely, and work with teammates on the same project at the same time.

### 2. Git vs. GitHub?
* **Git:** The local tool installed on your computer that tracks your code history.
* **GitHub:** A website that stores your Git folders online and adds teamwork tools like Pull Requests, Issues, and automation.

### 3. Working directory, staging area, and repository?
* **Working Directory:** The normal files you are currently editing in your folder.
* **Staging Area (Index):** A waiting room where you place files (`git add`) that are ready for your next snapshot.
* **Repository (`.git`):** The permanent vault where Git saves your committed snapshots (`git commit`).

### 4. `git init` vs. `git clone`?
* **`git init`:** Creates a brand-new empty Git repository inside your current folder.
* **`git clone <url>`:** Downloads an existing online repository—including all its files, branches, and full history—onto your computer.

### 5. What does a good commit message look like?
Write a short, clear command-style title (under 50 characters) describing one single change, followed by an optional short note explaining **why** you made it.
* **Good Example:** `Add login timeout error message`

### 6. What do `git status`, `git log`, and `git diff` show?
* **`git status`:** Shows which files are modified, staged, or untracked right now.
* **`git log`:** Shows the list of past commits (who made them, when, and the message).
* **`git diff`:** Shows exact line-by-line edits not yet staged (use `git diff --staged` to see staged edits).

### 7. `git fetch` vs. `git pull`?
* **`git fetch`:** Downloads new changes from GitHub so you can inspect them, without changing your local working files.
* **`git pull`:** Runs `git fetch` and immediately merges those changes into your current branch.

### 8. `git merge` vs. `git rebase`?
* **`git merge`:** Joins two branches together by creating a new "merge commit," keeping the exact messy history of when things happened.
* **`git rebase`:** Moves your branch's commits onto the tip of another branch to make a clean, straight-line history, rewriting your commit IDs.

### 9. When should you NOT rebase?
Never rebase commits that you have already pushed to a shared branch on GitHub. Rewriting shared history changes commit IDs and breaks your teammates' local copies.

### 10. Fast-forward vs. three-way merge?
* **Fast-forward merge:** Happens when the target branch has no new commits; Git simply slides the branch pointer forward.
* **Three-way merge:** Happens when both branches have new commits; Git compares both branches against their common ancestor and creates a new merge commit.

### 11. What is a merge conflict and how do you resolve it?
A conflict happens when two branches edit the same lines of a file differently. Open the file, delete the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) while keeping the right code, then run `git add <file>` and `git commit` (or `git rebase --continue`).

### 12. `git reset --soft`, `--mixed`, and `--hard`?
* **`--soft`:** Moves the branch pointer back to an older commit, keeping your changes **staged**.
* **`--mixed` (default):** Moves the branch pointer back and **unstages** your changes, keeping them in your files.
* **`--hard`:** Moves the branch pointer back and **deletes** your uncommitted file changes completely.

### 13. `git reset` vs. `git revert`?
* **`git reset`:** Erases commits by moving the branch backward (best only for local, unpushed work).
* **`git revert`:** Creates a brand-new commit that safely undoes the changes of an earlier commit—always use this on shared branches.

### 14. What does `git stash` do?
`git stash` temporarily hides your unfinished, uncommitted edits in a drawer so you can switch to another branch cleanly. Run `git stash pop` later to bring those edits back.

### 15. What is `git cherry-pick`?
`git cherry-pick <commit-id>` copies one specific commit from another branch and applies it directly onto your current branch.

### 16. `git checkout` vs. `git switch` vs. `git restore`?
* **`git switch`:** Used only for switching or creating branches (`git switch -c new-branch`).
* **`git restore`:** Used only for undoing changes in working files (`git restore app.py`).
* **`git checkout`:** The older command that does both jobs.

### 17. What is a detached HEAD?
It means you checked out a specific commit ID instead of a branch name. Any new commits you make there do not belong to any branch and could be lost unless you save them with `git switch -c my-branch`.

### 18. How do you fix the last commit message or add a forgotten file?
Stage the forgotten file (`git add file.py`) and run `git commit --amend`. Only do this before pushing to a shared branch, because it replaces the last commit.

### 19. What is `git reflog` and when does it save you?
`git reflog` is a private diary on your machine tracking every move `HEAD` has made. If you accidentally run `git reset --hard` or delete a branch, you can find the old commit ID in `reflog` and restore it.

### 20. Why use `.gitignore`, and what if a file is already tracked?
`.gitignore` tells Git to ignore temporary or secret files like `venv/`, `.env`, and `__pycache__/`. If a file was already committed before adding it to `.gitignore`, remove it from Git tracking (without deleting it from disk) using:
```bash
git rm --cached .env
```

### 21. What do `origin`, `upstream`, `HEAD`, and `main` mean?
* **`origin`:** Default nickname for your remote repository on GitHub.
* **`upstream`:** The original repository you forked from (or the remote branch your local branch tracks).
* **`HEAD`:** Pointer showing which commit or branch you are currently viewing.
* **`main`:** The standard name for the primary branch of a project.

### 22. How do you undo a commit that is already pushed?
Run `git revert <commit-id>` and `git push`. This adds a safe undo commit without rewriting shared history.

### 23. You committed a password. What do you do?
1. **Change/revoke the password immediately** (consider it leaked).
2. Remove the secret from all past commits using `git filter-repo` or BFG Repo-Cleaner, then force-push (`git push --force`). Simply deleting the password in a new commit leaves it visible in Git history.

### 24. What is `git bisect`?
`git bisect` uses binary search to quickly find which commit broke your code. You mark one known "good" old commit and one "bad" current commit, and Git checks out the middle commit repeatedly until you pinpoint the exact culprit.

### 25. Git Flow vs. Trunk-Based Development?
* **Git Flow:** Uses several long-lived branches (`main`, `develop`, `feature`, `release`), suited for scheduled software versions.
* **Trunk-Based Development:** Developers merge small, short-lived branches directly into `main` every day using feature flags—ideal for fast CI/CD teams.

---

## 2. GitHub (25 Questions)

### 1. Fork vs. clone vs. branch?
* **Fork:** Makes your own personal copy of someone else's repository under your GitHub account.
* **Clone:** Downloads a repository from GitHub onto your local computer.
* **Branch:** A separate line of work inside a single repository.

### 2. What is a Pull Request (PR)?
A Pull Request is a proposal to merge your branch's changes into another branch (like `main`). It gives teammates a place to review your code, leave comments, and run automated tests before merging.

### 3. What makes a good Pull Request?
A great PR is small and focused on one task, clearly explains **what** changed and **why**, links the related Issue, passes all automated tests, and includes screenshots if the UI changed.

### 4. How do you review someone's code?
Check that the code works properly, handles edge cases, has tests, avoids security bugs, and is easy to read. Leave polite, clear suggestions and ask helpful questions rather than giving harsh commands.

### 5. What are GitHub Issues and Projects?
* **Issues:** To-do items used to report bugs, request features, and discuss tasks.
* **Projects:** Kanban boards and tables that organize Issues into columns like *To Do*, *In Progress*, and *Done*.

### 6. What is GitHub Actions?
GitHub Actions is GitHub's built-in automation tool that runs tasks—such as testing code, building Docker images, and deploying apps—automatically whenever events happen in your repo.

### 7. What is the structure of a workflow file?
Workflows are YAML files saved inside `.github/workflows/`. They define a `name`, triggers (`on`), and `jobs`, where each job picks a machine (`runs-on`) and lists sequential `steps`.

### 8. What triggers can a workflow have?
Common triggers include `push` (new commits pushed), `pull_request` (PR opened or updated), `schedule` (cron timer), `workflow_dispatch` (manual button click), and `release`.

### 9. Job vs. step vs. runner?
* **Runner:** The virtual server (Ubuntu, Windows, macOS) that executes your tasks.
* **Job:** A group of tasks running on one runner (multiple jobs run at the same time unless linked with `needs:`).
* **Step:** One single command or action inside a job.

### 10. How do you store secrets in GitHub Actions?
Save API keys and passwords in **Settings → Secrets and variables → Actions**, then use them in YAML as `${{ secrets.MY_SECRET }}`. GitHub hides their values in logs automatically.

### 11. Example CI/CD pipeline for a Python Flask app?
```yaml
name: Flask CI/CD
on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install -r requirements.txt
      - run: pytest

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Build Docker image, push to registry, and deploy!"
```

### 12. How do you push a Docker image from GitHub Actions?
Log in using `docker/login-action` with your registry username and secret token, then build and push using `docker/build-push-action`, tagging the image with `${{ github.sha }}`.

### 13. What are branch protection rules?
Safety rules on important branches like `main` that block direct pushes, block force-pushes, require at least one teammate's approval, and require all CI tests to pass before merging.

### 14. Merge commit vs. squash vs. rebase merge?
* **Merge Commit:** Keeps every individual commit from the PR plus one merge commit.
* **Squash and Merge:** Combines all commits from the PR into one single clean commit on `main`.
* **Rebase and Merge:** Places all PR commits onto `main` one by one in a straight line without a merge commit.

### 15. What is `CODEOWNERS`?
A file (`.github/CODEOWNERS`) that automatically assigns specific people or teams to review Pull Requests whenever certain folders or files are edited (e.g., `/db/ @database-team`).

### 16. SSH vs. HTTPS vs. Personal Access Token (PAT)?
* **SSH:** Uses a public/private key pair on your computer so you never have to type passwords when pushing code.
* **HTTPS + PAT:** Uses a web URL along with a Personal Access Token (a safer, revocable replacement for your account password).

### 17. What should a good `README.md` contain?
It should explain what the project does, how to install and run it locally, required environment variables, how to run tests, and key design choices.

### 18. What is Dependabot?
Dependabot is a built-in GitHub bot that scans your `requirements.txt` or `package.json`, alerts you about security bugs, and automatically opens Pull Requests to update outdated libraries.

### 19. What is Secret Scanning?
GitHub automatically scans every commit for leaked API keys, cloud tokens, and passwords, alerting you immediately (and even notifying cloud providers to revoke leaked keys).

### 20. Releases and tags?
* **Tag:** A permanent bookmark attached to a specific commit (like `v1.0.0`).
* **Release:** A packaged version built on top of a tag that includes release notes and downloadable files/binaries.

### 21. What is a matrix build?
A matrix build runs the same test job across multiple combinations automatically—for example, testing your code on Python `3.10`, `3.11`, and `3.12` at the exact same time.

### 22. How do you speed up GitHub Actions workflows?
Cache downloaded packages (`actions/cache` or `cache: 'pip'`), run independent jobs in parallel, and use `paths:` filters so workflows only run when relevant files change.

### 23. Environments and approvals?
Environments (like `staging` and `production`) hold environment-specific secrets and can require a human manager to click **Approve** before a deployment job starts.

### 24. GitHub-hosted vs. self-hosted runners?
* **GitHub-hosted runners:** Fresh virtual machines managed by GitHub that are wiped clean after every job.
* **Self-hosted runners:** Your own servers running the Actions agent—gives custom hardware and private network access, but you must maintain and secure them.

### 25. Your repo has a plain-text password. What do you do?
1. Rotate the password immediately.
2. Scrub the file from Git history using `git filter-repo`.
3. Add the filename to `.gitignore`.
4. Store secrets outside Git (using GitHub Secrets, AWS Secrets Manager, or Kubernetes Secrets).

---

## 3. Docker (25 Questions)

### 1. What is Docker and what problem does it solve?
Docker packages your app together with its exact Python/Node version, libraries, and settings into a portable box called a **container**. It solves the *"it works on my machine"* problem by running identically on your laptop, test server, and the cloud.

### 2. Image vs. container?
* **Image:** A read-only blueprint/template containing your app and its dependencies (like a class or recipe).
* **Container:** A live, running instance created from that image (like an object or baked cake).

### 3. Docker vs. a Virtual Machine (VM)?
* **Containers:** Share the host computer's OS kernel, making them tiny (megabytes) and able to start in under a second.
* **Virtual Machines:** Include a full separate Guest OS inside each VM, making them heavy (gigabytes) and slower to boot, though strongly isolated.

### 4. What are the main `Dockerfile` instructions?
* `FROM`: Picks the base image (e.g., `python:3.11-slim`).
* `WORKDIR`: Sets the working folder inside the container.
* `COPY`: Copies files from your computer into the image.
* `RUN`: Runs shell commands while building the image.
* `ENV`: Sets environment variables.
* `EXPOSE`: Documents which port the app listens on.
* `USER`: Switches away from `root` for safety.
* `CMD` / `ENTRYPOINT`: Defines the command that runs when the container starts.

### 5. `RUN` vs. `CMD` vs. `ENTRYPOINT`?
* **`RUN`:** Executes during `docker build` to install packages and create image layers.
* **`CMD`:** Sets the default command when the container starts (easily overridden from the CLI).
* **`ENTRYPOINT`:** Sets the fixed main program that always runs; any `CMD` values act as default arguments to it.

### 6. `COPY` vs. `ADD`?
`COPY` simply copies local files and folders into the image. `ADD` can also auto-extract `.tar` archives and download URLs—stick with `COPY` unless you specifically need auto-extraction.

### 7. How do image layers and caching work?
Every instruction in a `Dockerfile` creates a cached read-only layer. If a step and its files haven't changed, Docker reuses the cached layer—so put steps that rarely change (installing libraries) **above** steps that change often (copying your app code).

### 8. Why copy `requirements.txt` before the rest of your code?
If you copy `requirements.txt` and run `pip install` before copying your source code, Docker keeps the slow `pip install` layer cached whenever you only edit your `.py` files.

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

### 9. What is a multi-stage build?
A multi-stage build uses one temporary build image containing heavy compilers and build tools, then copies only the final compiled binary or wheels into a tiny runtime image—cutting image size dramatically.

### 10. How do you reduce Docker image size?
Use slim base images (`python:3.11-slim`), use multi-stage builds, pass `--no-cache-dir` to `pip`, add a `.dockerignore` file, and clean up apt caches in the same `RUN` step.

### 11. `python:slim` vs. `alpine`?
* **`python:slim`:** Debian-based, small (~120 MB), and works smoothly with prebuilt Python wheels (`numpy`, `pandas`).
* **`alpine`:** Tiny (~50 MB) using `musl` libc, which often forces slow C compilation or causes compatibility issues with Python data libraries.

### 12. Volumes vs. bind mounts?
* **Volumes:** Storage managed by Docker itself—best for saving database data permanently even if the container is deleted.
* **Bind Mounts:** Links a specific folder on your laptop directly into the container—great during development so code edits appear instantly.

### 13. What are Docker network types?
* **`bridge` (default):** Private internal network on your machine; user-defined bridges let containers talk to each other by container name (e.g., `http://db:5432`).
* **`host`:** Container shares the host machine's network directly with no port mapping.
* **`none`:** Completely disables networking for the container.

### 14. What does `-p 8080:5000` mean?
It connects port `8080` on your host computer to port `5000` inside the container (`-p HOST_PORT:CONTAINER_PORT`), so visiting `localhost:8080` reaches your Flask app running on `5000`.

### 15. What does Docker Compose do?
Docker Compose lets you define and start a multi-container app (like a Flask backend + PostgreSQL database + Redis cache) together using a single `docker-compose.yml` file and `docker compose up`.

### 16. What does `.dockerignore` do?
Just like `.gitignore`, `.dockerignore` prevents unnecessary or secret files (`.git`, `venv`, `.env`, `__pycache__`) from being sent to Docker during `docker build`, making builds faster and safer.

### 17. How should you handle secrets in Docker?
Never hardcode passwords in a `Dockerfile` or bake `.env` files into an image. Pass secrets at runtime via environment variables (`-e`), Docker Compose secrets, or a cloud secrets manager.

### 18. Why run containers as a non-root user?
By default, processes inside a container run as `root`. Creating and switching to a restricted user (`USER appuser`) limits what an attacker can do if your web app gets hacked.

### 19. Useful Docker debugging commands?
* `docker ps`: List running containers (`-a` shows stopped ones).
* `docker logs <name>`: View console output and errors from a container.
* `docker exec -it <name> sh`: Open a live terminal shell inside a running container.
* `docker inspect <name>`: View detailed JSON config, IP address, and mounts.
* `docker stats`: Watch live CPU and memory usage.

### 20. A container exits immediately. Why?
A container stays alive only as long as its main `ENTRYPOINT`/`CMD` process runs. If it exits right away, check `docker logs <name>`—either the app crashed on startup or the command finished immediately instead of running a continuous server.

### 21. `docker stop` vs. `docker kill`?
* **`docker stop`:** Politely asks the app to shut down (`SIGTERM`) so it can finish open requests, waiting 10 seconds before forcing termination (`SIGKILL`).
* **`docker kill`:** Terminates the container immediately (`SIGKILL`) without cleanup.

### 22. What is a `HEALTHCHECK`?
A `HEALTHCHECK` instruction runs a periodic test command inside the container (like curling `/health`) so Docker knows whether the app is actually responding, showing `healthy` or `unhealthy` in `docker ps`.

### 23. Image tag vs. digest?
* **Tag (e.g., `:latest` or `:v2`):** A friendly label that can be overwritten to point to a newer image.
* **Digest (e.g., `@sha256:9f8a...`):** A permanent cryptographic fingerprint of the exact image contents—guarantees you deploy the exact same bits every time.

### 24. How do you build and push an image?
```bash
docker build -t username/myapp:v1 .
docker login
docker push username/myapp:v1
```

### 25. How do containers get isolation on Linux?
Linux uses **Namespaces** to isolate what a container can *see* (its own process list, network interfaces, and filesystem) and **Cgroups** (Control Groups) to limit how much CPU and RAM it can *use*.

---

## 4. Kubernetes (25 Questions)

### 1. What is Kubernetes (K8s) and why use it?
Kubernetes is a system that automatically runs, scales, and manages containers across a cluster of servers. If a container or server crashes, Kubernetes restarts or moves your app automatically with zero downtime.

### 2. Describe the Kubernetes architecture.
* **Control Plane (The Brain):**
  * **API Server:** The front door that handles all `kubectl` commands and internal communication.
  * **etcd:** The database storing the entire cluster's configuration and state.
  * **Scheduler:** Picks which worker node has enough CPU/RAM to run a new Pod.
  * **Controller Manager:** Watches the cluster and fixes differences between desired and actual state.
* **Worker Nodes (The Muscle):**
  * **kubelet:** Agent on each node that makes sure assigned Pods are running.
  * **kube-proxy:** Handles network rules so traffic reaches the right Pods.
  * **Container Runtime:** Runs the containers (e.g., `containerd`).

### 3. What is a Pod?
A **Pod** is the smallest unit you can deploy in Kubernetes. It wraps one (or tightly coupled) container(s) that share the same IP address, network ports, and storage volumes.

### 4. Pod vs. ReplicaSet vs. Deployment?
* **Pod:** Runs a single instance of your container (if it dies, it stays dead on its own).
* **ReplicaSet:** Ensures a fixed number of identical Pods (e.g., 3 copies) are always running.
* **Deployment:** Manages ReplicaSets and adds safe rolling updates and easy rollbacks to older versions.

### 5. Deployment vs. StatefulSet vs. DaemonSet?
* **Deployment:** For stateless apps (web servers, APIs) where any Pod can replace another.
* **StatefulSet:** For stateful apps (databases) that need permanent storage and predictable names (`db-0`, `db-1`).
* **DaemonSet:** Automatically runs exactly one copy of a Pod on **every** node (great for log collectors and monitoring agents).

### 6. What are the Kubernetes Service types?
* **`ClusterIP` (default):** Gives Pods a stable internal IP reachable only inside the cluster.
* **`NodePort`:** Opens a static port (30000–32767) on every worker node's IP for external access.
* **`LoadBalancer`:** Creates a cloud load balancer (like an AWS ALB/NLB) with a public IP.
* **`ExternalName`:** Maps a Service name to an external DNS address.

### 7. How does a Service find its Pods?
A Service uses a **label selector** (such as `app: flask-api`) to find matching ready Pods and continuously updates its list of target IP addresses (`kubectl get endpoints`).

### 8. What does `kube-proxy` do?
`kube-proxy` runs on every node and updates Linux network rules (`iptables` / `IPVS`) so any traffic sent to a Service's virtual IP gets forwarded smoothly to one of its healthy backend Pods.

### 9. How does DNS work inside the cluster?
**CoreDNS** gives every Service an internal domain name (`<service>.<namespace>.svc.cluster.local`), allowing Pods to talk to each other simply by service name (e.g., `http://orders-service:8080`).

### 10. `ConfigMap` vs. `Secret`?
* **`ConfigMap`:** Stores non-sensitive settings like app URLs, feature flags, or config files.
* **`Secret`:** Stores sensitive data like passwords and API keys. Note: Secrets are Base64-encoded by default, so enable encryption at rest (`etcd` encryption) or use an external secrets manager in production.

### 11. Liveness vs. Readiness vs. Startup Probes?
* **Liveness Probe:** Checks if the app is alive; if it freezes or fails, Kubernetes **restarts** the container.
* **Readiness Probe:** Checks if the app is ready for users; if it fails, Kubernetes **stops sending traffic** to that Pod until it recovers.
* **Startup Probe:** Gives slow-starting apps extra time to boot before Liveness and Readiness probes take over.

### 12. Requests vs. Limits, and QoS classes?
* **Requests:** Minimum CPU/RAM guaranteed to a Pod (used by the Scheduler to place it on a node).
* **Limits:** Maximum CPU/RAM a Pod is allowed to use (exceeding RAM limit kills the Pod with `OOMKilled`).
* **QoS Classes:** Pods are classified as **Guaranteed** (requests = limits), **Burstable** (limits > requests), or **BestEffort** (none set)—when a node runs low on memory, Kubernetes evicts `BestEffort` Pods first.

### 13. HPA vs. VPA vs. Cluster Autoscaler?
* **HPA (Horizontal Pod Autoscaler):** Adds or removes **Pod copies** based on CPU, RAM, or custom traffic metrics.
* **VPA (Vertical Pod Autoscaler):** Adjusts the CPU and RAM **size** requested by existing Pods.
* **Cluster Autoscaler:** Adds or removes **worker nodes (servers)** when Pods cannot fit on current nodes.

### 14. What does an HPA need in order to work?
HPA requires **`metrics-server`** installed in the cluster to read live resource usage, plus **CPU/memory `requests`** defined on your Pods so it can calculate percentage utilization.

### 15. PV, PVC, and `StorageClass`?
* **PV (PersistentVolume):** A piece of actual storage disk in the cluster.
* **PVC (PersistentVolumeClaim):** A Pod's request ticket asking for storage of a certain size and access mode.
* **`StorageClass`:** Automatically provisions cloud disks (like AWS EBS) on the fly whenever a PVC is created.

### 16. What is an Ingress and what does it need?
An **Ingress** routes external HTTP/HTTPS traffic to different Services based on domain name or URL path (e.g., `myapp.com/api` → API Service) and handles SSL/TLS certificates. It requires an **Ingress Controller** (like NGINX Ingress) running in the cluster to work.

### 17. Namespaces and Resource Quotas?
* **Namespaces:** Virtual folders that divide a single cluster into isolated environments or teams (e.g., `dev`, `staging`, `prod`).
* **ResourceQuotas:** Caps the total CPU, RAM, and Pod count a Namespace can consume so one team cannot hog the entire cluster.

### 18. Rolling Update vs. Recreate deployment strategies?
* **Rolling Update (default):** Gradually starts new Pods while stopping old ones, achieving **zero downtime**.
* **Recreate:** Stops **all** old Pods first before starting new ones—causes brief downtime, but guarantees two versions never run simultaneously.

### 19. How do you roll back a bad deployment?
Run `kubectl rollout undo deployment/<name>` to immediately revert to the previous working version, and monitor progress with `kubectl rollout status deployment/<name>`.

### 20. What are Taints, Tolerations, and Node Affinity?
* **Taints & Tolerations:** A **Taint** on a node repels Pods away unless the Pod carries a matching **Toleration** (useful for reserving GPU nodes).
* **Node Affinity:** Rules on a Pod that attract it to specific nodes matching chosen labels (e.g., `disktype=ssd`).

### 21. What is RBAC (Role-Based Access Control)?
RBAC controls who can do what inside Kubernetes: a **`Role`** defines allowed actions (like `get` or `list` Pods), and a **`RoleBinding`** attaches that Role to a user or ServiceAccount.

### 22. What is a `NetworkPolicy`?
A `NetworkPolicy` acts as an internal firewall between Pods. By default all Pods can talk to each other; a NetworkPolicy restricts traffic so, for example, only your backend Pods can reach your database Pods.

### 23. Init Containers vs. Sidecar Containers?
* **Init Containers:** Run and finish **before** the main app container starts (e.g., waiting for a database to wake up or running DB migrations).
* **Sidecar Containers:** Run **alongside** the main container for its entire life to assist it (e.g., shipping logs or handling service-mesh proxies).

### 24. How do you debug `CrashLoopBackOff` and `Pending` Pods?
* **`CrashLoopBackOff`:** The app starts and repeatedly crashes. Check `kubectl logs <pod> --previous` and `kubectl describe pod <pod>` for exit codes or bad config.
* **`Pending`:** The Scheduler cannot place the Pod on any node. Check `kubectl describe pod <pod>` under **Events**—usually due to insufficient CPU/RAM, node taints, or an unbound PVC.

### 25. What is `etcd` and why back it up? What is Helm?
* **`etcd`:** The key-value store holding all Kubernetes cluster state and objects—if `etcd` is lost without a snapshot backup, the entire cluster configuration is lost.
* **Helm:** The package manager for Kubernetes that bundles YAML manifests into reusable, configurable **Charts** for one-command installs and upgrades.
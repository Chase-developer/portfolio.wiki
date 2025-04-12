To ensure **fast, consistent, and secure deployment**, the project uses a **CI/CD pipeline via GitHub Actions**. This pipeline automatically builds, pushes, and deploys the Docker image every time changes are pushed to the `main` branch.

name: Auto Deployment with Docker Compose
```yaml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
```

This section defines the **triggers** — the workflow activates on `push` and `pull_request` events targeting the `main` branch.

---

### 🛠️ Job Steps Breakdown

**1. Checkout Code**
```yaml
- name: Checkout code  
  uses: actions/checkout@v4
```

This pulls the latest code into the runner so the pipeline has access to it.

**2. Set Up Java Environment**
```yaml
- name: Set up JDK 17  
  uses: actions/setup-java@v3  
  with:  
    java-version: '17'  
    distribution: 'temurin'
```

Configures the environment for Java 17 using the Eclipse Temurin distribution — required for building the Spring Boot project.

**3. Build with Gradle**
```yaml
- name: Grant execute permissions to Gradle wrapper  
  run: chmod +x gradlew

- name: Build with Gradle  
  run: ./gradlew build
```

Gives execution permission to the wrapper and builds the project (tests can be disabled for faster iteration).

---

### 🐳 Docker Build & Push

**4. Docker Authentication**
```yaml
- name: Log in to Docker Hub  
  uses: docker/login-action@v3
```

Authenticates using **GitHub Secrets** (`DOCKER_USERNAME` & `DOCKER_PASSWORD`) to push images securely.

**5. Build and Tag Docker Image**
```yaml
- name: Build Docker image  
  run: docker build -t chasedeveloper/portfolio:latest .
```

Builds a Docker image from the current repo and tags it with `latest`.

**6. Push Docker Image**
```yaml
- name: Push Docker image  
  run: docker push chasedeveloper/portfolio:latest
```

Pushes the newly built image to Docker Hub.

---

### 🚀 Remote Server Deployment

**7. SSH and Deploy via Docker Compose**
```yaml
- name: SSH into server and deploy  
  uses: appleboy/ssh-action@v1.2.2  
  with:  
    host: ${{ secrets.SSH_HOST }}  
    username: ${{ secrets.SSH_USERNAME }}  
    key: ${{ secrets.SSH_PRIVATE_KEY }}  
    script: |  
      cd portfolio/docker  
      docker-compose down  
      docker-compose pull  
      docker-compose up -d
```

- Uses the [Appleboy SSH Action](https://github.com/appleboy/ssh-action) to connect securely to the cloud server.
- Shuts down any running containers.
- Pulls the latest Docker image from Docker Hub.
- Spins up the app again using `docker-compose`.

---

### ✅ Summary of Benefits

- 🔁 **Zero-click deployment** on push to `main`
- 🐳 Uses **Docker image versioning** to maintain consistency
- 🔐 Leverages **GitHub Secrets** to protect credentials
- 🚀 Ensures **real-time delivery** of updates with no manual intervention
- ☁️ Easily extendable to any cloud VM or container platform

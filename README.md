# VProfile GitLab CI/CD Pipeline

This project demonstrates a modern CI/CD workflow using GitLab CI/CD with Docker image publishing and security scanning.

---

# Pipeline Workflow

```text
Build
↓
Test
↓
Security Scan
↓
Docker Build & Publish
↓
Notify on Failure
```

---

# Pipeline Stages

## 1. Build Stage

The application is built using Maven.

Main tasks:
- Compile Java source code
- Generate WAR file
- Prepare the application for testing

Example:
```bash
mvn clean package -DskipTests
```

---

## 2. Test Stage

Runs automated tests and code style validation.

Main tasks:
- Execute unit tests
- Run Checkstyle validation
- Save test reports

Example:
```bash
mvn test
mvn checkstyle:checkstyle
```

---

## 3. Security Scan Stage

Scans the project for vulnerabilities using Trivy.

Main tasks:
- Scan OS packages
- Scan project dependencies
- Generate security report

Example:
```bash
trivy fs .
```

---

## 4. Docker Build & Publish Stage

Builds a Docker image and publishes it to GitLab Container Registry.

Main tasks:
- Login to GitLab Registry
- Build Docker image
- Push Docker image

Example:
```bash
docker build
docker push
```

---

## 5. Notify Stage

Runs only when the pipeline fails.

Main tasks:
- Display failure notification
- Alert developers about pipeline issues

---

# Technologies Used

- Java
- Maven
- Docker
- GitLab CI/CD
- Trivy

---

# Project Structure

```text
.
├── .gitlab-ci.yml
├── pom.xml
├── README.md
└── Docker-files/
    └── app/
        └── multistage/
            └── Dockerfile
```

---

# Screenshots

## GitLab Pipeline
![Pipeline](screenshots/pipelines.png)

## Security Scan Results
![Security Scan](screenshots/security.png)

## Docker Build & Publish
![Docker Publish](screenshots/docker-publish.png)

## GitLab Container Registry
![Registry](screenshots/registry.png)

---

# Author

Ahmad Igbaria
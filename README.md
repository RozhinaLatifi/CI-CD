# GitLab CI/CD Deployment

This project uses GitLab CI/CD to build and deploy the application automatically.

The deployment flow is:

```text
Developer
    |
    | git push
    v
GitLab
    |
    | CI/CD Pipeline
    v
GitLab Runner
    |
    | Build Docker Image
    | Push Image
    v
Harbor Registry
    |
    | Pull Image
    v
Deployment Server
    |
    | Docker Compose
    v
Running Application
```

## How It Works

When code is pushed to the `main` branch:

1. GitLab starts the pipeline.
2. GitLab Runner builds the Docker image using Kaniko.
3. The image is tagged with the current commit SHA.
4. Kaniko authenticates with Harbor and pushes the image.
5. The Runner connects to the deployment server over SSH.
6. The server pulls the new image and restarts the application using Docker Compose.

Using the commit SHA as the image tag means every deployed version can be traced back to a specific Git commit.

For example:

```text
harbor.example.com/myapp:8f31c4e
```

---

## CI/CD Configuration

The pipeline is defined in `.gitlab-ci.yml`:

```yaml
stages:
  - build
  - deploy

variables:
  REGISTRY_URL: harbor.example.com
  IMAGE_NAME: myapp
  IMAGE_TAG: $CI_COMMIT_SHA
  IMAGE_ADDR: $REGISTRY_URL/$IMAGE_NAME:$IMAGE_TAG

build-image:
  stage: build

  image:
    name: gcr.io/kaniko-project/executor:debug
    entrypoint: [""]

  script:
    # Configure Harbor authentication for Kaniko
    - mkdir -p /kaniko/.docker
    - |
      echo "{\"auths\":{\"$REGISTRY_URL\":{\"username\":\"$HARBOR_USER\",\"password\":\"$HARBOR_PASS\"}}}" \
        > /kaniko/.docker/config.json

    # Build and push the image
    - |
      /kaniko/executor \
        --context "$CI_PROJECT_DIR" \
        --dockerfile "$CI_PROJECT_DIR/Dockerfile" \
        --destination "$IMAGE_ADDR"

deploy:
  stage: deploy

  image: alpine:latest

  script:
    - apk add --no-cache openssh-client

    # Configure SSH key
    - echo "$SSH_PRIVATE_KEY" > key.pem
    - chmod 600 key.pem

    # Deploy the new image
    - |
      ssh -i key.pem user@$SERVER_IP "
        docker compose pull &&
        docker compose down &&
        docker compose up -d
      "

  only:
    - main
```

### Harbor Authentication

Kaniko does not automatically use the `HARBOR_USER` and `HARBOR_PASS` variables.

The pipeline creates a temporary Docker authentication file:

```text
/kaniko/.docker/config.json
```

The file contains the Harbor credentials required to push the image.

The credentials are provided through GitLab CI/CD Variables and are not stored in the repository.

---

## Required GitLab Variables

Configure the following variables under:

**GitLab → Settings → CI/CD → Variables**

| Variable          | Description                                     |
| ----------------- | ----------------------------------------------- |
| `HARBOR_USER`     | Harbor username or robot account                |
| `HARBOR_PASS`     | Harbor password or access token                 |
| `SSH_PRIVATE_KEY` | Private SSH key used by the deployment job      |
| `SERVER_IP`       | IP address or hostname of the deployment server |

Sensitive variables should be configured as **Protected** and **Masked** where applicable.

For production, using a dedicated Harbor **robot account** is recommended instead of a personal Harbor account.

---

## Harbor

The Docker image is stored in Harbor using the following format:

```text
<registry>/<image>:<commit-sha>
```

Example:

```text
harbor.example.com/myapp:8f31c4e
```

The Harbor repository must already exist and the account used by the pipeline must have permission to push images.

The deployment server also needs permission to pull images from the repository.

---

## Deployment Server

The deployment server needs:

* Docker
* Docker Compose
* Access to Harbor
* SSH access configured for the deployment user
* The application's `docker-compose.yml`

The deployment user must have permission to run Docker commands.

The application is updated with:

```bash
docker compose pull
docker compose down
docker compose up -d
```

---

## Docker Compose

The Compose file should reference the image produced by the pipeline.

For example:

```yaml
services:
  app:
    image: harbor.example.com/myapp:${IMAGE_TAG}
    ports:
      - "8080:8080"
```

The exact Compose configuration depends on the application and its required services.

The `IMAGE_TAG` value must match the image version that was built and pushed by the pipeline.

---

## Deployment Verification

After deployment, check the containers:

```bash
docker compose ps
```

If something is not working, check the logs:

```bash
docker compose logs --tail=100
```

If the application provides a health endpoint, it can also be checked:

```bash
curl --fail http://localhost:8080/health
```

A deployment is considered successful when the new containers are running and the application is responding normally.

---

## Rollback

Every image is tagged with its Git commit SHA, so a previous version can be deployed without rebuilding the application.

For example:

```text
harbor.example.com/myapp:<previous-commit-sha>
```

After changing the image version in the deployment configuration:

```bash
docker compose pull
docker compose up -d
```

This restores the previous application version.

---

## Security

* Do not commit Harbor credentials to the repository.
* Do not commit SSH private keys.
* Store secrets in GitLab CI/CD Variables.
* Mark production secrets as Protected.
* Mask sensitive variables where possible.
* Use a dedicated Harbor robot account for CI/CD.
* Use a dedicated deployment user instead of `root`.
* Use immutable image tags such as the commit SHA.
* Do not use `latest` for production deployments.
* SSH host-key verification should be enabled in production.

### SSH Host Verification

For simplicity, the example pipeline uses the SSH key directly:

```bash
ssh -i key.pem user@$SERVER_IP
```

In a production environment, the deployment job should also verify the server's SSH host key instead of disabling host-key verification.

---

## Project Structure

A typical project structure is:

```text
project/
├── .gitlab-ci.yml
├── Dockerfile
├── docker-compose.yml
└── README.md
```

`README.md` contains the deployment documentation.

`.gitlab-ci.yml` contains the GitLab CI/CD pipeline.

`Dockerfile` defines how the application image is built.

`docker-compose.yml` defines how the application runs on the deployment server.

---

## Deployment Summary

In short:

```text
GitLab
   |
   | Build
   v
Docker Image
   |
   | Authenticate + Push
   v
Harbor
   |
   | Pull
   v
Deployment Server
   |
   | Docker Compose
   v
Application
```

The Git commit SHA is used as the Docker image version, making deployments traceable and allowing previous versions to be deployed again when a rollback is required.


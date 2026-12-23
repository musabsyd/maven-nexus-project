# Nexus Repository in Docker + Maven Artifact Deployment

A step-by-step guide to run **Sonatype Nexus Repository 3 (OSS)** in a Docker container and publish a Maven artifact to it.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Run Nexus in Docker](#1-run-nexus-in-docker)
3. [Get the admin password and log in](#2-get-the-admin-password-and-log-in)
4. [Create a Maven hosted repository](#3-create-a-maven-hosted-repository)
5. [Configure Maven `settings.xml`](#4-configure-maven-settingsxml)
6. [Configure the project `pom.xml`](#5-configure-the-project-pomxml)
7. [Deploy the artifact](#6-deploy-the-artifact)
8. [Verify the upload](#7-verify-the-upload)
9. [Use the artifact in another project](#8-use-the-artifact-in-another-project)
10. [Troubleshooting](#troubleshooting)

---

## Prerequisites

- Docker installed and running
- JDK 8+ and Apache Maven 3.6+
- A Maven project (example below uses `com.git.proj:JavaApp`)
- At least 4 GB RAM available for the Nexus container

> **Note:** User Tokens are a Nexus Repository **Pro** feature. The free OSS image authenticates Maven with a regular username and password.

---

## 1. Run Nexus in Docker

```bash
docker volume create nexus-data

docker run -d \
  --name nexus \
  -p 8081:8081 \
  -v nexus-data:/nexus-data \
  sonatype/nexus3
```

Nexus takes 1-3 minutes to start. Check progress:

```bash
docker logs -f nexus
```

Wait for the line `Started Sonatype Nexus`.

---

## 2. Get the admin password and log in

```bash
docker exec -it nexus cat /nexus-data/admin.password
```

1. Open `http://localhost:8081`
2. Click **Sign in** and log in as `admin` with the password above
3. The setup wizard will ask you to set a new password and configure anonymous access

---

## 3. Create a Maven hosted repository

Nexus ships with `maven-releases`, `maven-snapshots` and `maven-public`. You can use them, or create your own.

To create a custom repository:

1. **Settings (gear icon) → Repositories → Create repository**
2. Choose **maven2 (hosted)**
3. Fill in:

| Field | Value |
|---|---|
| Name | `git` (any name you like) |
| Version policy | `Release`, `Snapshot` or `Mixed` (see warning below) |
| Deployment policy | `Allow redeploy` (for testing) or `Disable redeploy` (recommended for releases) |

4. Click **Create repository**

> **Warning:** The **version policy cannot be changed after the repository is created**. If you pick `Release`, only versions like `1.0` are accepted and `1.0-SNAPSHOT` will be rejected. If you chose wrongly, delete the repository and recreate it.

| Version policy | Accepts |
|---|---|
| Release | `1.0`, `1.0.1` |
| Snapshot | `1.0-SNAPSHOT` |
| Mixed | Both |

---

## 4. Configure Maven `settings.xml`

Edit `~/.m2/settings.xml` (Linux/macOS) or `%USERPROFILE%\.m2\settings.xml` (Windows):

```xml
<settings>
  <servers>
    <server>
      <id>nexus-releases</id>
      <username>admin</username>
      <password>${env.NEXUS_PASSWORD}</password>
    </server>
    <server>
      <id>nexus-snapshots</id>
      <username>admin</username>
      <password>${env.NEXUS_PASSWORD}</password>
    </server>
  </servers>
</settings>
```

Set the password as an environment variable instead of storing it in plain text:

```bash
export NEXUS_PASSWORD='your-admin-password'
```

Optionally, encrypt passwords with Maven instead:

```bash
mvn --encrypt-master-password     # save output in ~/.m2/settings-security.xml
mvn --encrypt-password            # paste output into <password> in settings.xml
```

> The `<id>` values here **must exactly match** the `<id>` values in `pom.xml`.

---

## 5. Configure the project `pom.xml`

Add a `<distributionManagement>` section:

```xml
<project>
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.git.proj</groupId>
  <artifactId>JavaApp</artifactId>
  <version>1.0</version>
  <packaging>jar</packaging>

  <distributionManagement>
    <repository>
      <id>nexus-releases</id>
      <url>http://localhost:8081/repository/git/</url>
    </repository>
    <snapshotRepository>
      <id>nexus-snapshots</id>
      <url>http://localhost:8081/repository/maven-snapshots/</url>
    </snapshotRepository>
  </distributionManagement>
</project>
```

How Maven picks the target:

- Version **without** `-SNAPSHOT` (e.g. `1.0`) → `<repository>`
- Version **with** `-SNAPSHOT` (e.g. `1.0-SNAPSHOT`) → `<snapshotRepository>`

The URL format is always `http://<host>:8081/repository/<repository-name>/`.

---

## 6. Deploy the artifact

```bash
mvn clean deploy
```

Maven builds the project and uploads the `.jar` and `.pom` to Nexus.

For more detail while debugging:

```bash
mvn clean deploy -X
```

---

## 7. Verify the upload

1. In Nexus go to **Browse** (`http://localhost:8081/#browse/browse`)
2. Select your repository (e.g. `git`)
3. Navigate to `com/git/proj/JavaApp/1.0/`
4. You should see `JavaApp-1.0.jar` and `JavaApp-1.0.pom`

---

## 8. Use the artifact in another project

Add the repository and dependency to the consuming project's `pom.xml`:

```xml
<repositories>
  <repository>
    <id>nexus-releases</id>
    <url>http://localhost:8081/repository/git/</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>com.git.proj</groupId>
    <artifactId>JavaApp</artifactId>
    <version>1.0</version>
  </dependency>
</dependencies>
```

If anonymous access is disabled, the same `<id>` must also have credentials in `settings.xml`.

---

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `400 Repository version policy: RELEASE does not allow version: 1.0-...-SNAPSHOT` | Deploying a SNAPSHOT to a Release repo | Use a release version, point `<snapshotRepository>` to `maven-snapshots`, or recreate the repo as **Mixed** |
| `400 Repository does not allow updating assets` | Redeploying an existing release version | Bump the version, or recreate the repo with **Allow redeploy** |
| `401 Unauthorized` | Wrong credentials or `<id>` mismatch | Check `settings.xml` username/password and that the ids match `pom.xml` |
| `403 Forbidden` | Authenticated user lacks write access to the repo | Confirm you are using the `admin` account |
| `404 Not Found` | Wrong repository name or URL | Use `/repository/<name>/`, not the `/#browse/...` UI path |
| `Connection refused` | Nexus not started or wrong host/port | Check `docker ps` and `docker logs nexus` |

### Maven running inside another container

`localhost` then refers to the Maven container, not Nexus. Put both on one Docker network and use the container name:

```bash
docker network create nexus-net
docker network connect nexus-net nexus
# use http://nexus:8081/repository/git/
```

### Useful Docker commands

```bash
docker ps                       # check the container is running
docker logs -f nexus            # follow startup logs
docker stop nexus               # stop Nexus
docker start nexus              # start it again (data persists in the volume)
docker rm -f nexus              # remove container (volume nexus-data keeps your data)
```

---

## Optional: Docker Compose

```yaml
services:
  nexus:
    image: sonatype/nexus3
    container_name: nexus
    ports:
      - "8081:8081"
    volumes:
      - nexus-data:/nexus-data
    restart: unless-stopped

volumes:
  nexus-data:
```

```bash
docker compose up -d
```

---

## License

MIT

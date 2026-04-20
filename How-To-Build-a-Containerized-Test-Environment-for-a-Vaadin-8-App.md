# How To Build a Containerized Test Environment for a Vaadin 8 App

Before pushing changes to production, it is valuable to run the application in a production-like environment where behavior is closer to reality than local dev defaults. This setup lets you validate observability end to end (application traces, collector pipeline, and Jaeger views), inspect real PostgreSQL interactions instead of relying on H2-only behavior, and verify clustered behavior such as request routing and session stickiness between app nodes. It also gives you a safer place to test operational concerns like schema/data imports, Redis-backed flows, and telemetry configuration before live deployment.

This tutorial shows how to build and run a production-like container setup for this Vaadin 8 application.

The setup includes:
- 2 Tomcat app instances (`app-1`, `app-2`) built from source
- Nginx load balancer (`load_balancer`)
- PostgreSQL database (`db`)
- Redis (`redis`)
- Highcharts export service (`highcharts-export`)
- OpenTelemetry Collector (`otel-collector`) + Jaeger (`jaeger`)

It is optimized for a real-world test environment:
- Vaadin widgetset compiled with release settings
- App runs in production mode
- Commercial Vaadin license key inherited from host environment
- Sticky-session style balancing for Vaadin UI sessions

![Containerized test environment architecture](images/diagrams/svg/containerized-test-environment-architecture.svg)

*Figure: End-to-end container topology used for production-like behavior validation, including cluster routing and telemetry export.*

---

## 1. What makes this setup production-like

### 1.1 Optimized Vaadin widgetset build

The app image is built with Maven profile `release`:

```dockerfile
RUN --mount=type=cache,target=/root/.m2 mvn clean package -DskipTests -Prelease
```

In `vaadincreate-ui/pom.xml`, profile `release` sets:
- `draftCompile=false`
- widgetset style `OBF`

That means widgetset output is optimized compared to development builds.

### 1.2 Production mode at runtime

Production mode is enabled in two places:
- `docker-compose.yaml` via `CATALINA_OPTS: "-Dvaadin.productionMode=true"`
- `setenv.sh` via `-Dvaadin.productionMode=true`

`setenv.sh` also sets:
- `-Dhibernate.config=hibernate-prod.cfg.xml`
- `-Dgenerate.data=false`

So runtime behavior is aligned with a production-like profile.

### 1.3 Host license key inheritance

The license key flows like this:
- Host env var: `VAADIN_PRO_KEY`
- `docker-compose.yaml` passes it as build arg:

```yaml
build:
  args:
    VAADIN_PRO_KEY: ${VAADIN_PRO_KEY}
```

- `Dockerfile` receives and exposes it during build:

```dockerfile
ARG VAADIN_PRO_KEY
ENV VAADIN_PRO_KEY=${VAADIN_PRO_KEY}
```

This is important because commercial Vaadin artifacts/license checks happen during build.

---

## 2. Prerequisites

- Docker Desktop (or Docker Engine) with Compose V2 (`docker compose`)
- Git and JDK/Maven only if you also build outside containers
- A valid Vaadin commercial license key

From repo root:
- `docker-compose.yaml`
- `Dockerfile`
- `Dockerfile.db`
- `nginx.conf`
- `otel-collector-config.yaml`
- `vaadincreate.sql`

---

## 3. Set the Vaadin license key on host

Using a host environment variable keeps the license key out of source files, which helps prevent accidental commits to version control and credential leakage.

### PowerShell (Windows)

```powershell
$env:VAADIN_PRO_KEY = "<your-license-key>"
```

### Bash (Linux/macOS)

```bash
export VAADIN_PRO_KEY="<your-license-key>"
```

Quick check:

```powershell
echo $env:VAADIN_PRO_KEY
```

---

## 4. Build images

From repository root:

```powershell
docker compose build db
```

Then build app images (contains Vaadin release widgetset compilation):

```powershell
docker compose build app-1 app-2
```

You can also build all services at once:

```powershell
docker compose build
```

---

## 5. Initialize database with baseline data

Start DB first:

```powershell
docker compose up -d db
```

Copy SQL dump into container and import:

```powershell
docker exec -it vaadin-create23-db-1 mkdir -p /backup
docker cp .\vaadincreate.sql vaadin-create23-db-1:/backup/vaadincreate.sql
docker exec -it vaadin-create23-db-1 psql -U creator -d vaadincreate -f /backup/vaadincreate.sql
```

I needed you can export the database to file with the following commands:

```powershell
docker exec vaadin-create23-db-1 pg_dump -U creator -d vaadincreate --clean --if-exists --no-owner --no-privileges --encoding=UTF8 -f /tmp/vaadincreate.sql
docker cp vaadin-create23-db-1:/tmp/vaadincreate.sql .\vaadincreate.sql
```

Notes:
- DB data is persisted in Docker volume `db-data`.
- If you need a clean start, stop stack and remove volume explicitly.

---

## 6. Start the full environment

```powershell
docker compose up -d
```

Endpoints:
- App entrypoint (Nginx): `http://localhost:8080`
- Direct app nodes: `http://localhost:8081`, `http://localhost:8082`
- Highcharts export: `http://localhost:8083`
- Jaeger UI: `http://localhost:16686`

---

## 7. How request routing works (Nginx)

`nginx.conf` defines upstream servers `app-1` and `app-2` and uses consistent hashing by `JSESSIONID`:

```nginx
upstream appservers {
  hash $cookie_JSESSIONID consistent;
  server app-1:8080;
  server app-2:8080;
}
```

This gives sticky behavior suitable for server-side UI sessions.

Important note from config comments:
- This approach does not solve session fixation scenarios; treat it as a pragmatic demo setup.

---

## 8. Telemetry flow (OpenTelemetry + Jaeger)

For deeper Vaadin 8 integration guidance, see: [How to Use OpenTelemetry in a Vaadin 8 Application](https://github.com/TatuLund/vaadin-create23/wiki/How-to-Use-OpenTelemetry-in-a-Vaadin-8-Application).

### 8.1 Java agent in app containers

`Dockerfile` adds OpenTelemetry Java agent and configures OTLP export to collector:
- `OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317`
- traces exporter enabled

`setenv.sh` injects agent via:
- `-javaagent:/otel/opentelemetry-javaagent.jar`

### 8.2 Collector pipeline

`otel-collector-config.yaml` receives OTLP and forwards traces to Jaeger (`jaeger:4317`).

### 8.3 Viewing traces

Open Jaeger at `http://localhost:16686`, select service `vaadincreate`.

---

## 9. Updating after code changes

If only app code changed:

```powershell
docker compose build app-1 app-2
docker compose up -d app-1 app-2 load_balancer
```

If DB schema/data baseline changed:
- Re-import SQL, or
- reset DB volume and reinitialize.

---

## 10. Common pitfalls

- License key not set on host before `docker compose build`.
- Running from wrong directory (Compose file not found).
- Forgetting DB import while `generate.data=false` (app starts with empty/missing data expectations).
- Assuming direct node URLs (`8081/8082`) include load-balancer behavior.
- Expecting `docker exec` piped SQL to work without `-i`.

---

## 11. Quick sanity checklist

- `docker compose ps` shows all services up
- `http://localhost:8080` loads app
- `http://localhost:16686` shows Jaeger UI
- Login works with known demo credentials
- Requests stay stable in cluster through load balancer

---

## 12. Relevant project files

- `docker-compose.yaml`
- `Dockerfile`
- `Dockerfile.db`
- `setenv.sh`
- `nginx.conf`
- `otel-collector-config.yaml`
- `vaadincreate-ui/pom.xml` (release widgetset profile)
- `vaadincreate.sql`

Want to know why this setup have Redis container? Read this article next: [How to Implement an Application Event Bus for a Typical Vaadin Business App](https://github.com/TatuLund/vaadin-create23/wiki/How-to-Implement-an-Application-Event-Bus-for-a-Typical-Vaadin-Business-App)